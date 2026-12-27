---
name: "mxai-interior-design"
slug: "mxai-interior-design"
displayName: "MXAI 家装设计"
version: "1.0.2"
description: "按装修风格改造房间照片，生成室内设计效果图；不输出施工图或工程报价。"
summary: "按装修风格改造房间照片，生成室内设计效果图；不输出施工图或工程报价。"
author: "MXAI"
allowed-tools: "Bash"
display_name: "MXAI 家装设计"
display_name_en: "MXAI Interior Design Images"
description_zh: "按装修风格改造房间照片，生成室内设计效果图；不输出施工图或工程报价。"
description_en: "Redesign a room photo in a requested interior style through Nano tools. Does not produce construction drawings."
metadata: {"openclaw":{"requires":{"env":["NANOAI_CN_API_KEY"]},"primaryEnv":"NANOAI_CN_API_KEY"}}
---

# MXAI 家装设计

按装修风格改造房间照片，生成室内设计效果图；不输出施工图或工程报价。

## 接入与鉴权

本技能需要使用者已持有的有效 API Key。在宿主的技能配置中设置 `NANOAI_CN_API_KEY`，未配置时提示缺少参数并停止。不要打印 Key 或写入参数文件、安装包，不按前缀、长度猜测有效性。

在本包目录执行 `node scripts/mxai-client.mjs auth verify`，只调用现有账户接口，不生成任务、不扣积分。缺少 Key 时配置环境后继续原任务；Key 无效时核对所属产品。网络或服务故障不能当作 Key 无效。

MXAI 与 Nano 分别配置自己的 Key，不自动借用对方的 Key。每个包自含脚本，可独立安装，无需先装接入 Skill。所有网络调用通过 helper。

## 完成任务

1. 核对目标、素材及关键参数。有明确执行意图可继续，歧义只询问必需项；不增加任务数量或改为其他工具。
2. 按需读取 @references/api.md，用 `models` 查询真实模型或工具，不猜名称、字段和积分价格。
3. 生成和处理会消耗积分。本地图片使用 `input_files`，远程图片使用本包的图片字段；多图顺序须符合工具用途。
4. 提交后保留真实 `serial_no` 和 `provider`。`accepted` 仅表示受理，用 `task` 查询到 2 成功或 3 失败。等待结束后仍未完成时保留编号并说明仍在处理中。
5. 依据真实产物交付图片、视频或描述词，不能编造 URL 或承诺效果。

```bash
node scripts/mxai-client.mjs models
node scripts/mxai-client.mjs run @参数.json
node scripts/mxai-client.mjs task 任务编号 120
```

参数示例：

```json
{
  "prompt_text": "将房间改成温暖简约的原木风格，保持原房间结构和窗户位置",
  "input_files": [
    "./reference-1.jpg"
  ]
}
```



## 错误与后续使用

- `api_key_required`：提示缺少对应环境变量并停止，等待使用者提供已有 Key。
- `api_key_invalid`：服务拒绝了 Key，核对所属产品；不生成本地替代 Key。
- `insufficient_credits`：提示积分不足并停止本次任务，不自动重新提交。
- `result_unknown`：可能已经提交，先用 `tasks` 核对，禁止自动重试收费请求或假定退款。
- 其他异常按真实返回处理；任务受理不等于完成。

成功后直接呈现服务返回的实际文件或描述词；失败时说明实际错误，保留任务编号以便后续查询。
