# 格式感知与本地解析（formats.md）

> 2026-08-04 加入（v0.2.0）。文档解析的**格式路由**设计 + **本地零模型解析**的调研整理。
> 实现：`scripts/mm_cli.py` 的 `sniff_mime` / `detect_doc_kind` / `build_doc_chain` / `local_parse`。

## 0. 职责边界（与消费方 LLM 的分工）

本 skill 的消费方是 **LLM（及 harness）**，不是人类用户。据此定界：

- **skill 负责**：格式感知 → 路由 → 解析，把尽可能多的文件类型转换成**准确的 str**；
  超限时 export 到本地 UTF-8 文件并返回路径；无法转换的格式给出清晰 usage 错误。
- **skill 不负责**：怎么读/切/搜（LLM 用 harness 自带 read/grep 工具）、
  可信度判断与是否提示人工校验（LLM 决策）、上下文预算内的取舍（LLM 决策）。
  因此 skill 不内建 grep/table 等检索原语——export 出的文件保证是纯文本、
  UTF-8、内容寻址，可直接被 harness 工具读取。

推论：`doc grep` / `doc table` 不在路线图内；剩余方向仅 `--local`（本地解析引擎 + 可选脱敏层，
仍在边界内——只是引擎从云端换成本地）。

## 1. 设计：三层结构

```
doc parse <file|url>
   │  读取字节（本地文件 or URL 下载，一次 IO）
   ▼
detect_doc_kind(data, name)      # ① 格式感知：魔数优先、扩展名兜底 → 分组
   │
   ├─ text / html ──────────────► local_parse()          # ② 本地零模型解析
   │                                 │ 过短/失败 → 回退模型链
   ├─ office / legacy / unknown ──► build_doc_chain()    # ③ 格式感知链构建
   └─ pdf / image ───────────────► 默认链不变（按 provider 能力过滤）
```

- **手动 `--provider` 仅为调试**：直连指定 provider，跳过检测/路由。
- provider 内置 `doc_formats` 能力声明（`mm_cli.py providers` 可查），链构建时过滤。

## 2. 格式矩阵（doc parse 实际行为）

| 分组 | 识别依据 | 路由 | 说明 |
|---|---|---|---|
| `pdf` | `%PDF` 魔数 | 默认链（paddleocr → mineru → siliconflow） | 链首 PaddleOCR ≤100 页/文件 |
| `image` | PNG/JPEG/WebP/GIF/BMP/TIFF 魔数 | 默认链 | TIFF 魔数已补（`II*\0`/`MM\0*`） |
| `office` | PK zip → `[Content_Types].xml` 细分 docx/xlsx/pptx；未知 zip 兜底 | **链 = [mineru]**（其余 provider 无此能力被过滤） | 链首即 mineru；MinerU 官方支持 Word/PPT/Excel |
| `legacy_office` | OLE2 魔数 `D0CF11E0` | **usage 报错** | .doc/.xls/.ppt 无 provider 支持，提示转 docx/pdf |
| `text` | 无魔数 + 非二进制启发式（无 NUL、控制字符 <5%） | **本地直读**（零配额） | txt/md/tsv/日志/json/yaml 等；csv/tsv 转 Markdown 表格 |
| `html` | 文本 + `.html/.htm` 扩展名 | **本地 html.parser 提取**；过短（JS 渲染页）→ 回退链 [mineru] | 提取器见 §4 |
| `unknown` | 均未命中 | **先按文本探测**（整文件解码可打印比例 ≥95%）→ 仍失败才 usage 报错 | 覆盖无扩展名/未知扩展名的纯文本、UTF-16 无 BOM 等 |

URL 输入行为一致（下载字节后走同一检测）；扩展名兜底同时覆盖 URL 无扩展名场景。

## 3. 调研：txt/md/csv/本地 html 能否本地全文解析？（结论：全部可行，零依赖）

约束：本机无 pip、skill 锁定 **stdlib-only**（无 BeautifulSoup/lxml/chardet）。

| 格式 | stdlib 方案 | 成本 | 保真度 | 关键点 |
|---|---|---|---|---|
| txt | 直接解码直读 | 极小 | 100% | 编码探测：UTF-16 BOM → UTF-16 无 BOM 启发式（奇偶字节 0x00 失衡，须抢在 gb18030 前）→ `utf-8-sig` → `gb18030`（GBK 超集）→ `latin-1` 兜底 |
| md | 原文直出（**md 本就是 LLM 目标格式**） | 零 | 100% | 内嵌图片只能提取引用，图片内容需视觉模型（有 warn） |
| csv/tsv | `csv.reader`（RFC 4180 引号/逗号/换行）+ `csv.Sniffer` 自动探测分隔符 → Markdown 表格 | 小 | 高 | 无表头文件退化为"第一行作表头"；>5000 行 / >100 列截断并标注 |
| html | `html.parser`（官方推荐无依赖解析器，`convert_charrefs=True` 默认实体解码）事件流提取 → Markdown | 中（~150 行） | 中高 | 覆盖标题/段落/列表/表格/链接/图片/代码块/hr；丢弃 script/style |

