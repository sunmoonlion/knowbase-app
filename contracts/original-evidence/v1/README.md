# 原件交接的出处依据

KnowFeed 采集作业通过 `knowbase:user-data-supply` 调用 KnowBase 的
`/api/internal/v2/user-data/service/public-originals` 和
`/api/internal/v2/user-data/service/collected-originals`。两者都要随请求发送
`X-SunMoon-Origin`，值为符合 [origin.json](origin.json) 的单行 JSON，
用 ASCII 转义，最多 8192 字符。原件仍走原请求体。不得把用户凭据或授权内容放在请求头。

* 交接号标识本次交付。原发布方、发布标识、修订、出处证据和类型所需维度用于判断是否同一版。渠道编号只供追查。一次个人需求的独立响应按原交接和本人的需求依据分别留存。
* `kind` 是 KnowBase 发布的知识类型代码。维护岗在「词表与分类 → 知识身份规则」核对 `knowbase.publication` 的修订、摘要和各类型所需位置。定期报告、独立编号发布、按场次公告和私人回复保留原依据。独立观测按对象、指标、带时区的观测时点和口径核定，保留原时区、按 UTC 比较。独立序列还须有正式编号和频率。普通查询不能作为发布依据。接收端存原值、比较值和所用规则修订，当前规则库不完整时停止办理。
* 类型代码格式正确但尚无适用规则时，和缺项或冲突一样保留原件待核。不能增设任意维度来覆盖原发布依据。更正通过 `correction` 和 `corrects` 明示所替换的原修订。转发与迟到均返回原版。公开引用另按本人需求和版本办理。
* 独立编号的勘误或替代文件用自己的发布编号。提供 `related` 时，以 `kind=erratum` 或 `replaces` 和同一发布方下的 `publication`、`revision`、`edition` 关联到已核实的确切发布。不得推定前后版本或转移引用及授权。无此依据时省略该字段。
* 公开成功回执核资料号、版本、是否新建及内容摘要。个人回执逐条核本人和需求依据，缺行、串人或重复均停止后续加工。缺头或格式错误返回 422。证据不足或冲突时保留原件和理由，返回 409 与 `original_review`，不授予使用权。失联、上游异常或不能确认的成功回执按 `original_unknown` 停止，按原交接号查证，不换渠道、不重交、不重复扣费。

在 KnowBase 后端 app 目录用 `python -m scripts.export_original_evidence` 核对模式、KnowFeed 客户端及锁定摘要。经确认修改契约时使用 `--write` 同步生成，分别在两个应用的隔离库验证后一起提交。
