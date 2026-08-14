# 故障排查

## 错误码速查（CLI 退出码）

| 码 | 含义 | 处理 |
|---|---|---|
| 0 | 成功 | — |
| 1 | 运行时/未知/全部 provider 失败 | 看 stderr 聚合错误；检查网络与配额 |
| 2 | 用法错误 | 按提示修正参数（文件不存在、图片格式不对、v4 需 URL 等） |
| 3 | 鉴权失败 | 检查 `.env` 中对应 key（`ZHIPUAI_API_KEY` / `PADDLEOCR_ACCESS_TOKEN` / `MINERU_API_TOKEN` / `SILICONFLOW_API_KEY` / `DASHSCOPE_API_KEY`），或重跑 `doctor` |
| 4 | 限流/配额 | 等 5-30 分钟再试；CLI 已自动退避+切 provider |
| 5 | 模型不可用 | 模型已下线/改名；CLI 已自动轮换候选模型；或更新 providers 配置 |
| 6 | 网络错误 | 检查网络；PaddleOCR/MinerU/SiliconFlow 均需可达国内端点 |

## 常见问题

### 所有 provider 都失败
- 先 `doctor` 看每个 provider 状态（会重置探测缓存）。
- 探测缓存可能把短时失败记住了（5 分钟）：`cache clear` 可立即清除。

### PaddleOCR 很慢 / 队列满（code 10010）
- 免费档高峰排队，实测最慢 14 分钟；CLI 提交自动重试 3 次（10-30s 退避）。
- 大任务拆分 `--pages` 提交；或临时切 `--provider mineru`（约 6s）。

### GLM-4.6V-Flash 429（1305 访问量过大）
- 免费档过载，常态。CLI 自动降级到 `glm-4v-flash`；也可手动 `--model glm-4v-flash`。

### MinerU 上传 403 SignatureDoesNotMatch
- 已内置处理（PUT 必须带空 `Content-Type`）。如仍出现，重试一次即可。

### MinerU 精准 API 报错
- v4 只接受 http(s) URL，不支持本地文件；本地文件用默认 flash 模式。
- github/aws 等国外 URL 会超时，换国内可达的 URL。

### 图片识别为"不支持的图片格式"
- `image ask` 只接受图片（PNG/JPEG/WebP/GIF/BMP）；PDF/文档请用 `doc parse`。
- 文件头损坏/伪装扩展名会识别失败。

### 中文乱码
- CLI 已强制 UTF-8 stdio；Windows 终端若乱码请设置 `chcp 65001` 或改用 Windows Terminal。

### 缓存问题
- 结果未更新：同输入命中缓存（doc 30 天/image 24h），加 `--no-cache` 强制刷新。
- 缓存位置：`~/.cache/multimodal-skill/`（`MM_SKILL_CACHE_DIR` 可改）。

### HTTPS 证书错误
- 极简 Python 环境缺系统证书时会报 ssl 错误；正常系统不受影响。stdlib-only 无法引入 certifi，按系统文档安装 `ca-certificates` 即可。