备选方案对比（调研结论）：

1. **`html.parser` 事件流**（采用）——官方 stdlib、对不规范 HTML 容错、可控输出结构；
2. 正则剥离标签（否决）——无法处理嵌套、script 内文本、表格结构，易碎；
3. `xml.etree`（否决）——HTML 不是 XML（未闭合标签/裸实体），解析即失败；
4. 调模型 API（否决为默认路径）——浪费配额；且 OmniDocBench 的教训是**文档结构提取用确定性工具**（PaddleOCR-VL 92.9 vs GPT-4o 69.9），本地提取对纯文本/表格/链接反而更保真。

**何时仍需模型**（本地解析回退链的触发条件）：

- html 提取结果 < 20 字符（SPA/JS 渲染、验证码页）→ 回退 MinerU；
- 文本内嵌图片（md `![]()`、html `<img>`）→ 本地只取到 alt/src，需视觉时手动 `--provider` 调试；
- latin-1 兜底产物乱码 → 输出可见异常，建议转 utf-8/gbk 后重试。

**收益**：零配额（不消耗 PaddleOCR 3000 页/日与 MinerU 限频）、毫秒级、无网络依赖、结果可缓存。

## 4. HTML→Markdown 提取器行为契约

- `h1-h6` → `#`×N；`title` → 文首 `# 标题`
- `p/div/section/...` → 段落（空行分隔）；`br` → 换行；`hr` → `---`
- `ul/ol` → `-` / 递增序号，嵌套缩进两级空格
- `table` → 首行作表头的 Markdown 表格（`th` 不强制，第一行即表头）
- `a[href]` → `[text](href)`；`img[alt/src]` → `![alt](src)`
- `pre/code` → 围栏代码块；行内 `code` → 反引号
- `script/style/noscript/template/meta/link/iframe/svg/canvas` → 丢弃
- 内联拼接规则：CJK 相邻不补空格（避免"段 ，含"），拉丁字符间补一个空格
- 表格行列超限（5000 行 / 100 列）截断并附注

## 5. 输出校验：三校验 + token 估算（v0.2 起）

所有传给 LLM 的字符串（doc parse / image ask）在输出前统一校验：

| 检查项 | 配置项（config.json `limits`） | 默认 | 目的 |
|---|---|---|---|
| 总字节 | `max_bytes` | 5 MB | 防总量爆炸 |
| 总行数 | `max_lines` | 20000 | 防海量短行；行是 LLM 可理解的截断单位 |
| 单行字节 | `max_line_bytes` | 4096 | 防 minified JSON/base64 巨块 |
| 估算 token | `max_tokens` | **64K** | 上下文预算（CJK 加权估算器） |
| 输入硬上限 | `hard_max_bytes` | 20 MB | 读文件前 stat 预检，防内存爆炸 |

token 估算实现（基准：5MB 文本 ≈96ms，峰值内存 4MB）：

- 精确统计 CJK 字符数：`str.translate` 小表（仅 CJK→None，~4 万条目、懒构建 4.6MB；
  **勿用 111 万条目全表，构建峰值 133MB**——已实测排除），CJK ≈ 1 token/字、
  其余 ≈ 1/3.5 token/字符；误差仅来自换算系数，护栏用途足够。
- fast path：token 数恒 ≤ 字符数，输出字符数 < `max_tokens` 时直接跳过扫描。
- 超限行为（策略已定）：**全文不输出**，落盘为 UTF-8 文件（`--out` 指定时用之，否则
  `<cache>/export/<sha256>.md`），返回路径：`meta.paths.result`（解析结果，模型解析/
  转换/非 UTF-8 场景都能被 LLM 工具直接 grep）+ `meta.paths.source`（本地原始文件，
  文本格式时附加）。消费方 LLM 用自带 read/grep 工具取片段，skill 不内建 grep。
  写盘失败时回退原样输出并告警。`cache clear` 会一并清空 export 目录。

## 6. 已知边界

- docx/xlsx/pptx 的**纯文本本地提取**（zipfile+xml）可行但未实现：表格/公式/版面保真不足，
  按用户决策统一走 MinerU（其服务端渲染质量更高）；如需离线可用可后续加 `--local-office` 开关。
- 普通 zip（非 Office）也会被归为 `office` 送去 MinerU——这是"让服务端判"的兜底，报错信息会给出提示。
- legacy office 未尝试送 MinerU（官方清单未列 .doc/.xls/.ppt），报错并引导转换。
- PaddleOCR/SiliconFlow 对 TIFF 的服务端接受度未逐项实测（客户端已能正确上报 `image/tiff`）。
- 免费档配额与格式限制以官方页为准（见 providers.md 复核链接）。
