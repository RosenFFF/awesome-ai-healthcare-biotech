# 09. 药械注册申报 (FDA/NMPA)、openFDA 与药物警戒监控

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=fda-nmpa-pharmacovigilance) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖中美药械注册申报（FDA 510(k)/NDA/BLA 与中国 NMPA/CDE/CMDE/UDI）、openFDA/DailyMed/AccessGUDID 核心监管 API、FAERS/MAUDE 药物警戒信号挖掘算法库、CDISC/eCTD 电子申报自动化质检引擎及新一代监管情报 MCP Server 与 Agent Skills。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **1,107** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、跨行业信息差：百万级医药情报库的开源重构
商业医药数据库（如 Cortellis、医药魔方）与申报质检软件（如 Pinnacle 21 Enterprise）年费动辄数十万至数百万元，但其底层 **80% 原始数据均源于中美药监机构法定公开披露**：包括美国 `openFDA`、`DailyMed` 说明书（SPL）、`AccessGUDID` 器械库、橙皮书/紫皮书，以及中国 `NMPA`、`CDE`、`CMDE` 与 `udi.nmpa.gov.cn`。商业壁垒并非数据独占，而是**多源异构清洗、跟进报告去重及跨库唯一标识对齐（RxNorm / GMDN / UDI-DI）**。

### 二、核心技术选型路线
- **数据摄取与 AI 接入**：轻量监控与问答可直接挂载 `openfda-mcp-server` 或 `openpharma-org/fda-mcp`；全量回溯分析则须绕开 API 分页限制，复用 `FDA/openfda` 管道或 `AEOLUS (OMOP CDM)` 清洗 FAERS/MAUDE 季度包并按 CaseID 去重。
- **药物警戒（PV）信号挖掘**：采用“双层漏斗”架构——先用频数派指标（`PRR`/`ROR`）高召回初筛，再调用 FDA 开源的 `openEBGM` 执行经验贝叶斯收缩（GPS），抑制罕见事件小样本假阳性。
- **eCTD 与临床数据质检**：利用 `pharmaverse/admiral` 替代高成本传统 SAS 生成 ADaM 数据集，结合官方开源的 `cdisc-org/cdisc-rules-engine` 与 `RATools-for-eCTD` 构建提交前自动化预检流水线。

### 三、商业变现与合规避坑红线
- **变现场景**：① 出海器械 510(k) 实质等同对比器械（Predicate Chain）智能选型 SaaS；② 橙皮书与 CDE 目录联动的专利悬崖 BD 立项雷达；③ MAH 上市后药物警戒（PMS/PV）自动监测服务。
- **合规红线**：① **自发呈报偏差**：FAERS/MAUDE 计数绝非真实发病率，须剔除适应症混杂并显著标注统计免责声明；② **版权与 GxP 验证**：商业化嵌入 MedDRA 词表须获官方授权，正式注册递交工具链须满足 21 CFR Part 11 计算机化系统验证（CSV）；③ **采集边界**：国内数据优先对接 `udi.nmpa.gov.cn` 官方离线数据包，严守政务门户访问合规边界。

## ⚡ 实操落地路线

