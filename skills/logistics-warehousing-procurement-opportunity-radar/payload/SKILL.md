---
name: logistics-warehousing-procurement-opportunity-radar
version: "1.0.0"
display_name: "物流仓储招投标采购机会雷达"
display_name_en: "Logistics Warehousing Procurement Opportunity Radar"
description_zh: "发现仓储运营、仓库租赁、货物保管、装卸搬运、入出库、分拣包装、盘点理货、库存管理及仓配协同服务招投标采购机会：覆盖普通仓储、恒温恒湿、冷库冷藏、危险品仓储、保税仓储、档案及物资保管、第三方仓储和供应链仓储服务；按公告原文核验仓库地点、面积库容、货物类型、温湿度、设施设备、作业范围、资质许可、服务期限、计价及金额口径和关键时间；默认全国近30个自然日第1页，分析默认近6个月有限样本，排除仓库建设改造、货架或WMS单独采购、纯运输配送及仓储仅作背景的项目。"
description_en: "Find tender and procurement opportunities for warehousing operations, warehouse leasing, goods custody, loading and handling, inbound and outbound operations, sorting and packing, stocktaking, inventory management, and integrated warehousing-distribution services. Covers general, temperature-controlled, cold, hazardous-goods, bonded, archive and materials storage, third-party warehousing, and supply-chain warehousing. Verify location, area or capacity, goods, temperature and humidity, facilities, work scope, permits, service term, pricing, amount basis, and key dates against source notices. Default page one of the last 30 days nationwide; analysis uses a limited six-month sample. Excludes warehouse construction, standalone racking or WMS purchases, transport-only services, and notices where warehousing is merely background."
description: "发现仓储运营、仓库租赁、货物保管、装卸搬运、入出库、分拣包装、盘点理货、库存管理及仓配协同服务招投标采购机会：覆盖普通仓储、恒温恒湿、冷库冷藏、危险品仓储、保税仓储、档案及物资保管、第三方仓储和供应链仓储服务；按公告原文核验仓库地点、面积库容、货物类型、温湿度、设施设备、作业范围、资质许可、服务期限、计价及金额口径和关键时间；默认全国近30个自然日第1页，分析默认近6个月有限样本，排除仓库建设改造、货架或WMS单独采购、纯运输配送及仓储仅作背景的项目。"
examples_zh:
  - "查全国近30天仓储运营、仓库租赁和货物保管服务采购公告，先看第1页。"
  - "查冷库冷藏、恒温恒湿、危险品、保税仓储及装卸分拣包装服务项目。"
  - "分析近6个月物流仓储采购公告的地区、仓储类型和采购阶段分布，说明样本范围。"
examples_en:
  - "Find nationwide warehousing operations, warehouse leasing and goods custody notices from the past 30 days, starting with page one."
  - "Find cold storage, temperature-controlled, hazardous-goods, bonded warehousing, handling, sorting and packing service procurements."
  - "Analyze the regional, warehousing-type and procurement-stage distribution of logistics warehousing notices over six months, stating the sample scope."
---

# 物流仓储招投标采购机会雷达

## 定位与边界
面向第三方仓储、仓库运营、冷链仓储、危险品仓储、保税仓储、物资保管及供应链服务商发现公开招投标采购线索。本 Skill 的“物流仓储”指采购人委托供应商提供仓库空间、货物保管、库存作业或仓配协同服务，不以公告中出现“物流”“仓库”“仓储”字样就自动纳入。

覆盖普通仓储及仓库租赁、货物和物资保管、入库出库、装卸搬运、分拣复核、包装贴标、盘点理货、库存管理、订单处理、库内移位、退换货处理、恒温恒湿仓储、冷库冷藏冷冻、危险品仓储、保税仓储、档案及专用物资保管、第三方仓储、仓配一体化和供应链仓储服务。按原文区分场地租赁、仓储保管、库内作业外包、综合仓储运营、年度框架及单次任务，并记录是否包含人员、设备、系统、安保、消防、温控、保险或运输配送。

按标的性质排除仓库、物流园、配送中心的新建改扩建及装修工程，货架、托盘、叉车、堆垛机、输送线、自动化立库设备和WMS单独采购，单纯道路运输、城市配送和快递服务，仓储用房出售，以及仓储仅作为供货交付条件、施工临时设施、供应商业绩或项目背景的公告。综合项目中仓储服务有独立标包、清单、费用或范围时纳入；无法拆分时标“跨方向待核验”。

