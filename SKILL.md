---
name: dsh-multimodal-skill
description: >-
  通过三方多模态 API 为纯文本 LLM 提供图像理解与文档理解能力（OCR、表格、公式、
  版面解析、PDF/扫描件→Markdown、截图/照片/图表问答）。使用场景：用户粘贴或给出
  图片/PDF 路径时解读内容、从文档提取文字与表格、对截图提问、发票/论文/票据解析。
  触发词：图片理解、OCR、文档解析、截图内容、PDF 提取、表格识别、公式识别、票据识别、
  扫描件、image、vision。实现为 Python 标准库 CLI（urllib/json/base64），零三方依赖。
license: MIT
metadata:
  version: "0.2.0"
  ported: "2026-08-14 由 multimodal-skill 移植到 DeepSeek Harness（dsh）"
  providers: paddleocr | mineru | zhipu | siliconflow | dashscope
  tested: "2026-08-03 全 provider 实测通过；2026-08-04 格式感知路由+本地解析实测（docx→mineru、txt/csv/html→local）"
---

# Multimodal Skill (DSH)

为纯文本模型提供两条能力管线（业界最佳实践的能力分裂）：

- **`doc parse`** — 文档/PDF/扫描件 → Markdown（专用解析器，保真度高）
- **`image ask`** — 图片问答/描述（通用视觉模型）

所有输出均为 Markdown 文本，直接作为模型的"视网膜"使用。

## 快速开始（首次使用）

1. 复制 `.env.example` 为 `.env`，填入至少一个文档 provider 和
   一个图像 provider 的 key（开户指引见 [references/providers.md](references/providers.md)）。
   key 也可直接 export 为环境变量（CLI 优先级：系统环境变量 > `.env`）。
2. 体检：`python3 <skill_dir>/scripts/mm_cli.py doctor`

> 本 skill 被加载时，资源根目录（含 `scripts/`、`references/`、`assets/`）会随
> 加载结果一并给出（base directory），下文 `<skill_dir>` 即指该目录。

## 用法

```bash
CLI=python3 <skill_dir>/scripts/mm_cli.py

# 文档 → Markdown（格式感知自动路由；--provider 仅为调试）
$CLI doc parse <file|url> [--pages 1-20] [--out result.md] [--provider paddleocr|mineru|siliconflow] [--json]

# 图片问答（默认链 zhipu → siliconflow → dashscope）
$CLI image ask <image|url> "问题" [--provider zhipu|siliconflow|dashscope]

# 健康检查 / 缓存管理
$CLI doctor
$CLI cache stats | clear
```

- 本地文件与 http(s) URL 均可；本地文件自动 base64/MIME 嗅探，**无需手动转换**。
- **格式感知自动路由**：txt/md/csv/tsv 与本地 html 零模型本地解析（零配额）；
  docx/xlsx/pptx 自动以 MinerU 为链首；PDF/图片走默认链；详见
  [references/formats.md](references/formats.md)。
- **解析事实元信息**：`doc parse` 输出头部带 `<!-- mm-meta: {...} -->` 注释
  （`--json` 时为 `meta` 字段），含 format/mode/provider/model/pages/stats/over 等事实。
  当 `mode: model` 时内容来自解析模型（OCR 可能有识别误差），是否向用户提示
  "高风险用途建议人工校验"由你（LLM）依据用途自行判断；skill 不编造置信度。
- **输出护栏（limits，config 可配）**：所有输出按总字节/总行数/单行字节/估算 token
  四项校验（默认 5MB / 20000 行 / 4096 单行 / 64K tokens）。**超限时全文不输出**，
  落盘为 UTF-8 文件并返回路径（`meta.paths.result`；本地文件另有 `meta.paths.source`），
  由你（LLM）用自带 read/grep 工具按需读取片段——不要要求 skill 重试全文。
  输入文件超硬上限（默认 20MB）直接拒绝。
- 用户在对话中给出的图片/PDF 本地路径（含粘贴到聊天框产生的路径）直接传给 CLI 即可。
- 完整命令参考见 [references/api.md](references/api.md)；配额与端点见
  [references/providers.md](references/providers.md)；故障排查见
  [references/troubleshooting.md](references/troubleshooting.md)。

## 配置（付费模型 / 默认链）

- **打开配置**：用户说 "打开配置" 时，运行
  `python3 <skill_dir>/scripts/mm_cli.py config open`，然后用 `config path` 告知用户文件位置。
  跨平台：Windows 用默认打开方式、macOS 用 `open`、Linux 用 `$VISUAL`/`$EDITOR`/`xdg-open`。
- 配置文件：`~/.config/multimodal-skill/config.json`（XDG 惯例；
  需 `config open` 创建或手动复制 `config.example.json`）。
- 用法：把付费模型 ID 放进对应 pipeline 的模型列表首位即可优先使用
  （如 `image_models: ["glm-4.5v", "glm-4v-flash"]`）；模型失效自动轮换下一个。
- 查看现状：`mm_cli.py config show` / `mm_cli.py providers`。

## 内置自适应机制（无需手动干预）

- 模型名过期（如 glm-4v-flash 下线）→ 自动尝试候选模型（glm-4.6v-flash 等）
- 限流 429 / 队列满 → 退避重试 + 切换 provider
- key 失效 → 切换 provider，并输出明确指引（exit 3）
- 失败 provider 短时记忆（探测缓存），避免反复撞墙

## 缓存

结果按内容 sha256 缓存（doc 默认 30 天、image 默认 24h），相同输入直接命中，
节省免费配额。`--no-cache` 绕过，`cache clear` 清空。

## 注意

- 免费档服务可能高峰限流（PaddleOCR 队列慢、GLM-4.6V 过载），耐心重试即可。
- 勿向免费档上传敏感文件（部分服务可能用于训练）。
- 大文档（>100 页）用 `--pages` 分片；MinerU flash 限 20 页/10MB。
- 旧版 Office（.doc/.xls/.ppt）与无法识别的格式会直接报错，请先转换。
