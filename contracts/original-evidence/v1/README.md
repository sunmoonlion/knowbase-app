# 原件交接的出处依据

KnowFeed 采集作业通过 `knowbase:user-data-supply` 调用 KnowBase 的
`/api/internal/v2/user-data/service/public-originals` 和
`/api/internal/v2/user-data/service/collected-originals`。两者都要随请求发送
`X-SunMoon-Origin`，值为符合 [origin.json](origin.json) 的单行 JSON，
用 ASCII 转义，最多 8192 字符。原件仍走原请求体。不得把用户凭据或授权内容放在请求头。

* 交接号标识本次交付。原发布方、发布标识、修订、出处证据和类型所需维度用于判断是否同一版。渠道编号只供追查。一次个人需求的独立响应按原交接和本人的需求依据分别留存。
* 类型包括定期报告、独立发布、按市场与场次发布的公告和个人需求响应。按 KnowBase 持有的语义规则修订核对各类型必需条件。更正要明确指明被更正的修订。转发与迟到均返回原版。公开引用另按本人需求和版本办理。
* 公开成功回执核资料号、版本、是否新建及内容摘要。个人回执逐条核本人和需求依据，缺行、串人或重复均停止后续加工。缺头或格式错误返回 422。证据不足或冲突时保留原件和理由，返回 409 与 `original_review`，不授予使用权。失联、上游异常或不能确认的成功回执按 `original_unknown` 停止，按原交接号查证，不换渠道、不重交、不重复扣费。

在 KnowBase 后端 app 目录用 `python -m scripts.export_original_evidence` 核对模式、KnowFeed 客户端及锁定摘要。经确认修改契约时使用 `--write` 同步生成，分别在两个应用的隔离库验证后一起提交。