1. 多源监管数据增量同步：配置 openFDA API Key、DailyMed SPL v2 接口及中国 NMPA UDI 官方离线数据包，定时拉取最新药械获批批文、说明书黑框警告变更与召回通告。
2. 不良事件去重与标准词表对齐：针对 FAERS 与 MAUDE 季度分卷包，按 CaseID 与版本号剔除重复跟进报告，并借助 OHDSI/AEOLUS 词表将自由文本商品名统一映射至 RxNorm、SNOMED-CT 与 UDI-DI。
3. 双层漏斗药物警戒信号挖掘：构建药物-不良反应 2x2 列联表，先运行 ROR/PRR 与卡方检验实现高频风险扫描，再调用 openEBGM 经验贝叶斯收缩模型过滤小样本稀疏计数假阳性。
4. 竞品获批谱系与专利悬崖穿透：解析 FDA 510(k) 审评摘要 PDF 提取 Predicate Device 实质等同依赖树，并联表 FDA Orange/Purple Book 与 CDE《中国上市药品目录集》监控专利到期与首仿机会。
5. eCTD 递交前自动化 CI/CD 预检：使用 pharmaverse/admiral 生成可复现 CDISC ADaM 数据集，串联 CDISC Rules Engine 与 eCTD XML 骨架验证器拦截数据标准违例与跨节点死链。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Sources["中美监管法定公开数据源"]
        A1["openFDA API (FAERS / 510k / MAUDE)"]
        A2["DailyMed SPL & AccessGUDID UDI"]
        A3["NMPA / CDE / CMDE & 中国 UDI 库"]
    end
    subgraph ETL["数据清洗与标准化对齐层"]
        B1["CaseID 跟进报告去重与文本清洗"]
        B2["标准词表映射 (RxNorm / SNOMED / UDI-DI)"]
        B3["510(k) 摘要 PDF 解析与对比器械血缘抽取"]
    end
    subgraph Engine["核心算法与申报质检引擎"]
        C1["药物警戒失衡分析 (ROR / PRR / openEBGM)"]
        C2["CDISC Rules Engine (SDTM / ADaM 校验)"]
        C3["eCTD Backbone XML 与序列生命周期预检"]
    end
    subgraph App["AI Agent 情报与商业交付层"]
        D1["MCP Server (openFDA + 橙皮书专利融合)"]
        D2["竞品获批监控与 BD 专利悬崖预警看板"]
        D3["MAH 上市后安全监控 (PMS / PV) 自动报告"]
    end
    A1 --> B1
    A2 --> B2
    A3 --> B2
    A1 --> B3
    B1 --> B2
    B2 --> C1
    B2 --> D1
    B3 --> D2
    C1 --> D3
    C2 --> C3
    C3 --> D2
    D1 --> D2
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**FDA/openfda (Official ETL & Backend)**](https://github.com/FDA/openfda) | FDA 开放数据与 API | `GitHub Repo` | 必看核心 | ⭐ 727<br><sub>2026-06-08</sub> | openFDA 平台官方开源后端与数据工程仓库，包含基于 Python 和 Luigi 构建的完整监管数据抽取、清洗、实体对齐与 Elasticsearch 索引构建流水线。<br><sub>💡 完整开源了 FDA 官方如何清洗原始 FAERS XML/ASCII、MAUDE 文本、510(k) 清单及 UNII/NDC 标识符映射的底层逻辑，是企业绕开在线 API 限流、私有化构…</sub> | `git clone https://github.com/FDA/openfda.git，使用仓库内的 Python Bootstrap…` |
| 2 | [**openEBGM (经验贝叶斯药物警戒信号检测算法库)**](https://github.com/cran/openEBGM) | 药物警戒与不良事件信号挖掘 | `Framework` | 必看核心 | ⭐ 2<br><sub>2026-10-23</sub> | 实现 DuMouchel 经验贝叶斯伽马-泊松收缩（GPS）模型的标准 R 语言软件包，专用于从 FAERS 等大规模稀疏药物-不良事件列联表中稳健挖掘安全风险信号。<br><sub>💡 由 FDA 研究人员开发维护，采用贝叶斯收缩方法有效解决传统 PRR/ROR 在罕见不良事件（计数为 1~2 例）时极易产生剧烈波动和假阳性误报的统计学痛点。</sub> | `在 R 环境中执行 install.packages("openEBGM")，调用 processRaw() 构建期望计数并用 ebSco…` |
| 3 | [**DailyMed RESTful Web Services API**](https://dailymed.nlm.nih.gov/dailymed/app-dev-web-services.cfm) | FDA 开放数据与 API | `Data/API` | 必看核心 | —<br><sub>持续更新 (官方权威源)</sub> | 美国国立医学图书馆（NLM）运营的 FDA 获批上市药品结构化产品说明书（SPL）权威数据库与官方 API，覆盖处方药、OTC、生物制品的完整标签、适应症与 NDC 映射。<br><sub>💡 免鉴权开放 RESTful v2 接口，相比 openFDA 的药物标签端点更新更及时，支持按 SetID 追踪说明书历史修订版本、精细提取黑框警告（Boxed Warning）及辅料包装…</sub> | `调用 REST 端点：GET https://dailymed.nlm.nih.gov/dailymed/services/v2/spls…` |
| 4 | [**openFDA Official API Platform**](https://open.fda.gov/apis/) | FDA 开放数据与 API | `Data/API` | 必看核心 | —<br><sub>持续更新 (官方核心基础设施)</sub> | 美国 FDA 官方开放监管数据 API 枢纽，提供药品不良事件（FAERS）、说明书（SPL）、Drugs@FDA 获批记录、医疗器械 510(k)/PMA 审批、MAUDE 器械不良事件及召回通告等 20 余个核心 REST 端点。<br><sub>💡 无需复杂审批即可免费调用（申请 API Key 后配额大幅提升），基于 Elasticsearch 支持布尔检索与聚合统计（count），单平台贯通药品与医疗器械全生命周期监管记录。</sub> | `直接发起 HTTPS GET 请求，例如查询 FAERS 不良事件：https://api.fda.gov/drug/event.json…` |
| 5 | [**国家药品监督管理局 (NMPA) 政务与数据查询平台**](https://www.nmpa.gov.cn) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `Platform` | 必看核心 | —<br><sub>持续更新 (国家级官方门户)</sub> | 中国药品、医疗器械与化妆品最高监管机构官方门户，提供全品类获批产品批文数据库、生产经营企业许可资质、医疗器械分类目录及飞行检查召回公告检索。<br><sub>💡 中国医药与医疗器械合规商业情报的法定唯一基准源，覆盖国产/进口药品注册批件、境内第三类及进口医疗器械注册证、临床试验机构备案与质量抽检通告。</sub> | `访问官网“数据查询”专栏检索药品、医疗器械、化妆品注册与备案信息，核验产品批准文号、注册人（MAH）与有效期限。` |
| 6 | [**国家药监局药品审评中心 (CDE) 信息公开平台**](https://www.cde.org.cn) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `Platform` | 必看核心 | —<br><sub>持续更新 (官方审评中心)</sub> | 中国新药与仿制药技术审评核心机构门户，实时披露 IND/NDA/ANDA 受理动态、临床试验登记与信息公示、优先审评审批品种及《中国上市药品目录集》。<br><sub>💡 医药 BD 立项与竞品管线监控必看阵地，其中的《中国上市药品目录集》对应中国版“橙皮书”，收录参比制剂认定、专利信息及市场独占期等核心商业壁垒数据。</sub> | `通过官网“信息公开”与“申请人之窗”查阅每日受理品种目录、临床试验默示许可名单、突破性治疗公示及最新技术审评指导原则。` |
| 7 | [**pharmaverse/admiral (eCTD 临床分析数据集 ADaM 构建工具箱)**](https://github.com/pharmaverse/admiral) | eCTD 电子申报与器械 510(k) 质检 | `Framework` | 强烈推荐 | ⭐ 332<br><sub>2026-12-16</sub> | 由罗氏、GSK、强生等跨国药企在 pharmaverse 社区联合共建的模块化开源 R 框架，用于可复现地构建符合 FDA、EMA 与 NMPA eCTD 审评要求的 CDISC ADaM 数据集。<br><sub>💡 药企统计编程从高昂闭源 SAS 转向开源 R 生态的标杆项目，具备完整的单元测试覆盖率与 GxP 质量验证文档体系，支持肿瘤（admiralonco）、疫苗等专科扩展包。</sub> | `在 R 环境中执行 install.packages("admiral")，基于已映射的 SDTM 数据源链式派生 ADSL、ADAE、A…` |
| 8 | [**510k.fyi (FDA 510(k) 实质等同对比器械血缘图谱)**](https://github.com/wcedmisten/510k.fyi) | eCTD 电子申报与器械 510(k) 质检 | `GitHub Repo` | 强烈推荐 | ⭐ 12<br><sub>2026-09-03</sub> | 自动抓取并解析 FDA 510(k) Summary PDF 审批摘要的开源情报项目，从非结构化审评文档中提取实质等同对比器械（Predicate Device）编号，构建医疗器械获批谱系图。<br><sub>💡 解决了 openFDA 标准 API 不包含“对比器械（Predicate Device）关联关系”的重大情报盲区，通过解析 K 编号引用网络直观还原任一医疗器械的技术演进祖先链。</sub> | `参考仓库 Python 爬虫与 PDF 文本抽取流水线，自动下载 FDA 510(k) 公开摘要并利用正则抽取 K/P 审批编号构建 SQ…` |
| 9 | [**china-medical-device-regs (中国医疗器械法规库与 Agent Skill)**](https://github.com/Alynxiao/china-medical-device-regs) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `Agent Skill` | 强烈推荐 | ⭐ 7<br><sub>2026-12-15</sub> | 结构化汇总国家药监局（NMPA）、器审中心（CMDE）及多省局医疗器械条例、部门规章与技术审评指导原则的离线法规库及 AI Agent 辅助技能。<br><sub>💡 不仅可将分散在多部门网站的法规汇编编译为单文件离线高速检索网页，还原生封装了兼容 Claude Code 与 Codex 的智能体技能，大幅提速器械注册专员（RA）法规查新。</sub> | `git clone https://github.com/Alynxiao/china-medical-device-regs.git，可…` |
| 10 | [**openfda-mcp-server (全端点 openFDA 模型上下文协议服务)**](https://github.com/cyanheads/openfda-mcp-server) | 监管情报 MCP 与 Agent 技能 | `MCP Server` | 强烈推荐 | ⭐ 6<br><sub>2026-12-29</sub> | 支持 STDIO 与 Streamable HTTP 的高可靠 openFDA MCP Server，向 AI 智能体暴露药品不良事件、召回、说明书、短缺、NDC 及 510(k) 器械审批检索工具。<br><sub>💡 原生支持限流重试、API Key 注入及复杂 Lucene 查询语法转译，并内置 openfda-guide 智能体技能防止大模型在拼写 openFDA 嵌套字段名时产生幻觉。</sub> | `通过 npx @cyanheads/openfda-mcp-server 启动，并在 Claude Desktop、Cursor 或自定义…` |
| 11 | [**AutonLab/fda_maude (医疗器械不良事件批量清洗管道)**](https://github.com/autonlab/fda_maude) | 药物警戒与不良事件信号挖掘 | `GitHub Repo` | 强烈推荐 | ⭐ 1<br><sub>2023-10-27</sub> | 卡内基梅隆大学 AutonLab 开源的 FDA MAUDE 医疗器械不良事件数据库自动化拉取、解压与扁平化清洗脚本，适用于上市后器械安全监控（PMS）与故障模式定量分析。<br><sub>💡 妥善处理了 FDA 历年 MAUDE 导出文件编码不统一、分隔符错位与多表关联（Master/Device/Patient/Text 叙述表）难题，大幅降低器械不良事件 NLP 挖掘门槛。</sub> | `git clone https://github.com/AutonLab/fda_maude.git，运行 Python 批处理脚本自动…` |
| 12 | [**faers-signal (openFDA 实时失衡分析信号检测框架)**](https://github.com/belalzaky/faers-signal) | 药物警戒与不良事件信号挖掘 | `GitHub Repo` | 强烈推荐 | ⭐ 1<br><sub>2026-07-30</sub> | 直连 openFDA FAERS 实时接口的 Python 药物警戒分析工具，自动构建 2x2 列联表并计算比例报告比（PRR）、报告比值比（ROR）、卡方值及 Evans 判定准则。<br><sub>💡 代码简洁透明，无需预先下载数百 GB 的离线包即可针对特定目标靶点药物实时拉取 openFDA API 数据，并内置阳性和阴性对照药物压力测试集。</sub> | `git clone https://github.com/belalzaky/faers-signal.git && pip instal…` |
| 13 | [**AccessGUDID Medical Device UDI API**](https://accessgudid.nlm.nih.gov/api/v2) | FDA 开放数据与 API | `Data/API` | 强烈推荐 | —<br><sub>持续更新 (v2 稳定版)</sub> | 全球医疗器械唯一标识数据库（GUDID）官方公共查询接口 v2，提供在美上市医疗器械的设备标识符（DI）、型号规格、灭菌参数、GMDN 术语及版本变更历史。<br><sub>💡 支持直接传入医院扫码枪获取的完整 UDI 条码进行自动分段解析（parse_udi），并返回 MRI 兼容性、是否无菌、一次性使用标记及全球医疗器械命名（GMDN）分类映射。</sub> | `通过 GET https://accessgudid.nlm.nih.gov/api/v2/devices/lookup.json?di=…` |
| 14 | [**国家药监局医疗器械唯一标识 (UDI) 数据库**](https://udi.nmpa.gov.cn) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `Data/API` | 强烈推荐 | —<br><sub>持续更新 (官方公共数据库)</sub> | 中国境内上市医疗器械唯一标识（UDI-DI）官方公共数据库，汇总第一/二/三类器械的产品标识、包装层级、存储操作条件、注册备案号及医保医用耗材代码映射。<br><sub>💡 中国药监体系内罕见提供规范化全量/增量离线数据包下载与开放 API 对接的官方高价值库，直接桥接医疗器械注册证号、生产企业与国家医保耗材分类编码。</sub> | `访问 udi.nmpa.gov.cn 在线查询或注册申请数据包下载/API 接口授权，实现企业 ERP、医院 SPD 与竞品器械台账同步。` |
| 15 | [**openpharma-org/fda-mcp (融合橙皮书/紫皮书专利情报的 FDA MCP)**](https://github.com/openpharma-org/fda-mcp) | 监管情报 MCP 与 Agent 技能 | `MCP Server` | 前沿追踪 | ⭐ 5<br><sub>2026-03-10</sub> | 面向医药商业情报与立项尽调的深度 MCP Server，将 openFDA 实时接口与本地缓存的 FDA Orange Book（化药专利、市场独占期、TE 代码）及 Purple Book（生物类似药）关联查询。<br><sub>💡 打通了“安全性/审批数据（openFDA）”与“商业排他权保护壁垒（橙皮书专利到期日与紫皮书生物制品排他期）”，极适合医药投研、BD 尽调与仿制药抢仿时机研判。</sub> | `克隆 https://github.com/openpharma-org/fda-mcp 安装运行，自动初始化本地 Orange/Purp…` |
| 16 | [**gxp-agent-skills (医药 GxP 质量合规与注册申报 Agent 技能集)**](https://github.com/opvia/gxp-agent-skills) | 监管情报 MCP 与 Agent 技能 | `Agent Skill` | 前沿追踪 | ⭐ 0<br><sub>2026-12-24</sub> | 专为制药、生物技术与医疗器械 QA/RA 团队打造的开源 Agent Skills 集合，内置直连 api.fda.gov 的 510(k) 审批路径核查、药品短缺追踪及 GxP 合规审查工作流。<br><sub>💡 贴合药械企业真实 GxP 质量管理与法规事务（RA）规范设计，把零散的 FDA 接口查询固化为可审计、标准化的自然语言合规调研 SOP。</sub> | `git clone https://github.com/opvia/gxp-agent-skills.git，将对应 SKILL.md…` |
| 17 | [**adepedia-on-ohdsi (基于 AEOLUS 与 OMOP CDM 的 FAERS 标准化管道)**](https://github.com/adepedia/adepedia-on-ohdsi) | 药物警戒与不良事件信号挖掘 | `Workflow` | 进阶扩展 | ⭐ 9<br><sub>2019-05-09</sub> | 融合 AEOLUS 框架与 OHDSI OMOP 通用数据模型的 FAERS 清洗工作流，实现原始季度报告病例去重，并将非标药品名与结局统一映射至 RxNorm 与 SNOMED-CT。<br><sub>💡 直击原始 FAERS 数据最大的工程痛点——“同一病例多次跟进重复上报”与“拼写混乱的自由文本药名”，打通被动不良事件监测与真实世界电子病历（EHR）联合分析。</sub> | `参照仓库 SQL 与 ETL 脚本，在 PostgreSQL 数据库中加载 OHDSI 标准词表（Athena）并对 FAERS 季度原始…` |
| 18 | [**RATools-for-eCTD (开源 eCTD 3.2.2 编排发布与校验系统)**](https://github.com/PharmaRA/RATools-for-eCTD) | eCTD 电子申报与器械 510(k) 质检 | `GitHub Repo` | 进阶扩展 | ⭐ 3<br><sub>2026-12-15</sub> | 基于 .NET 与 React 构建的开源 eCTD 电子通用技术文档发布与生命周期管理系统，支持 US FDA eCTD v3.2.2 目录骨架（index.xml / us-regional.xml）生成、MD5 校验与叶子节点验证。<br><sub>💡 清晰呈现了商业 eCTD 编译发布软件（Publishing Tools）的内部黑盒机制，支持序列增量管理（0000 初始序列及后续增补序列）与提交前死链、文件命名及节匹配预检。</sub> | `克隆 https://github.com/PharmaRA/RATools-for-eCTD，启动 .NET 后端 API 与 Reac…` |
| 19 | [**nmpa-device-search (NMPA 医疗器械数据检索导出工具)**](https://github.com/cniven1978/nmpa-device-search) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `GitHub Repo` | 进阶扩展 | ⭐ 2<br><sub>2026-12-10</sub> | 面向国家药监局医疗器械十余个公开子库（境内/进口注册备案、生产经营许可等）的开源查询与结构化导出工具，支持输出 Excel、CSV 与 JSON 格式。<br><sub>💡 支持跨境内/进口器械注册与备案子库联动检索，方便医疗器械研发立项与市场准入团队批量整理同品种获批竞品的结构组成、适用范围与许可证有效期。</sub> | `克隆仓库 git clone https://github.com/cniven1978/nmpa-device-search.git 并…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] ICH eCTD v4.0 全球强制切换周期：跟踪 FDA、EMA、PMDA 与中国 NMPA 从 eCTD v3.2.2 向基于 HL7 RPS 双向消息标准的 eCTD v4.0 迁移路线及开源校验器演进。
- [ ] FDA R-Submissions 原生统计递交生态：关注 R Consortium 与 FDA 推进的临床试验全 R 代码及交互式 Shiny 审评应用直接封装入 eCTD Module 5 的标准化实践。
- [ ] 领域大模型赋能 510(k) 与临床评价报告（CER）撰写：结合 GxP Agent Skills 自动比对最新 CMDE/FDA 指导原则、ISO/IEC 共识标准与同品种对比器械技术参数。
- [ ] 主动药物警戒（Active PV）与真实世界证据（RWE）融合：从被动自发呈报的 FAERS 统计监测转向基于 OHDSI OMOP CDM 跨院电子病历的主动因果推断信号验证。
- [ ] ICH M11 临床电子结构化方案（CeSHarP）：追踪临床试验方案从非结构化文档转向机器可读数字标准并直连 CDISC 数据集定义与 eCTD 编排管线的落地进展。
- [ ] 中国 NMPA UDI 与医保医用耗材编码全链路贯通：关注国家药监局 UDI 数据库与医保分类代码、医院 SPD 供应链及上市后不良事件自动监测接口的数据联动红利。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
