# 02. 全球临床试验数据库、受试者招募匹配与方案设计

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=clinical-trials-matching) · [📥 待补充留空区](../BACKLOG.md)

> 覆盖全球临床试验注册库（ClinicalTrials.gov API v2 / AACT）、AI 受试者入排标准匹配（TrialGPT / MatchMiner / Criteria2Query）、数据驱动方案优化（TrialPathfinder / PyTrial）、OMOP CDM / OHDSI 真实世界证据生态以及 REDCap / LibreClinica / CDISC 临床电子数据采集与监管核查的完整开源技术栈。

**本专题统计**：收录 **18** 条精选资源 ｜ GitHub 累计 **2,864** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、 跨行业信息差与商业痛点
全球约 **80% 的临床试验因受试者招募延误而超期**，核心管线单日延期损失可达数十万美元；超 30% 的试验因照搬经验性过严入排条件而被迫中期修订方案（Protocol Amendment）。跨界团队常误以为“爬取注册库+向量检索”即是患者匹配，实则核心壁垒在于**非结构化入排逻辑（时间窗、治疗线数、基因突变位点、实验室阈值）与医院异构病历（EHR）间的语义与标准鸿沟**。

### 二、 开源技术栈选型架构
1. **试验情报底座**：实时检索与 Agent 调用首选免密钥的 **ClinicalTrials.gov API v2** 及 **MCP Server**；大规模管线竞争分析与统计挖掘则必须切入每日同步的 **AACT PostgreSQL 数仓**。
2. **RWD 治理与方案设计**：院内真实世界数据（RWD）标准化以 **OMOP CDM + OHDSI** 为全球事实标准。立项期用 **ATLAS** 查看入排损耗漏斗，结合 **TrialPathfinder**（基于 Shapley 值量化放宽排他标准）与 **PyTrial / TrialBench** 预测脱落率与成功率，从源头扩大合格患者池。
3. **受试者智能匹配**：院内队列初筛采用 **Criteria2Query** 将入排文本编译为 OMOP SQL；细粒度筛查采用 NIH 开源的 **TrialGPT** 输出逐条证据判定；肿瘤精准试验则结合 **MatchMiner**（基因组匹配）与 **mCODE SMART on FHIR** 嵌入诊间系统。
4. **数据采集与申报核查**：研究者发起试验（IIT）依托 **REDCap（配合 PyCap / REDCapR）** 或完全开源的 **LibreClinica**，递交前通过 **CDISC CORE 规则引擎**完成 SDTM/ADaM 合规校验。

### 三、 商业变现与合规避坑红线
高价值变现聚焦 **SMO 按入组结果付费智能招募**、**药企方案可行性仿真 SaaS** 及基于 **OHDSI HADES 的单臂试验外部对照臂（ECA）构建**。**三大合规红线**：① 严禁将未脱敏患者 PHI 病历上传公有云大模型（须满足 HIPAA/GDPR/个保法及人遗办规范，采用院内私有化部署或联邦查询）；② **REDCap 非开源商用授权**（仅限签约非营利机构免费，商业 SaaS 封装属侵权，商用底座应选 LGPL 协议的 LibreClinica）；③ 新药注册申报（IND/NDA）所用的 EDC 必须具备完整稽查轨迹并通过 **FDA 21 CFR Part 11 与 ICH-GCP 计算机化系统验证（CSV）**。

## ⚡ 实操落地路线

