# 本人持有的存量方法 v1

KnowBase 维护持有关系，KnowLab 核本人冻结记录，KnowMart 核买家已取得的公开版。只交接确切版本和允许披露的说明。持有不授予编排、执行、公开、收费或转交资格。

| 发送服务 | 既有关系 | 内部路径尾段 | 交接号和原依据 |
|---|---|---|---|
| KnowLab | knowbase:user-data-directory | author | 本人确认冻结所用的验证回合号，校验作者、原稿、修订、冻结命令及同版定义摘要 |
| KnowMart | knowbase:user-data-purchase | market | 已成交的交易号，核原卖家、公开条目、取得记录和确切交付摘要。已撤下但仍有取得依据的旧版可查 |

内网 HTTPS 服务身份限定调用端。POST `/api/internal/v1/method-holdings/{尾段}` 收 [HoldingNotice](messages.json)，GET 在路径后加交接号查同一 HoldingReceipt。两端在各自后端 app 目录运行 `python -m scripts.record_method_holding`，工坊指定 `--method-id UUID --version 版本号`，市场指定 `--trade-id UUID`。默认只读。只有已核清从未投递的原件才可显式加 `--record-new`。仍先查回，仅在 404 且 code 为 holding_receipt_missing 时写一次。单次 HTTP 超时 5 秒，整次交接最多 12 秒，无自动重投。

回执绑定来源、交接号、持有号、原证据和整份交接内容摘要。双方用约定模型的 JSON 值、按键排序、ASCII 转义、无额外空格计算 SHA-256。相同来源与交接号幂等，任一身份或摘要不符停止。相同持有人、方法、版本只占一行，各项来源分别保留。同版摘要冲突会阻止详情打开，须回两端原记录查证。超时、服务故障或回执不符只查原号，不再带写入参数。未查到不等于先前操作失败。

个人库凭本人会话 GET `/api/web/v1/library/methods` 和 `/api/web/v1/library/methods/{持有号}`。列表和详情不返原始身份、交接载荷或程序实现。游标失效重新从第一页核实。登录只保留方法种类与持有号，拒绝混用资料定位。缺少运行资格证据时，页面只供核对。

方法详情用本人会话转到「我获得的」，由 `GET /api/web/v1/library/authorizations?view=received&authorization_id={持有号}` 逐笔查来源。工具和专家分别为 `held_tool`、`held_expert`，可按种类、标题、原交接号或应用筛选。同一持有号的多笔交接按原回执分行，逐行返回版本、来源、交接号和签发时间。持有号只供定位，`state=unverified` 表示直接委托、编排和公开组合的资格仍须各自核实。资料、读法和任务授权字段不用于表示方法持有。摘要冲突时不返回标题，入口停在来源核对。按号返回版本详情时重新核本人和持有状态。

在 KnowBase 后端 app 目录执行 `python -m scripts.export_method_holdings --check`，对照领域契约、[客户端模板](client.py.in)、两端生成客户端及各自契约锁。改动维护源后去掉检查参数再生成。迁移 0036 只新增持有和来源表，不从上架、测试、登记或当前工作稿猜测持有。已有持有记录时拒绝回退，需先保全原凭据和回执。

## 已持有的本人版本分类

工坊从本人冻结版详情 GET `/api/web/v1/method-units/{method_id}/formal-versions/{version}/classification`。KnowLab 先按本人核准入和原冻结命令，按原交接内容计算摘要，再以工坊服务身份请求 KnowBase 的 `/api/internal/v1/method-holdings/author/{author_operation}/classification`。两个接口的 GET 默认查当前分类，带 `operation` 只查该次修订。当前页从发布目录取可选节点，原号查回不依赖当前目录。找不到准确的作者依据时不补建持有。目录暂不可用时保留原记录。

作者明示保存才 POST。页面交冻结定义 `digest`、新的分类操作号、预期记录修订、所用目录修订、服务行业和专业编码。KnowLab 核对本人和原版，以原交接全文的 `payload_sha256` 替换 `digest`，传 [AuthorEdit](author-classification.json)。KnowBase 锁定该作者持有和发布版，按专业所属行业分组。首次修订从 0 开始核对。相同操作号和相同正文查回原结果，异文、过期或持有冲突不写入。超时或回执不符只用原号 GET。回执含采用修订、分组归属和当时的完整路径。分类不改冻结定义、市场公开版、执行资格或费用。市场交接契约不变。

个人库按当前会话 GET `/api/web/v1/library/classification-branches` 取可见服务行业及专业分支。知识与两类方法共用 `classification` 筛选，研究对象行业仅适用于知识。列表先核本人，再按同组匹配并统计、分页。方法详情和列表返回 `classification`，无依据时为空值，有依据且明确未分类时归属为空字典。筛选时另报 `classification_pending`。旧的未声明查询参数直接拒绝。

迁移 0074 单独保存每次作者分类与原交接的引用，存在分类回执时拒绝降级。持有契约导出命令核对 KnowLab 的分类模型。另在相同位置用 `python -m scripts.export_specialties --check` 核对 KnowLab 用户端、KnowBench 用户端和管理端使用的路径投影、选取控件和文案，按应用核对消费锁。网页维护源在 KnowBase 用户端 `app/contracts/specialty.ts`、`app/components/common/specialty-picker.tsx` 和各语言包的 `specialty` 节。
