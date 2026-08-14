# dsh-multimodal-skill

为纯文本 LLM（如 DeepSeek）提供多模态能力的 DeepSeek Harness skill：文档理解
（PDF/扫描件 → Markdown，PaddleOCR 官方 API / MinerU / DeepSeek-OCR）与图像理解
（截图/照片/图表问答，智谱 GLM-4V-Flash 等 OpenAI 兼容 VLM）。

本仓库是 [multimodal-skill](https://github.com/v587d/multimodal-skill) 的 DSH 移植版
（独立副本，原 Pi 仓库不受影响）。

## 架构

- `SKILL.md` — skill 入口（DSH `dsh-skill-filesystem` 发现；frontmatter 的
  `name`/`description` 必填，`name` 必须为 kebab-case 且与目录名一致）
- `scripts/mm_cli.py` — 单文件 CLI，**纯 Python 标准库**（urllib/json/base64，零 pip 依赖）
- `references/` — providers.md（端点/配额/开户）、api.md（命令参考）、troubleshooting.md
- `.env`（gitignore）— key 存储，官方命名；优先级：环境变量 > .env

## 安装（DSH）

DSH 原生 skill 体系（无需写插件）：`dsh-skill-filesystem` 自动扫描
`~/.dsh/skills/<name>/SKILL.md`（另有项目 `.dsh/skills`、`.agents/skills`、
`customSkillDirs` 等根）。目录名必须等于 frontmatter 的 `name`。

```bash
# 方式一（推荐，单一事实来源）：软链接
mkdir -p ~/.dsh/skills
ln -sfn "$PWD" ~/.dsh/skills/dsh-multimodal-skill

# 方式二：实体拷贝（bash 不可用时的降级方案，已在 ~/.dsh/skills/dsh-multimodal-skill 落过一份）
```

- 会话目录热刷新：新会话立即可见；已开会话在下一轮 pre-step 自动刷新。
- 模型经 `skill` 工具加载；`SKILL.md` 中 `<skill_dir>` 指加载结果给出的
  base directory（`~/.dsh/skills/dsh-multimodal-skill`）。正文改动即时生效，无需重启。
- 旧版 `multimodal-skill`（软链到原仓库）若仍在 `~/.dsh/skills/`，可
  `rm ~/.dsh/skills/multimodal-skill` 移除（保留则目录里会出现两个 skill）。

## 与原版 multimodal-skill 的差异

- 仅宿主说明做了 DSH 适配：`SKILL.md`（移除 Pi 斜杠命令/配置迁移说明、增加
  resource-base 指引）、`references/api.md` 与 `config.example.json` 的 NOTE。
- `scripts/mm_cli.py` 与 providers/formats/troubleshooting 原样未动。
- 配置/缓存与原版共享 `~/.config/multimodal-skill/config.json` 与
  `~/.cache/multimodal-skill/`（CLI 内置路径；可用 `MM_SKILL_CONFIG` /
  `MM_SKILL_CACHE_DIR` 环境变量覆盖）。

## 开发命令

```bash
python3 -m py_compile scripts/mm_cli.py        # 语法检查
python3 scripts/mm_cli.py doctor               # provider 体检
python3 scripts/mm_cli.py doc parse <pdf>      # 文档解析（默认 PaddleOCR）
python3 scripts/mm_cli.py image ask <img> "?"  # 图片问答（默认智谱）
python3 scripts/mm_cli.py cache stats          # 缓存统计
```

## 测试

`/tmp/mmtest/` 存有测试样本（demo.pdf 13 页论文、prism.png/hike.png 智谱官方配图）；
`/tmp/mmtest/formats/` 存有格式矩阵样本（gbk.txt/bom.txt/note.md/data.csv/data.tsv/
page.html/sample.docx/old.doc/blob.bin）。
全 provider 实测通过记录见原版 `research.md` §8.4 与 SKILL.md frontmatter。

## 已知边界

- 本机为国内网络：Gemini/Mistral/HF 不可达，已放弃（代码留 provider 位）。
- PaddleOCR 免费队列高峰慢（实测 14 分钟）；MinerU flash 限 20 页/10MB。
- 智谱免费视觉档高峰 429 是常态，CLI 自动降级。
- 格式感知路由（txt/csv/html 本地零配额、office→mineru、legacy office 报错）见 `references/formats.md`；
  手动 `--provider` 仅为调试，不做路由。