1. 试验情报汇聚与竞品扫描：通过 AACT 本地化 PostgreSQL 数仓执行同适应症历史试验 SQL 挖掘，结合 ClinicalTrials.gov API v2 / MCP 实时同步全球在研与招募中（Recruiting）试验方案。
2. 院内 RWD 标准化治理：使用 OHDSI WhiteRabbit 扫描医院源端 HIS/EMR 表结构，将异构临床与检验数据 ETL 映射至 OMOP CDM v5.4 标准词表，并运行 DataQualityDashboard 完成超 3,300 项数据质控。
3. 数据驱动方案优化与可行性测算：立项阶段利用 TrialPathfinder 评估入排条款对风险比（HR）的 Shapley 贡献以安全放宽冗余限制，在 OHDSI ATLAS 中生成入排损耗漏斗（Attrition）并借由 PyTrial / TrialBench 预估试验脱落率与周期。
4. 两阶段受试者精准匹配：先用 Criteria2Query 将试验入排文本转为 OMOP SQL 在院内做大规模初筛（肿瘤患者同步经 MatchMiner / mCODE FHIR 校验 NGS 靶点变异），再由院内私有化部署的 TrialGPT 针对候选患者自由文本病程记录输出逐条可解释证据链供临床研究协调员（CRC）终审。
5. 合规临床数据采集与监管递交：受试者知情入组后，通过 LibreClinica（注册试验）或 REDCap + PyCap/REDCapR（IIT 研究）采集 eCRF 随访数据，联合 OHDSI HADES 构建外部对照臂（如需），最终经 CDISC Rules Engine (CORE) 完成 SDTM/ADaM 申报合规校验。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Registry["1. 全球临床试验库与院内数据源"]
        CT["ClinicalTrials.gov API v2 / MCP"]
        AACT["AACT PostgreSQL (全量试验数仓)"]
        EHR["医院 EHR 病历 / 肿瘤 NGS 基因组"]
    end
    subgraph Design["2. RWD 标准化与试验方案优化"]
        OMOP["OMOP CDM + DataQualityDashboard"]
        TP["TrialPathfinder / PyTrial (入排优化与成败预测)"]
        ATLAS["OHDSI ATLAS (队列可行性与入排损耗漏斗)"]
    end
    subgraph Matching["3. 受试者智能筛查与精准招募"]
        C2Q["Criteria2Query (入排文本转 OMOP SQL)"]
        TGPT["TrialGPT (LLM 逐条可解释匹配与证据溯源)"]
        MM["MatchMiner / mCODE FHIR (诊间精准试验触达)"]
    end
    subgraph Capture["4. 临床数据采集与监管递交"]
        EDC["REDCap + PyCap / LibreClinica (eCRF 采集)"]
        HADES["OHDSI HADES (外部对照臂 ECA / RWE 分析)"]
        CDISC["CDISC Rules Engine (SDTM / ADaM 合规核查)"]
    end
    AACT --> TP
    EHR --> OMOP
    OMOP --> ATLAS
    TP --> ATLAS
    ATLAS --> C2Q
    CT --> TGPT
    C2Q --> TGPT
    EHR --> MM
    TGPT --> MM
    MM --> EDC
    OMOP --> HADES
    EDC --> CDISC
    HADES --> CDISC