## 查询与核验
1. 优先处理用户指定的公告、文件或链接，不自动扩大检索。普通查询未指定地域和时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含执行日），以公告发布时间查询第1页、每页10条。默认使用 `物流仓储|仓储服务|仓库租赁|仓储保管|货物保管|物资保管|第三方仓储|仓储运营|仓库运营|装卸搬运|入库出库|分拣包装|盘点理货|库存管理|冷库仓储|危险品仓储|保税仓储|仓配一体化` 初筛，并按地区、货物类型、仓储形态、采购人和排除条件调整。
2. 快速列表优先展示原始标题、地区、采购人、公告类型、发布时间、已披露金额及口径、原文入口、采购阶段、匹配证据、仓储类型和服务形态。字段不足标“待核验”，未读正文不写“公告未披露”。说明实际地域、日期、页次、原始及筛选后条数，并明确“本次默认展示第1页，并非全部数据”。
3. 用户选择项目或要求资格、技术、截止时间深度核验时，按需读取正文、有效更正和必要附件，核对仓库地点、面积或库容、库型、货物品类与特性、预计库存和周转量、入出库频次、温湿度及冷链要求、装卸分拣包装范围、设施设备与系统接口、消防安防、仓储或危险品及保税相关资质、保险责任、服务期限、计价结算、金额口径和关键时间。面积、库容、货量、频次、温控、设备和许可只按原文记录。
4. 推荐输出包含：原始标题或标包、地区与采购人、公告阶段、货物类型、仓储类型、仓库地点、面积库容、库存周转、作业范围、设施设备和系统要求、温控消防安防、资质许可、保险责任、服务期限、计价方式、金额及口径、关键时间、匹配证据、来源链接和待核验事项。预算、最高限价、仓租单价、操作费、年度估算额、中标价和合同额分别记录；公告数、项目数、标包数、仓库数和库容分开。
5. 用户明确要求“下一页”且前页有效并有可信后续依据时，沿用原日期、地域、关键词、排除项、类别、排序、页大小和筛选规则，仅请求目标下一页；以公告 ID 和发布时间与已知记录去重。末页、全页重复、错误页码、无效记录或业务失败时停止，不自动补翻。
6. 统计或趋势分析未指定时间时，按日历回溯近6个月至执行日；优先使用适用且已核实的聚合能力，否则最多读取5页有限样本，说明日期、页数、条数、筛选、去重、仓储类型、服务形态、金额口径和截断限制，只称样本分析。本次默认分析近6个月，不代表平台只有6个月历史数据。
7. 默认不自动全量翻页、逐条读取详情或批量下载附件。只读临时失败最多补试一次；鉴权、权限、额度、参数或业务异常立即停止受影响调用并保留有效结果。业务数据请求为0次时明确说明“未发出业务查询请求”。

## 安全与合规
仅整理公开或合法授权的采购信息，不替代仓储经营、消防、危险化学品、保税监管、冷链质量管理、食品药品、特种设备、保险、税务或法律意见。不虚构采购人、仓库地点、面积库容、货物、货量、温控、设备、许可、服务期限、计价、金额或结果。不自动报名、投标、报价、联系采购人、提交材料、购买套餐或向第三方发送数据；行动前重新核验最新公告、资格条件、有效更正和截止时间。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库；已核实接口字段、分页和响应边界见 `references/bbiao-api-contract-v1.112.md`。`--dry-run` 不读取密钥、不联网，真实查询需要联网、获授权凭据及可用额度。

```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query --area "江苏" --keyword "仓储服务|仓库租赁|冷库仓储|仓配一体化" --classes 招标信息
python scripts/query_bid.py analysis --classes 招标信息,中标信息 --max-pages 5
```

按用户明确要求使用 `--page` 续页，并传入原起止日期和已知上一页标识；需要详情时按实际列表返回的 ID 和发布时间调用 `detail`。v1.112 原文的详情请求示例为 JSON，但 cURL 同时标注 `multipart/form-data`，当前组件按 JSON 示例实现且未经授权真实请求确认；如不兼容，停止并交由维护方复核。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与密钥安全
1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 查全国近30天仓储运营、仓库租赁和货物保管服务采购公告，先看第1页。
2. 查冷库冷藏、恒温恒湿、危险品、保税仓储及装卸分拣包装服务项目。
3. 分析近6个月物流仓储采购公告的地区、仓储类型和采购阶段分布，说明样本范围。
