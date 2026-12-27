# 家装设计调用合同

## 运行与已有接口

Node.js 22 或以上。安装完整目录，保留 scripts、references 和 service.json。HTTP 请求使用 Authorization Bearer，凭证读取宿主的 `NANOAI_CN_API_KEY`。Key 由使用者在宿主技能配置中提供，缺少 Key 或积分不足时停止任务。

所属产品：`nano`。服务：`https://mcp.nanoai.cn`。

| 命令 | 原有接口 | 用途 |
| --- | --- | --- |
| auth verify / account | GET /mcp/api/user | 验证 Key、查询积分 |
| models | GET /mcp/api/tools | 可用模型或工具 |
| tasks | GET /mcp/api/tasks | 最近任务 |
| task 编号 秒数 | GET /mcp/api/task/{serial_no} | 查询结果，等待 0–600 秒 |
| run @参数.json | POST /mcp/api/generate | 创建本专项任务 |

## 输入要求

固定工具：`家装设计`，由 helper 注入，调用者不能改成其他工具。

必填文字：`prompt_text`。

允许字段：`prompt_text`、`input_images`、`model`、`image_size`、`resolution`、`width`、`height`。

参考图片最少 1 张，最多 1 张。本地路径数组 input_files 与远程图片字段不能混用。识别真实 PNG/JPEG/WebP，单文件最多 20MB，供应商限制可能更低。

模型可选 nano、nano2、nano-pro；image_size、resolution、width、height 的组合遵循原工具合同及服务端校验。

积分按服务端规则，不固定价格。创建必须返回 serial_no；0/1 未完成，2 成功，3 失败。结果来自真实 image_urls、path 或描述词字段，不拼接 CDN。查询失败不自动重新生成，未知提交先核对最近任务。