```

## 📚 精选索引表（共 18 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**OMOP Common Data Model (CDM)**](https://github.com/OHDSI/CommonDataModel) | OMOP CDM 与 OHDSI 真实世界数据生态 | `GitHub Repo` | 必看核心 | ⭐ 1.11k<br><sub>2026-10-28</sub> | 全球开源医疗真实世界数据研究联盟 OHDSI 的核心通用数据模型规范与建表 DDL 仓库，将跨国异构医院 EMR、医保理赔及专病库统一映射为标准化表结构与标准医学词表（SNOMED/RxNorm/LOINC）。<br><sub>💡 原生支持 PostgreSQL、SQL Server、Oracle、BigQuery、Snowflake、Spark 等十余种数据库方言，支撑全球数亿患者级别的“数据不出院、分析代码下发”…</sub> | `Rscript -e "remotes::install_github('OHDSI/CommonDataModel')"` |
| 2 | [**OHDSI ATLAS**](https://github.com/OHDSI/Atlas) | OMOP CDM 与 OHDSI 真实世界数据生态 | `Platform` | 必看核心 | ⭐ 341<br><sub>2026-12-10</sub> | 基于 OMOP CDM 的旗舰级开源临床科研与队列发现 Web 交互平台，支持医学研究人员零代码配置复杂临床表型（Phenotype）、标准概念集与时间窗约束，秒级测算合格受试者规模。<br><sub>💡 内置极具实战价值的入排漏斗损耗可视化（Attrition Visualization），能直观展示每一条纳入/排除条件在真实医院人群中筛掉了多少比例的患者，是临床试验立项可行性评估（Fea…</sub> | `搭配 OHDSI/WebAPI 使用 Docker 容器化部署并连接 OMOP CDM 数据库` |
| 3 | [**PyCap (REDCap Python SDK)**](https://github.com/redcap-tools/PyCap) | REDCap 与开源临床电子数据采集 (EDC) | `GitHub Repo` | 必看核心 | ⭐ 220<br><sub>2026-12-26</sub> | 连接全球超 7,000 家学术医疗中心标配临床电子数据采集平台 REDCap（projectredcap.org）的核心开源 Python 客户端，实现 REDCap 临床试验数据库的自动化脚本交互。<br><sub>💡 全面封装电子病例报告表（eCRF）记录读写、数据字典（Metadata）同步、纵向随访事件管理与知情同意附件传输，可直接导出为 Pandas DataFrame 接入自动化逻辑核查（Edi…</sub> | `pip install PyCap` |
| 4 | [**The Book of OHDSI**](https://ohdsi.github.io/TheBookOfOhdsi/) ([GitHub](https://github.com/OHDSI/TheBookOfOhdsi)) | OMOP CDM 与 OHDSI 真实世界数据生态 | `Guide` | 必看核心 | ⭐ 135<br><sub>2024-09-16</sub> | OHDSI 社区官方编写的体系化开源权威指南，完整讲解 OMOP 通用数据模型设计哲学、标准医学词表体系、医院数据 ETL 治理、队列入排定义与临床研究质量控制规范。<br><sub>💡 全球药企 RWE 团队与三甲医院临床大数据中心的必读方法论指南，包含丰富的临床队列复现实例与多语种社区译本，彻底打通医疗信息学与流行病学统计之间的认知壁垒。</sub> | `直接在线免费阅读或克隆仓库通过 R Bookdown 本地编译` |
| 5 | [**TrialPathfinder**](https://github.com/RuishanLiu/TrialPathfinder) | 临床试验方案设计与结果预测 | `Framework` | 必看核心 | ⭐ 70<br><sub>2022-01-05</sub> | 斯坦福大学发表于《Nature》的临床试验方案入排标准数据驱动优化框架，利用真实世界电子病历数据（RWD）做临床试验仿真（Trial Emulation），系统评估并优化入排标准设计。<br><sub>💡 引入 Shapley 值严谨量化单条入排规则（如胆红素/血小板阈值、既往治疗史）对总生存期风险比（HR）的真实影响，指导申办方安全放宽过度严苛的传统经验门槛，平均可将合格患者池扩大一倍以上。</sub> | `git clone https://github.com/RuishanLiu/TrialPathfinder.git && pip in…` |
| 6 | [**AACT (Aggregate Analysis of ClinicalTrials.gov)**](https://aact.ctti-clinicaltrials.org/) | 全球临床试验数据库与检索接口 | `Data/API` | 必看核心 | —<br><sub>每日同步更新 / 活跃维护</sub> | 由杜克大学与美国 FDA 联合发起的 CTTI 组织维护的结构化临床试验数仓，每日自动同步全量 ClinicalTrials.gov 数据并清洗拆分为 40 余张规范化 PostgreSQL 关系表。<br><sub>💡 提供免费直连的公共云端只读 PostgreSQL 实例及每日全量数据快照，彻底解决单条 REST API 无法跨数十万项临床试验执行复杂 SQL 聚合统计、申办方竞争格局分析与历史失败率挖…</sub> | `psql --host aact-db.ctti-clinicaltrials.org --port 5432 --username <y…` |
| 7 | [**REDCapR**](https://github.com/OuhscBbmc/REDCapR) | REDCap 与开源临床电子数据采集 (EDC) | `GitHub Repo` | 强烈推荐 | ⭐ 139<br><sub>2026-11-09</sub> | 专为生物统计学家与临床数据管理员（DM）打造的 CRAN 官方收录 R 语言 REDCap API 接口包，实现从 REDCap 采集端到 R 统计建模环境的高容错、可复现数据管道。<br><sub>💡 原生支持大数据量自动分块拉取（Batching）以规避多中心大型队列超时，提供严格的字段类型映射校验与安全凭据隔离方案，无缝衔接临床试验期中统计分析报告自动化生成。</sub> | `install.packages("REDCapR")` |
| 8 | [**Criteria2Query**](https://github.com/OHDSI/Criteria2Query) | 受试者招募与入排标准匹配 | `GitHub Repo` | 强烈推荐 | ⭐ 81<br><sub>2026-03-01</sub> | 哥伦比亚大学 Weng Lab 联合 OHDSI 开源的临床入排标准自然语言转查询引擎，自动将自由文本入排条件编译为可在 OMOP CDM 数据库上直接运行的标准化队列查询（JSON/SQL）。<br><sub>💡 打通“非结构化试验方案文本”与“医院结构化真实世界数据库”的核心桥梁，支持医学概念实体识别、时间窗口逻辑抽取、OHDSI 标准词表映射及大模型增强的人机协同校验。</sub> | `通过 Docker 或 Maven 构建 Web 服务并连接本地 OHDSI WebAPI 与 OMOP CDM 数据库` |
| 9 | [**MatchMiner**](https://github.com/dfci/matchminer) | 受试者招募与入排标准匹配 | `Platform` | 强烈推荐 | ⭐ 55<br><sub>2026-10-28</sub> | 哈佛医学院附属丹娜法伯癌症研究院（DFCI）研发并投入临床生产运营的开源精准肿瘤临床试验匹配平台，支持患者二代测序（NGS）基因组变异图谱与临床特征的自动化匹配。<br><sub>💡 设计了结构化临床试验分子入排标记规范（CTML），包含基因组规则引擎与 MatchMiner-AI 模块，已在丹娜法伯真实临床场景促成数百例晚期肿瘤患者精准入组靶向治疗试验。</sub> | `git clone https://github.com/dfci/matchminer.git && docker compose up` |
| 10 | [**OHDSI HADES**](https://github.com/OHDSI/Hades) | OMOP CDM 与 OHDSI 真实世界数据生态 | `Framework` | 强烈推荐 | ⭐ 33<br><sub>2026-12-10</sub> | 构建在 OMOP CDM 之上的大规模真实世界证据（RWE）开源 R 语言分析包集群，广泛用于单臂临床试验外部对照臂（ECA）构建、比较效果研究及上市后 IV 期药物警戒分析。<br><sub>💡 聚合了 CohortMethod（倾向性评分与因果推断）、PatientLevelPrediction（个体风险预测）、CohortDiagnostics 等数十个经过 FDA / EMA…</sub> | `remotes::install_github("OHDSI/Hades")` |
| 11 | [**PyTrial**](https://github.com/RyanWangZf/PyTrial) | 临床试验方案设计与结果预测 | `Framework` | 强烈推荐 | ⭐ 5<br><sub>2024-01-08</sub> | 面向临床试验全生命周期的模块化 PyTorch 机器学习开源框架，覆盖患者-试验匹配、分期试验结果预测、相似试验检索、研究中心（Site）选址推荐及隐私保护合成患者数据生成。<br><sub>💡 内置 Trial2Vec（零样本试验语义检索）、DeepEnroll、HINT 等十余种前沿临床试验算法，采用统一简洁的 fit/predict 接口，极大降低药企 AI 团队算法基准对比…</sub> | `pip install pytrial` |
| 12 | [**HINT (Clinical Trial Outcome Prediction)**](https://github.com/futianfan/clinical-trial-outcome-prediction) | 临床试验方案设计与结果预测 | `Paper/Benchmark` | 前沿追踪 | ⭐ 174<br><sub>2025-06-24</sub> | 发表于《Cell Patterns》的临床试验各分期（Phase I/II/III）成败预测基准与层次交互网络（HINT），联合建模药物分子图谱、疾病靶点网络与临床试验入排方案文本多模态信息。<br><sub>💡 提供业内最广泛采用的 TOP 临床试验结果预测基准数据集与端到端评估脚本，适用于新药管线 BD 交易尽调估值、生物医药投资过会概率量化及临床方案风险早期预警。</sub> | `git clone https://github.com/futianfan/clinical-trial-outcome-predict…` |
| 13 | [**CDISC Rules Engine (CORE)**](https://github.com/cdisc-org/cdisc-rules-engine) | REDCap 与开源临床电子数据采集 (EDC) | `GitHub Repo` | 前沿追踪 | ⭐ 129<br><sub>2026-12-11</sub> | 国际临床数据交换标准协会（CDISC）官方开源的核心规则校验引擎（CDISC CORE），用于对临床试验递交数据集（SDTM、ADaM、SEND）及统一研究定义模型（USDM）执行监管级自动化一致性核查。<br><sub>💡 打破商业闭源验证工具在 FDA / NMPA / PMDA 新药申报数据合规核查环节的长期壁垒，支持 CLI 与 Python 模块化集成，打通从开源 EDC 数据导出到药监机构电子递交（…</sub> | `git clone https://github.com/cdisc-org/cdisc-rules-engine.git && pyth…` |
| 14 | [**ClinicalTrials.gov MCP Server**](https://github.com/cyanheads/clinicaltrialsgov-mcp-server) | 全球临床试验数据库与检索接口 | `MCP Server` | 前沿追踪 | ⭐ 105<br><sub>2026-12-29</sub> | 基于 Model Context Protocol (MCP) 封装 ClinicalTrials.gov API v2 的高质量服务端，赋能 Claude、Cursor 及各类医疗大模型 Agent 实时查询全球在研试验并执行患者初筛。<br><sub>💡 同时支持 STDIO 与 Streamable HTTP 协议，内置多条件试验搜索、NCT 完整方案解析、临床试验状态统计及候选试验匹配工具，助力快速搭建医疗科研与患者咨询 Agent。</sub> | `npx @cyanheads/clinicaltrialsgov-mcp-server` |
| 15 | [**TrialBench (ML2ClinicalTrials)**](https://github.com/ML2Health/ML2ClinicalTrials) | 临床试验方案设计与结果预测 | `Paper/Benchmark` | 前沿追踪 | ⭐ 53<br><sub>2025-08-06</sub> | 面向临床试验方案设计与运营预测的 AI-Ready 多任务基准套件，涵盖试验持续时长、受试者脱落率（Dropout）、严重不良事件（SAE）、死亡率、试验失败归因等 20 余项预测挑战。<br><sub>💡 配套开源 Hugging Face 数据集 ML2Healthcare/ClinicalTrialDataset，将分散在注册报告中的非结构化运营指标清洗为标准化多模态特征，直接赋能 CR…</sub> | `git clone https://github.com/ML2Health/ML2ClinicalTrials.git` |
| 16 | [**OHDSI DataQualityDashboard (DQD)**](https://github.com/OHDSI/DataQualityDashboard) | OMOP CDM 与 OHDSI 真实世界数据生态 | `GitHub Repo` | 进阶扩展 | ⭐ 202<br><sub>2026-12-23</sub> | OMOP CDM 标准化数据质量核查引擎，针对转换后的临床真实世界数据库自动执行超 3,300 项完整性、格式一致性与医学逻辑合理性检查，并生成交互式质控仪表盘。<br><sub>💡 配合源库脱敏扫描工具 OHDSI/WhiteRabbit 组成完整的医疗 ETL 质控闭环，确保医院原始电子病历在用于临床试验筛查或监管级 RWE 申报前达到可审计的数据质量基线。</sub> | `remotes::install_github("OHDSI/DataQualityDashboard")` |
| 17 | [**mCODE Clinical Trial Matching Engine**](https://github.com/mcode/clinical-trial-matching-engine) | 受试者招募与入排标准匹配 | `GitHub Repo` | 进阶扩展 | ⭐ 9<br><sub>2022-12-14</sub> | 由 HL7 CodeX FHIR 加速器社区开源的肿瘤临床试验匹配微服务引擎，基于 mCODE（核心肿瘤数据标准）与 SMART on FHIR 接口直接提取医院 EHR 结构化病历匹配在研试验。<br><sub>💡 与前端应用 mcode/clinical-trial-matching-app 配套，提供可插拔的试验匹配服务封装层，是医疗信息化（HIT）厂商实现诊间实时受试者招募提醒的标准互操作参考实…</sub> | `git clone https://github.com/mcode/clinical-trial-matching-engine.git…` |
| 18 | [**AACT Docker DB**](https://github.com/ctti-clinicaltrials/aact-docker-db) | 全球临床试验数据库与检索接口 | `GitHub Repo` | 进阶扩展 | ⭐ 4<br><sub>2020-03-13</sub> | CTTI 官方维护的 AACT 本地容器化部署仓库，支持在企业私有云或离线合规环境中一键拉起完整的 ClinicalTrials.gov PostgreSQL 镜像数仓。<br><sub>💡 突破公共数据库并发连接与网络延迟限制，适合药企商业情报团队与医疗 NLP 实验室在内网高频执行全量入排文本批处理、知识图谱构建与管线全景扫描。</sub> | `git clone https://github.com/ctti-clinicaltrials/aact-docker-db.git &…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] CDISC USDM (Unified Study Definitions Model) 与 TransCelerate 数字化临床试验方案（DDF）机器可读标准普及，从源头消除自由文本入排标准解析误差
- [ ] 院内私有化多模态医疗大模型与 HL7 FHIR ResearchStudy / Vulcan 加速器深度耦合，实现门诊电子病历书写时毫秒级触发诊间临床试验招募提醒（Point-of-Care Trial Matching）
- [ ] 基于 OMOP CDM 跨国联邦网络与因果推断（OHDSI HADES）构建监管级外部对照臂（ECA）及数字孪生合成对照组，加速罕见病与晚期肿瘤单臂临床试验获批
- [ ] 去中心化临床试验（DCT）开源栈演进：可穿戴设备数字生物标志物（Digital Biomarkers）与电子患者报告结局（ePRO / eConsent）向 EDC 与 OMOP 模型的实时流式汇聚
- [ ] 面向临床试验全周期的多智能体协同（Clinical Trial Agents）：从竞争管线挖掘、研究中心（Site）选址评分、受试者预筛随访到基于风险的中心化监查（RBQM）自动化闭环
- [ ] 欧盟 CTIS（临床试验信息系统）、WHO ICTRP 与各国药监注册库同 ClinicalTrials.gov 的跨语种统一知识图谱对齐及全球多中心招募均衡性优化

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
