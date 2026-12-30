# 本人持有的存量方法 v1

KnowBase 维护持有关系，KnowLab 核本人冻结记录，KnowMart 核买家已取得的公开版。只交接确切版本和允许披露的说明。持有不授予编排、执行、公开、收费或转交资格。

| 发送服务 | 既有关系 | 内部路径尾段 | 交接号和原依据 |
|---|---|---|---|
| KnowLab | knowbase:user-data-directory | author | 本人确认冻结所用的验证回合号，校验作者、原稿、修订、冻结命令及同版定义摘要 |
| KnowMart | knowbase:user-data-purchase | market | 已成交的交易号，核原卖家、公开条目、取得记录和确切交付摘要。已撤下但仍有取得依据的旧版可查 |

内网 HTTPS 服务身份限定调用端。POST `/api/internal/v1/method-holdings/{尾段}` 收 [HoldingNotice](messages.json)，GET 在路径后加交接号查同一 HoldingReceipt。两端在各自后端 app 目录运行 `python -m scripts.record_method_holding`，工坊指定 `--method-id UUID --version 版本号`，市场指定 `--trade-id UUID`。默认只读。只有已核清从未投递的原件才可显式加 `--record-new`。仍先查回，仅在 404 且 code 为 holding_receipt_missing 时写一次。单次 HTTP 超时 5 秒，整次交接最多 12 秒，无自动重投。

回执绑定来源、交接号、持有号、原证据和整份交接内容摘要。双方用约定模型的 JSON 值、按键排序、ASCII 转义、无额外空格计算 SHA-256。相同来源与交接号幂等，任一身份或摘要不符停止。相同持有人、方法、版本只占一行，各项来源分别保留。同版摘要冲突会阻止详情打开，须回两端原记录查证。超时、服务故障或回执不符只查原号，不再带写入参数。未查到不等于先前操作失败。

个人库凭本人会话 GET `/api/web/v1/library/methods` 和 `/api/web/v1/library/methods/{持有号}`。列表和详情不返原始身份、交接载荷或程序实现。游标失效重新从第一页核实。登录只保留方法种类与持有号，拒绝混用资料定位。缺少运行资格证据时，页面只供核对。

在 KnowBase 后端 app 目录执行 `python -m scripts.export_method_holdings --check`，对照领域契约、[客户端模板](client.py.in)、两端生成客户端及各自契约锁。改动维护源后去掉检查参数再生成。迁移 0036 只新增持有和来源表，不从上架、测试、登记或当前工作稿猜测持有。已有持有记录时拒绝回退，需先保全原凭据和回执。
