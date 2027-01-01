# API 充值和 ChatGPT Plus、Claude Pro 会员有什么区别？

**会员订阅和 API 额度分开计费。** 前者用于对应平台的网页或 App。工具要求填写 API Key 和 Base URL 时，调用会消耗接口额度。

## 买了 ChatGPT Plus 或 Claude Pro，API 有余额吗？

这两种会员都不会给跳跳 AI 的 API 账户增加余额。充值 API 也不会延长会员期限。只使用网页或 App 聊天，无需在中转站充值。

## 跳跳 AI 的 API Key 在哪里创建？

登录[跳跳 AI 中转站](https://api.tiaotiaoai.cc/)，打开「API 密钥」，选择与工具匹配的厂商和可用分组，创建密钥。把密钥填到工具的 API Key 一栏。商城订单号和会员卡密都不能代替密钥。

## OpenAI 兼容工具的 Base URL 怎么填？

| 工具的地址设置 | Base URL |
| :--- | :--- |
| 工具自动补上 /v1 | `https://api.tiaotiaoai.cc` |
| 工具需要完整接口前缀 | `https://api.tiaotiaoai.cc/v1` |

获取模型时，完整路径应为 `/v1/models`。若出现 `/v1/v1/models`，地址中多了一段 `/v1`。

## 这把密钥能用哪些模型？

点击客户端的「获取模型」，或用当前密钥查询 `GET /v1/models`。同一工具换了分组，可用模型也可能不同。模型 ID 的大小写和连字符按返回列表填写。

## 充值 10 元能调用多少次？

按[中转站接入说明](https://tiaotiaoai.cc/zh/guides/api#price)，10 元对应 10 美元的站内 API 额度。可用次数取决于模型、分组倍率和每次请求的用量。「使用记录」会显示单次扣费，用一条接近日常长度的消息就能估算开销。

## 接入时返回 401 或 404，怎么查？

- **401**：检查密钥是否仍有效，复制是否完整。工具的 API Key 输入框通常只填密钥本身。
- **404**：核对最终请求路径、接口类型和当前分组可用的模型 ID。

[中转站接入指南](https://tiaotiaoai.cc/zh/guides/api) · [AI 订阅月价和交付方式](README.md)
