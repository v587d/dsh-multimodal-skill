# Providers：端点、配额、开户与坑（2026-08-03 实测）

> 免费额度是活政策，以下数字以官方页为准；实测记录标注 ✅。
> **付费用户**：把付费模型 ID 写进 `config.json` 的 `image_models`/`doc_models` 即可优先使用
> （见 `config.example.json` 与 references/api.md「用户配置」；无需改代码）。

## 文档解析

### PaddleOCR 官方托管 API（默认首选）✅ 实测

| 项 | 值 |
|---|---|
| 认证 | AI Studio Access Token，请求头 `Authorization: Bearer <token>` |
| 配额 | **每用户×每模型 3,000 页/日**，超量 429；可填问卷免费提额；单文件 ≤100 页 |
| 模型 | 解析：`PaddleOCR-VL-1.6`（默认）、`PaddleOCR-VL-1.5`、`PaddleOCR-VL`、`PP-StructureV3`；OCR：`PP-OCRv6`、`PP-OCRv5` |
| 协议 | 异步任务：POST `/api/v2/ocr/jobs`（本地文件 multipart 或 JSON fileUrl）→ 轮询 GET `/api/v2/ocr/jobs/{id}` → state=`done` 后取 `resultUrl.jsonUrl`（JSONL，每页 `layoutParsingResults[].markdown.text`） |
| 开户 | https://aistudio.baidu.com/index/accessToken |
| 坑 | 提交可能返回 `code 10010 任务提交队列已满`（重试 10-30s 即可）；高峰队列慢（实测 14 分钟） |
| 文档 | https://www.paddleocr.ai/latest/version3.x/inference_deployment/serving/paddleocr_official_api/ · 配额：https://ai.baidu.com/ai-doc/AISTUDIO/Xmjclapam |

### MinerU ✅ 实测（flash 免 key）

| 项 | flash（Agent 轻量） | 精准 v4 |
|---|---|---|
| 认证 | **免 key**（IP 限频） | `MINERU_API_TOKEN`（Bearer） |
| 限制 | ≤10MB、≤20 页、单文件、仅 Markdown | ≤200MB、≤200 页、URL 直传 |
| 配额 | 无明确数值 | **每账号每天 1000 页最高优先级**（超量降级）；提交 50 文件/分钟、5000 文件/天；取结果 1000 次/分钟；"暂无商业化收费计划" |
| 协议 | POST `/api/v1/agent/parse/file`（JSON `{file_name, language, enable_table, enable_formula, is_ocr, page_range}`）→ `file_url` 签名地址 **PUT 文件字节（Content-Type 必须为空字符串）** → 轮询 GET `/api/v1/agent/parse/{task_id}` → `markdown_url` | POST `/api/v4/extract/task`（JSON `{url, model_version: vlm}`）→ 轮询 GET `/api/v4/extract/task/{task_id}` → zip 结果 |
| 开户 | — | https://mineru.net/apiManage |
| 坑 | PUT 带任何真实 Content-Type 都会 OSS 签名 403 `SignatureDoesNotMatch`；v4 不支持本地文件直传 | 国外 URL（github/aws）会超时 |

### SiliconFlow DeepSeek-OCR ✅ 实测

| 项 | 值 |
|---|---|
| 端点 | `POST https://api.siliconflow.cn/v1/chat/completions`，Bearer `SILICONFLOW_API_KEY` |
| 模型 | `deepseek-ai/DeepSeek-OCR`（PDF/图片均可，`image_url` 传 `data:application/pdf;base64,...`）；备选 `PaddlePaddle/PaddleOCR-VL-1.5` |
| 费用 | **实测 13 页 PDF 调用余额零变动**；按量价格极低；新户有赠送金 |
| 提示词 | `Convert the document to markdown.`（内置默认） |
| 文档 | https://docs.siliconflow.cn/cn/userguide/capabilities/multimodal-vision |

### 阿里百炼 qwen-vl-ocr（备选，未实测）

- 端点：`https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`（OpenAI 兼容）
- 免费：**100 万 token / 90 天**（仅北京地域）；模型 `qwen-vl-ocr`
- 注意：只吃页图，PDF 需先转图（CLI 不支持，请用 PaddleOCR/MinerU/SiliconFlow）

## 图像理解

### 智谱 GLM（默认首选）✅ 实测

| 项 | 值 |
|---|---|
| 端点 | `POST https://open.bigmodel.cn/api/paas/v4/chat/completions`，Bearer `ZHIPUAI_API_KEY` |
| 模型 | `glm-4v-flash`（**完全免费**，实测可用）；`glm-4.6v-flash`（免费但高峰 429）；`glm-4.1v-thinking-flash` |
| 限流 | 数值在控制台查看（bigmodel.cn/usercenter/proj-mgmt/rate-limits）；免费档并发约 1-2，高峰 429 常态 |
| 开户 | https://open.bigmodel.cn/usercenter/proj-mgmt/apikeys（+86 手机号） |
| 坑 | 429 `1305 访问量过大` → CLI 自动降级到 glm-4v-flash |

### SiliconFlow Qwen3-VL ✅ 实测

- 模型 `Qwen/Qwen3-VL-8B-Instruct`（$0.18/M 输入量级）/ `Qwen/Qwen3-VL-32B-Instruct`
- 同一 OpenAI 兼容适配器，作为智谱的 fallback

### 阿里百炼 qwen-vl-max（备选，未实测）

- 免费：每模型约 100 万 token / 90 天（新开通合计 5000 万+）；`qwen-vl-max` / `qwen-vl-plus`

## 已放弃（本机不可达/用户确认）

Gemini、Mistral OCR、OpenRouter、HuggingFace Spaces、LlamaParse —— 本机（中国大陆网络）连接超时，仅保留代码占位，不做默认。
