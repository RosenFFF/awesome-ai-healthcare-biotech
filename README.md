# Awesome AI Healthcare, Clinical Research & Biotech Skills

> 医疗临床科研、生物医药与数字健康 AI 全景库：循证医学综述、临床试验匹配、SCI 生物统计、医学影像病理、生信单细胞、AI 制药、FHIR 电子病历与专科诊所随访

[![Interactive Portal](https://img.shields.io/badge/🌐_在线交互式可视化门户-GitHub_Pages-1B4DFF?style=for-the-badge)](https://rosenfff.github.io/awesome-ai-healthcare-biotech/) [![Items](https://img.shields.io/badge/精选收录-232_条-0D9488?style=for-the-badge)](#完整分类索引表) [![Stars](https://img.shields.io/badge/覆盖_GitHub_Stars-916,813-D97706?style=for-the-badge)](INDEX.md) [![Auto Update](https://img.shields.io/github/actions/workflow/status/RosenFFF/awesome-ai-healthcare-biotech/scheduled-update.yml?style=for-the-badge&label=定时自动更新)](https://github.com/RosenFFF/awesome-ai-healthcare-biotech/actions/workflows/scheduled-update.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](LICENSE)

**最后同步日期**：`2026-12-29` ｜ **GitHub 已核验开源项目**：`200` 个 ｜ **未来追踪留空槽位**：`73` 个 ｜ **自动更新频率**：每周一 10:00 (UTC+8) 自动同步

## 🌐 快速入口

- **交互式可视化门户**：👉 [https://rosenfff.github.io/awesome-ai-healthcare-biotech/](https://rosenfff.github.io/awesome-ai-healthcare-biotech/)（支持全文搜索、多维筛选、统计图表、索引表/卡片/架构视图切换与一键复制；本地 clone 后直接双击 `docs/index.html` 同样可用）
- **一页全量索引大表**：👉 [INDEX.md](INDEX.md)（全部条目扁平汇总，方便 `Ctrl+F` 极速检索）
- **未来留空扩展与定时发现池**：👉 [BACKLOG.md](BACKLOG.md)（预留更新槽位 + 定时巡检候选队列）
- **更新日志与贡献指南**：👉 [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

## 🗺️ 知识体系全景架构

```mermaid
flowchart LR
    C["01 临床科研与统计<br>PubMed 综述 / 临床试验 / SCI统计"] --> B["02 影像、生信与制药<br>MONAI 影像 / 单细胞 / AI制药"] --> H["03 医院系统与药械注册<br>FHIR EMR / AI写病历 / FDA申报"] --> P["04 专科随访与隐私变现<br>口腔医美随访 / HIPAA脱敏"]
```

## 🗂️ 12 大核心方向分类总览

| 编号 | 分类方向 | 精选数 | 累计 Stars | 核心定位 | 深度专题文档 | 留空槽位 |
| :-: | :--- | :-: | :-: | :--- | :-: | :-: |
| 01 | [**医学文献检索 (PubMed/Cochrane)、循证医学与系统综述 AI**](#cat-01-medical-literature-evidence) | **22** | ⭐ 65.6k | 聚焦临床医生与循证医学团队开展系统综述（Systematic Review）及 Meta 分析的全链路开源基础设施、官方文献检索 API/MCP、主动学习筛选平台与 PRIS… | [专题指南 →](categories/01-medical-literature-evidence.md) | 6 项 |
| 02 | [**全球临床试验数据库、受试者招募匹配与方案设计**](#cat-02-clinical-trials-matching) | **18** | ⭐ 2.86k | 覆盖全球临床试验注册库（ClinicalTrials.gov API v2 / AACT）、AI 受试者入排标准匹配（TrialGPT / MatchMiner / Crit… | [专题指南 →](categories/02-clinical-trials-matching.md) | 6 项 |
| 03 | [**医学 SCI 生物统计、生存分析、孟德尔随机化与临床预测模型**](#cat-03-biostatistics-survival-sci) | **21** | ⭐ 38.5k | 面向临床医生 SCI 论文发表、流行病学公共数据库挖掘与转化医学研究的开源工具链全景库，覆盖 Python/R 双栈生存分析（lifelines、scikit-surviva… | [专题指南 →](categories/03-biostatistics-survival-sci.md) | 7 项 |
| 04 | [**医学影像分割、数字病理与放射科开源 AI 框架**](#cat-04-medical-imaging-pathology) | **22** | ⭐ 48.5k | 系统梳理医学影像三维分割（MONAI、nnU-Net、MedSAM、TotalSegmentator）、计算病理全切片分析（QuPath、OpenSlide、UNI、Prov… | [专题指南 →](categories/04-medical-imaging-pathology.md) | 6 项 |
| 05 | [**生物信息学、单细胞测序与多组学分析工作流**](#cat-05-bioinformatics-singlecell) | **20** | ⭐ 29.7k | 覆盖现代生物信息学自动化工作流（Nextflow/nf-core、Snakemake）、单细胞与空间多组学双核心技术栈（Python scverse 生态与 R Seurat… | [专题指南 →](categories/05-bioinformatics-singlecell.md) | 6 项 |
| 06 | [**AI 药物发现、蛋白质结构预测与分子生成开源生态**](#cat-06-ai-drug-discovery-proteins) | **21** | ⭐ 57.7k | 聚焦诺奖级蛋白质三维结构预测、全原子生物分子复合物建模、蛋白质从头设计、化学信息学与小分子生成优化，以及 ChEMBL/PubChem 权威活性数据 API 与 MCP 科研… | [专题指南 →](categories/06-ai-drug-discovery-proteins.md) | 6 项 |
| 07 | [**开源电子病历 (EMR/HIS)、HL7 FHIR 标准与医疗互操作**](#cat-07-fhir-ehr-opensource) | **19** | ⭐ 22.6k | 全面覆盖现代开源无头医疗开发平台（Medplum）、企业级 HL7 FHIR 服务器（HAPI FHIR、Microsoft FHIR、LinuxForHealth）、主流开… | [专题指南 →](categories/07-fhir-ehr-opensource.md) | 6 项 |
| 08 | [**医疗垂直大模型、门诊语音自动写病历 (AI Scribe) 与评测**](#cat-08-medical-llms-ai-scribe) | **20** | ⭐ 76.8k | 聚焦开源医疗垂直大模型（MedGemma、OpenBioLLM、BioMistral、HuatuoGPT）、真实临床多轮评测基准（HealthBench、ACI-Bench、… | [专题指南 →](categories/08-medical-llms-ai-scribe.md) | 6 项 |
| 09 | [**药械注册申报 (FDA/NMPA)、openFDA 与药物警戒监控**](#cat-09-fda-nmpa-pharmacovigilance) | **19** | ⭐ 1.11k | 全面覆盖中美药械注册申报（FDA 510(k)/NDA/BLA 与中国 NMPA/CDE/CMDE/UDI）、openFDA/DailyMed/AccessGUDID 核心监… | [专题指南 →](categories/09-fda-nmpa-pharmacovigilance.md) | 6 项 |
| 10 | [**专科诊所（口腔/医美/康养）预约、术后随访与私域增长**](#cat-10-clinic-followup-digital-health) | **20** | ⭐ 473.3k | 面向民营口腔、眼科、医美及慢病康养机构的全栈数字化提效指南：深度整合开源分时预约与专科门诊系统（PMS）、FHIR 术后临床路径自动化随访、企业微信/WhatsApp 私域… | [专题指南 →](categories/10-clinic-followup-digital-health.md) | 6 项 |
| 11 | [**医疗隐私脱敏 (HIPAA/伦理合规)、DICOM 匿名化与安全部署**](#cat-11-hipaa-medical-privacy) | **20** | ⭐ 91.8k | 全面覆盖医疗数据进入 AI 训练与推理前强制要求的隐私脱敏与安全合规技术栈：涵盖临床自由文本与 HL7 FHIR 结构化病历去隐私（Presidio、Philter、Stan… | [专题指南 →](categories/11-hipaa-medical-privacy.md) | 6 项 |
| 12 | [**医疗大健康 AI 商业变现路径与开源医疗科技合集**](#cat-12-healthtech-monetization-awesome) | **10** | ⭐ 8.31k | 系统梳理 GitHub 高星医疗健康、生物信息学、AI 药物研发开源合集及 PhysioNet MIMIC 公共重症数据库生态，深度拆解临床科研实训工具、专科诊所 FHIR… | [专题指南 →](categories/12-healthtech-monetization-awesome.md) | 6 项 |

## 📑 完整分类索引表

> 💡 提示：点击每个分类标题后的 **「深度综述与图谱」** 可阅读该方向的系统方法论、选型对比、实操路线与专属 Mermaid 图。

<a id="cat-01-medical-literature-evidence"></a>

### 01. 医学文献检索 (PubMed/Cochrane)、循证医学与系统综述 AI（22 条）

> 聚焦临床医生与循证医学团队开展系统综述（Systematic Review）及 Meta 分析的全链路开源基础设施、官方文献检索 API/MCP、主动学习筛选平台与 PRISMA/Cochrane 合规统计工具链。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/01-medical-literature-evidence.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**ASReview LAB**](https://github.com/asreview/asreview) | AI 文献筛选与协同综述平台 | `GitHub Repo` | 必看核心 | ⭐ 1.11k | 荷兰乌得勒支大学研发的开源机器学习文献筛选神器，根据审稿人的实时纳排标注动态重排剩余数万篇文献优先级，在确保 95% 以上高召回率的同时节省高达 80%~95% 的标题摘要盲筛时间。 |
| [**BioMCP**](https://github.com/genomoncology/biomcp) | 生物医学 MCP Server 与 Agent Skills | `MCP Server` | 必看核心 | ⭐ 712 | 开源生物医学领域标杆级 Model Context Protocol（MCP）服务器，使 AI 智能体无需编写胶水代码即可跨库执行精准的循证医学文献检索、临床试验筛选与生物医学实体核验。 |
| [**metafor**](https://github.com/wviechtb/metafor) | PRISMA 流程图、偏倚评估与 Meta 统计 | `Framework` | 必看核心 | ⭐ 329 | 全球医学统计学与循证医学界公认最权威、算法验证最严密的开源 R 语言 Meta 分析核心引擎，也是现代 AI 循证系统替代大模型算术幻觉、执行精确统计合成的标准计算底座。 |
| [**PRISMA2020 Flow Diagram Generator**](https://github.com/prisma-flowdiagram/PRISMA2020) | PRISMA 流程图、偏倚评估与 Meta 统计 | `GitHub Repo` | 必看核心 | ⭐ 316 | 循证医学界生成 PRISMA 2020 标准文献筛选流程图的官方级开源 R 包与在线 Shiny 应用，彻底告别手工使用 Word/Visio 排版错位与格式不符顶刊规范的难题。 |
| [**Cochrane Handbook for Systematic Reviews of Interventions**](https://www.cochrane.org/handbook) | 循证方法学规范、注册库与前沿基准 | `Guide` | 必看核心 | — | 国际 Cochrane 协作网编撰的循证医学系统综述最高方法学宪章，定义了全球临床实践指南与高质量 Meta 分析在证据检索、质量评价与定量合成上的底层行业标准。 |
| [**Europe PMC RESTful Web Service**](https://europepmc.org/RestfulWebService) | 医学文献数据源与官方检索 API | `Data/API` | 必看核心 | — | 欧洲生物信息学研究所（EMBL-EBI）运营的生命科学文献与全文检索 API，突破了 PubMed 仅返回摘要的限制，是临床系统综述进行全文数据挖掘与预印本追踪的高性价比核心接口。 |
| [**NCBI Entrez E-utilities (PubMed Official API)**](https://www.ncbi.nlm.nih.gov/books/NBK25499/) | 医学文献数据源与官方检索 API | `Data/API` | 必看核心 | — | 美国国家生物技术信息中心（NCBI）官方提供的底层编程接口体系，是构建所有 PubMed/MEDLINE 自动化文献检索、MeSH 主题词解析与引文追踪管线的权威数据源基座。 |
| [**PROSPERO**](https://www.crd.york.ac.uk/prospero/) | 循证方法学规范、注册库与前沿基准 | `Platform` | 必看核心 | — | 英国约克大学维护的国际系统综述前瞻性注册平台，是临床医生发表高质量系统综述与 Meta 分析不可跳过的合规预注册基础设施。 |
| [**Rayyan**](https://rayyan.ai) | AI 文献筛选与协同综述平台 | `Platform` | 必看核心 | — | 全球超百万临床医生与医学研究生使用的在线系统综述协同筛选平台，凭借极致的键盘快捷键交互、严谨的双盲冲突解决留痕与 AI 辅助排序成为临床初筛阶段的事实通用工具。 |
| [**pubmed-mcp-server**](https://github.com/cyanheads/pubmed-mcp-server) | 生物医学 MCP Server 与 Agent Skills | `MCP Server` | 强烈推荐 | ⭐ 180 | 专注于医学文献深潜与系统检索的 TypeScript MCP 服务端，帮助科研智能体规范化生成 PubMed 布尔检索式、批量获取文献摘要与 PMC 开放获取全文并验证 PMID 引文真实性。 |
| [**metapub**](https://github.com/metapub/metapub) | 医学文献数据源与官方检索 API | `GitHub Repo` | 强烈推荐 | ⭐ 161 | Python 生态深受欢迎的医学文献元数据拉取与全文寻址工具库，大幅简化了从 PubMed 批量抓取题录、清洗期刊信息与构建本地医学文献知识库的工程复杂度。 |
| [**robvis (Risk-Of-Bias VISualization)**](https://github.com/mcguinlu/robvis) | PRISMA 流程图、偏倚评估与 Meta 统计 | `GitHub Repo` | 强烈推荐 | ⭐ 83 | 临床系统综述与 Meta 分析绘制文献偏倚风险评估图的事实标准开源工具，能够将枯燥的质量评价表格快速转化为符合 BMJ、Lancet 等期刊出版规范的矢量可视化图表。 |
| [**ClinicalTrials.gov REST API v2**](https://clinicaltrials.gov/data-api/api) | 医学文献数据源与官方检索 API | `Data/API` | 强烈推荐 | — | 全球最大临床试验注册库官方 v2 数据接口，临床医生撰写高分 Meta 分析时核查在研试验、挖掘灰色文献以及规避发表偏倚（Publication Bias）的必备官方数据通道。 |
| [**Covidence**](https://www.covidence.org) | AI 文献筛选与协同综述平台 | `Platform` | 强烈推荐 | — | 循证医学界标准化的全流程系统综述管理 SaaS 工作台，专为大规模跨机构临床指南制定、药企证据合成及高影响因子期刊投稿的全周期审计留痕而设计。 |
| [**Systematic Review Accelerator (SR-Accelerator / Polyglot)**](https://sr-accelerator.com/#/polyglot) | AI 文献筛选与协同综述平台 | `Workflow` | 强烈推荐 | — | 澳大利亚邦德大学循证医学研究所研发的免费系统综述加速工作流套件，彻底解决了临床医生跨多个医学数据库手工改写 MeSH/Emtree 字段标签与多源题录去重易误删的高频痛点。 |
| [**Scientific Agent Skills (Literature & PubMed)**](https://github.com/K-Dense-AI/scientific-agent-skills) | 生物医学 MCP Server 与 Agent Skills | `Agent Skill` | 前沿追踪 | ⭐ 62.1k | 面向生命科学与临床医学研究的开源智能体技能集合，将可复现的系统性文献检索策略、多源数据库 API 调用及学术证据综述规范编码为标准化 Agent Skills。 |
| [**TrialGPT**](https://github.com/ncbi-nlp/TrialGPT) | 循证方法学规范、注册库与前沿基准 | `Paper/Benchmark` | 前沿追踪 | ⭐ 190 | 美国 NIH/NCBI 自然语言处理团队开源并发表于 Nature Communications 的临床试验纳排匹配框架，其逐条标准可解释证据核验范式已成为开发 LLM 自动化系统综述全文复筛 Agent 的核心架构参考。 |
| [**RobotReviewer**](https://github.com/ijmarshall/robotreviewer) | PRISMA 流程图、偏倚评估与 Meta 统计 | `Framework` | 前沿追踪 | ⭐ 181 | 循证医学自动化领域的奠基性开源机器学习系统，开创了从临床试验 PDF 中自动定位方法学描述句并辅助完成 Cochrane 偏倚风险半自动化评估的工程范式。 |
| [**litsearchr**](https://github.com/elizagrames/litsearchr) | AI 文献筛选与协同综述平台 | `GitHub Repo` | 进阶扩展 | ⭐ 129 | 基于文本挖掘与网络图论的开源 R 语言检索策略优化包，帮助系统综述团队以可量化、可复现的客观算法替代纯主观拍脑袋凑检索词，有效降低早期检索漏检偏倚。 |
| [**revtools**](https://github.com/mjwestgate/revtools) | AI 文献筛选与协同综述平台 | `GitHub Repo` | 进阶扩展 | ⭐ 60 | 面向证据合成早期数据清洗与探索性分析的开源 R 工具箱，适合偏好全代码可复现管线的统计学者在本地完成多源题录合并去重与主题聚类鸟瞰。 |
| [**Awesome Evidence Synthesis**](https://github.com/evidencesynthesis-tools/awesome-evidence-synthesis) | 循证方法学规范、注册库与前沿基准 | `Awesome List` | 进阶扩展 | ⭐ 39 | 由国际证据合成黑客松（ESHackathon）社区维护的开源系统综述与 Meta 分析工具全景导航清单，是技术团队盘点细分环节开源替代方案的高价值索引库。 |
| [**europepmc (rOpenSci R Client)**](https://github.com/ropensci/europepmc) | 医学文献数据源与官方检索 API | `GitHub Repo` | 进阶扩展 | ⭐ 33 | Europe PMC 官方 REST API 的权威 R 语言封装包，使临床流行病学与生物统计团队能够在 RStudio 内完成从多源文献采集、引文滚雪球追踪到统计建模的一体化闭环。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] PRISMA-AI 与 Cochrane 官方人工智能辅助证据合成报告规范（AI 介入透明度、提示词留痕与停止准则行业标准）
- [ ] 面向药企医学事务与指南制定机构的活体系统综述（Living Systematic Reviews, LSR）全天候 Agent 自动监测与增量 Meta 更新管线
- [ ] 多模态视觉大模型（VLM）对临床 RCT 论文复杂三线基线表、森林图及 Kaplan-Meier 生存曲线的高精度数字化重构与溯源校验
- [ ] 基于 MCP 协议打通医院真实世界电子病历（EHR/RWD）与 PubMed/ClinicalTrials 外部循证证据的临床决策闭环系统
- [ ] 欧盟 MDR/IVDR 医疗器械临床评价报告（CER）与医保准入卫生技术评估（HTA）领域的垂直合规 AI 工作台商业化落地
- [ ] 个体患者数据荟萃分析（IPD Meta-Analysis）与多中心隐私计算、联邦学习统计引擎的深度融合

</details>

<a id="cat-02-clinical-trials-matching"></a>

### 02. 全球临床试验数据库、受试者招募匹配与方案设计（18 条）

> 覆盖全球临床试验注册库（ClinicalTrials.gov API v2 / AACT）、AI 受试者入排标准匹配（TrialGPT / MatchMiner / Criteria2Query）、数据驱动方案优化（TrialPathfinder / PyTrial）、OMOP CDM / OHDSI 真实世界证据生态以及 REDCap / LibreClinica / CDISC 临床电子数据采集与监管核查的完整开源技术栈。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/02-clinical-trials-matching.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**OMOP Common Data Model (CDM)**](https://github.com/OHDSI/CommonDataModel) | OMOP CDM 与 OHDSI 真实世界数据生态 | `GitHub Repo` | 必看核心 | ⭐ 1.11k | 全球开源医疗真实世界数据研究联盟 OHDSI 的核心通用数据模型规范与建表 DDL 仓库，将跨国异构医院 EMR、医保理赔及专病库统一映射为标准化表结构与标准医学词表（SNOMED/RxNorm/LOINC）。 |
| [**OHDSI ATLAS**](https://github.com/OHDSI/Atlas) | OMOP CDM 与 OHDSI 真实世界数据生态 | `Platform` | 必看核心 | ⭐ 341 | 基于 OMOP CDM 的旗舰级开源临床科研与队列发现 Web 交互平台，支持医学研究人员零代码配置复杂临床表型（Phenotype）、标准概念集与时间窗约束，秒级测算合格受试者规模。 |
| [**PyCap (REDCap Python SDK)**](https://github.com/redcap-tools/PyCap) | REDCap 与开源临床电子数据采集 (EDC) | `GitHub Repo` | 必看核心 | ⭐ 220 | 连接全球超 7,000 家学术医疗中心标配临床电子数据采集平台 REDCap（projectredcap.org）的核心开源 Python 客户端，实现 REDCap 临床试验数据库的自动化脚本交互。 |
| [**The Book of OHDSI**](https://ohdsi.github.io/TheBookOfOhdsi/) | OMOP CDM 与 OHDSI 真实世界数据生态 | `Guide` | 必看核心 | ⭐ 135 | OHDSI 社区官方编写的体系化开源权威指南，完整讲解 OMOP 通用数据模型设计哲学、标准医学词表体系、医院数据 ETL 治理、队列入排定义与临床研究质量控制规范。 |
| [**TrialPathfinder**](https://github.com/RuishanLiu/TrialPathfinder) | 临床试验方案设计与结果预测 | `Framework` | 必看核心 | ⭐ 70 | 斯坦福大学发表于《Nature》的临床试验方案入排标准数据驱动优化框架，利用真实世界电子病历数据（RWD）做临床试验仿真（Trial Emulation），系统评估并优化入排标准设计。 |
| [**AACT (Aggregate Analysis of ClinicalTrials.gov)**](https://aact.ctti-clinicaltrials.org/) | 全球临床试验数据库与检索接口 | `Data/API` | 必看核心 | — | 由杜克大学与美国 FDA 联合发起的 CTTI 组织维护的结构化临床试验数仓，每日自动同步全量 ClinicalTrials.gov 数据并清洗拆分为 40 余张规范化 PostgreSQL 关系表。 |
| [**REDCapR**](https://github.com/OuhscBbmc/REDCapR) | REDCap 与开源临床电子数据采集 (EDC) | `GitHub Repo` | 强烈推荐 | ⭐ 139 | 专为生物统计学家与临床数据管理员（DM）打造的 CRAN 官方收录 R 语言 REDCap API 接口包，实现从 REDCap 采集端到 R 统计建模环境的高容错、可复现数据管道。 |
| [**Criteria2Query**](https://github.com/OHDSI/Criteria2Query) | 受试者招募与入排标准匹配 | `GitHub Repo` | 强烈推荐 | ⭐ 81 | 哥伦比亚大学 Weng Lab 联合 OHDSI 开源的临床入排标准自然语言转查询引擎，自动将自由文本入排条件编译为可在 OMOP CDM 数据库上直接运行的标准化队列查询（JSON/SQL）。 |
| [**MatchMiner**](https://github.com/dfci/matchminer) | 受试者招募与入排标准匹配 | `Platform` | 强烈推荐 | ⭐ 55 | 哈佛医学院附属丹娜法伯癌症研究院（DFCI）研发并投入临床生产运营的开源精准肿瘤临床试验匹配平台，支持患者二代测序（NGS）基因组变异图谱与临床特征的自动化匹配。 |
| [**OHDSI HADES**](https://github.com/OHDSI/Hades) | OMOP CDM 与 OHDSI 真实世界数据生态 | `Framework` | 强烈推荐 | ⭐ 33 | 构建在 OMOP CDM 之上的大规模真实世界证据（RWE）开源 R 语言分析包集群，广泛用于单臂临床试验外部对照臂（ECA）构建、比较效果研究及上市后 IV 期药物警戒分析。 |
| [**PyTrial**](https://github.com/RyanWangZf/PyTrial) | 临床试验方案设计与结果预测 | `Framework` | 强烈推荐 | ⭐ 5 | 面向临床试验全生命周期的模块化 PyTorch 机器学习开源框架，覆盖患者-试验匹配、分期试验结果预测、相似试验检索、研究中心（Site）选址推荐及隐私保护合成患者数据生成。 |
| [**HINT (Clinical Trial Outcome Prediction)**](https://github.com/futianfan/clinical-trial-outcome-prediction) | 临床试验方案设计与结果预测 | `Paper/Benchmark` | 前沿追踪 | ⭐ 174 | 发表于《Cell Patterns》的临床试验各分期（Phase I/II/III）成败预测基准与层次交互网络（HINT），联合建模药物分子图谱、疾病靶点网络与临床试验入排方案文本多模态信息。 |
| [**CDISC Rules Engine (CORE)**](https://github.com/cdisc-org/cdisc-rules-engine) | REDCap 与开源临床电子数据采集 (EDC) | `GitHub Repo` | 前沿追踪 | ⭐ 129 | 国际临床数据交换标准协会（CDISC）官方开源的核心规则校验引擎（CDISC CORE），用于对临床试验递交数据集（SDTM、ADaM、SEND）及统一研究定义模型（USDM）执行监管级自动化一致性核查。 |
| [**ClinicalTrials.gov MCP Server**](https://github.com/cyanheads/clinicaltrialsgov-mcp-server) | 全球临床试验数据库与检索接口 | `MCP Server` | 前沿追踪 | ⭐ 105 | 基于 Model Context Protocol (MCP) 封装 ClinicalTrials.gov API v2 的高质量服务端，赋能 Claude、Cursor 及各类医疗大模型 Agent 实时查询全球在研试验并执行患者初筛。 |
| [**TrialBench (ML2ClinicalTrials)**](https://github.com/ML2Health/ML2ClinicalTrials) | 临床试验方案设计与结果预测 | `Paper/Benchmark` | 前沿追踪 | ⭐ 53 | 面向临床试验方案设计与运营预测的 AI-Ready 多任务基准套件，涵盖试验持续时长、受试者脱落率（Dropout）、严重不良事件（SAE）、死亡率、试验失败归因等 20 余项预测挑战。 |
| [**OHDSI DataQualityDashboard (DQD)**](https://github.com/OHDSI/DataQualityDashboard) | OMOP CDM 与 OHDSI 真实世界数据生态 | `GitHub Repo` | 进阶扩展 | ⭐ 202 | OMOP CDM 标准化数据质量核查引擎，针对转换后的临床真实世界数据库自动执行超 3,300 项完整性、格式一致性与医学逻辑合理性检查，并生成交互式质控仪表盘。 |
| [**mCODE Clinical Trial Matching Engine**](https://github.com/mcode/clinical-trial-matching-engine) | 受试者招募与入排标准匹配 | `GitHub Repo` | 进阶扩展 | ⭐ 9 | 由 HL7 CodeX FHIR 加速器社区开源的肿瘤临床试验匹配微服务引擎，基于 mCODE（核心肿瘤数据标准）与 SMART on FHIR 接口直接提取医院 EHR 结构化病历匹配在研试验。 |
| [**AACT Docker DB**](https://github.com/ctti-clinicaltrials/aact-docker-db) | 全球临床试验数据库与检索接口 | `GitHub Repo` | 进阶扩展 | ⭐ 4 | CTTI 官方维护的 AACT 本地容器化部署仓库，支持在企业私有云或离线合规环境中一键拉起完整的 ClinicalTrials.gov PostgreSQL 镜像数仓。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] CDISC USDM (Unified Study Definitions Model) 与 TransCelerate 数字化临床试验方案（DDF）机器可读标准普及，从源头消除自由文本入排标准解析误差
- [ ] 院内私有化多模态医疗大模型与 HL7 FHIR ResearchStudy / Vulcan 加速器深度耦合，实现门诊电子病历书写时毫秒级触发诊间临床试验招募提醒（Point-of-Care Trial Matching）
- [ ] 基于 OMOP CDM 跨国联邦网络与因果推断（OHDSI HADES）构建监管级外部对照臂（ECA）及数字孪生合成对照组，加速罕见病与晚期肿瘤单臂临床试验获批
- [ ] 去中心化临床试验（DCT）开源栈演进：可穿戴设备数字生物标志物（Digital Biomarkers）与电子患者报告结局（ePRO / eConsent）向 EDC 与 OMOP 模型的实时流式汇聚
- [ ] 面向临床试验全周期的多智能体协同（Clinical Trial Agents）：从竞争管线挖掘、研究中心（Site）选址评分、受试者预筛随访到基于风险的中心化监查（RBQM）自动化闭环
- [ ] 欧盟 CTIS（临床试验信息系统）、WHO ICTRP 与各国药监注册库同 ClinicalTrials.gov 的跨语种统一知识图谱对齐及全球多中心招募均衡性优化

</details>

<a id="cat-03-biostatistics-survival-sci"></a>

### 03. 医学 SCI 生物统计、生存分析、孟德尔随机化与临床预测模型（21 条）

> 面向临床医生 SCI 论文发表、流行病学公共数据库挖掘与转化医学研究的开源工具链全景库，覆盖 Python/R 双栈生存分析（lifelines、scikit-survival、R survival/rms）、一键基线特征表 Table 1（tableone、gtsummary）、NHANES/MIMIC 队列提取、双样本孟德尔随机化（TwoSampleMR、MR-PRESSO、OpenGWAS）、SHAP 可解释临床预测模型与 DCA 决策曲线，以及 TRIPOD+AI 和 STROBE-MR 国际报告规范。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/03-biostatistics-survival-sci.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**SHAP (SHapley Additive exPlanations)**](https://github.com/shap/shap) | 可解释临床机器学习与自动建模 | `GitHub Repo` | 必看核心 | ⭐ 26.0k | 基于合作博弈论 Shapley 值的模型可解释性事实标准库，是当前临床机器学习预测模型发高分 SCI 破解“AI 黑盒不可信”审稿质疑的必备核心组件。 |
| [**lifelines**](https://github.com/CamDavidsonPilon/lifelines) | 生存分析与时间-事件建模 | `GitHub Repo` | 必看核心 | ⭐ 2.64k | Python 生态最主流的纯原生生存分析核心库，专为存在右删失/左删失的临床随访数据设计，支持一行代码拟合 Kaplan-Meier 生存曲线、Log-Rank 组间比较与多因素 Cox 回归。 |
| [**scikit-survival**](https://github.com/sebp/scikit-survival) | 生存分析与时间-事件建模 | `GitHub Repo` | 必看核心 | ⭐ 1.34k | 构建于 scikit-learn 之上的机器学习生存分析标杆库，让临床研究者能够在删失随访数据上直接训练高维非线性树模型与正则化预后模型。 |
| [**gtsummary**](https://github.com/ddsjoberg/gtsummary) | 医学论文基线特征表 (Table 1) | `GitHub Repo` | 必看核心 | ⭐ 1.22k | 新一代 R 语言发表级医学统计制表天花板，打通了从患者基线描述表到单/多因素回归模型结果汇总表并直接导出 Word 三线表的全自动化排版流。 |
| [**TwoSampleMR**](https://github.com/MRCIEU/TwoSampleMR) | 孟德尔随机化与遗传因果推断 | `GitHub Repo` | 必看核心 | ⭐ 568 | 英国布里斯托大学 MRC IEU 团队开发的双样本孟德尔随机化（MR）旗舰 R 包，定义了利用 GWAS 汇总数据推断暴露因素与疾病因果关系的全球标准分析流程。 |
| [**R survival**](https://github.com/therneau/survival) | 生存分析与时间-事件建模 | `GitHub Repo` | 必看核心 | ⭐ 460 | 由梅奥诊所（Mayo Clinic）生物统计学家 Terry Therneau 维护的 R 语言生存分析基石包，几乎所有医学 R 统计与可视化扩展包均构建于其底层对象之上。 |
| [**rms (Regression Modeling Strategies)**](https://github.com/harrelfe/rms) | 临床预测模型与决策评估 | `GitHub Repo` | 必看核心 | ⭐ 201 | 范德堡大学生物统计泰斗 Frank Harrell 开发的回归建模策略权威 R 包，涵盖线性、Logistic 及 Cox 回归的非线性样条变换、模型验证、校准评估与列线图生成。 |
| [**tableone (Python)**](https://github.com/tompollard/tableone) | 医学论文基线特征表 (Table 1) | `GitHub Repo` | 必看核心 | ⭐ 196 | 由 MIT 重症计算生理实验室团队专为医学与流行病学论文打造的 Python 基线特征汇总包，几行代码即可生成符合 BMJ/JAMA 排版规范的“Table 1”患者队列基线三线表。 |
| [**nhanesA**](https://github.com/cjendres1/nhanes) | 公共临床与流行病学数据库挖掘 | `GitHub Repo` | 必看核心 | ⭐ 82 | 临床医生挖掘美国国家健康与营养调查（NHANES）公共数据库最核心的 R 接口包，实现从数据表检索、XPT 下载到分类字典自动解码的一站式读取。 |
| [**CDC NHANES Official Data Portal**](https://www.cdc.gov/nchs/nhanes/) | 公共临床与流行病学数据库挖掘 | `Data/API` | 必看核心 | — | 美国疾控中心（CDC）国家卫生统计中心官方维护的 NHANES 数据库门户，是全球临床医生在无自有大样本队列条件下发表横断面与前瞻性死亡队列 SCI 论文的第一大公共数据源。 |
| [**TRIPOD+AI Reporting Guideline (BMJ 2024)**](https://doi.org/10.1136/bmj-2023-078378) | 顶刊报告规范与科研 Agent 技能 | `Guide` | 必看核心 | — | 发表于 BMJ (2024;385:e078378) 的临床诊断与预后预测模型（涵盖传统回归与机器学习/AI 算法）最新国际权威报告指南，已成为医学 SCI 期刊审稿的刚性准入标准。 |
| [**mimic-code**](https://github.com/MIT-LCP/mimic-code) | 公共临床与流行病学数据库挖掘 | `GitHub Repo` | 强烈推荐 | ⭐ 3.46k | MIT 官方维护的重症监护公共数据库（MIMIC-III、MIMIC-IV、eICU）代码与临床概念提取仓库，是急危重症、心血管与麻醉科医生挖掘重症 EHR 发表高分 SCI 的标准基础设施。 |
| [**survminer**](https://github.com/kassambara/survminer) | 生存分析与时间-事件建模 | `GitHub Repo` | 强烈推荐 | ⭐ 577 | 基于 ggplot2 的医学发表级生存分析可视化 R 包，彻底解决原生 R 绘图排版粗糙痛点，是临床 SCI 论文绘制 KM 生存曲线与风险表的标配工具。 |
| [**MatchIt**](https://github.com/kosukeimai/MatchIt) | 观察性队列混杂控制与因果推断 | `GitHub Repo` | 强烈推荐 | ⭐ 241 | 观察性临床研究与真实世界数据（RWD）中最权威的倾向性评分匹配（PSM）R 包，用于在非随机化队列中平衡治疗组与对照组的基线混杂因素以模拟随机对照试验。 |
| [**tableone (R)**](https://github.com/kaz-yos/tableone) | 医学论文基线特征表 (Table 1) | `GitHub Repo` | 强烈推荐 | ⭐ 237 | R 语言临床医学科研最经典的基线特征三线表生成包，原生兼容 survey 复杂抽样加权对象与 PSM 匹配后队列的 SMD 均衡性展示。 |
| [**MR-PRESSO**](https://github.com/rondolab/MR-PRESSO) | 孟德尔随机化与遗传因果推断 | `GitHub Repo` | 强烈推荐 | ⭐ 99 | 孟德尔随机化研究中检测与校正“水平多效性（Horizontal Pleiotropy）”的权威 R 包，是几乎所有高分 MR 论文审稿人要求必做的核心敏感性检验工具。 |
| [**dcurves (Decision Curve Analysis)**](https://github.com/ddsjoberg/dcurves) | 临床预测模型与决策评估 | `GitHub Repo` | 强烈推荐 | ⭐ 44 | 由纪念斯隆-凯特琳癌症中心（MSKCC）生物统计团队开发的临床决策曲线分析（DCA）现代 R 包，用于量化临床预测模型超越纯统计区分度（AUC）的实际临床净获益。 |
| [**IEU OpenGWAS Database & API**](https://gwas.mrcieu.ac.uk/) | 孟德尔随机化与遗传因果推断 | `Data/API` | 强烈推荐 | — | 全球规模最大、标准化程度最高的开放全基因组关联分析（GWAS）汇总数据基础设施，为双样本孟德尔随机化、药物靶点重定位与遗传共定位分析提供一站式 API 数据底座。 |
| [**STROBE-MR Reporting Guideline (JAMA 2021)**](https://doi.org/10.1001/jama.2021.18236) | 顶刊报告规范与科研 Agent 技能 | `Guide` | 强烈推荐 | — | 发表于 JAMA (2021;326(16):1614-1621) 的孟德尔随机化流行病学研究国际报告规范，是区分严谨遗传因果研究与低质套路论文的核心审稿标尺。 |
| [**AutoPrognosis 2.0**](https://github.com/vanderschaarlab/autoprognosis) | 可解释临床机器学习与自动建模 | `Framework` | 前沿追踪 | ⭐ 187 | 剑桥大学 Mihaela van der Schaar 实验室专为医疗诊断、预后与生存分析打造的临床级 AutoML 框架，相关成果多次发表于 Nature Medicine、Lancet Digital Health 等顶刊。 |
| [**pycox**](https://github.com/havakv/pycox) | 生存分析与时间-事件建模 | `Framework` | 进阶扩展 | ⭐ 1.00k | 面向高维多模态医疗数据（电子病历、组学、影像特征融合）的 PyTorch 深度学习时间-事件与生存预测框架。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 从单一两样本孟德尔随机化（MR）向“NHANES/院内真实队列 + 药物靶点 cis-pQTL/eQTL MR + 单细胞共定位（Colocalization）”三角证据链范式升级，应对 SCI 期刊对套路化 MR 论文的审稿收紧
- [ ] TRIPOD+AI 与 PROBAST+AI 指南全面强制执行后，临床机器学习预测模型对多中心外部验证、概率校准度（Calibration）及亚组公平性审计的标准化工具需求爆发
- [ ] 基于观察性电子病历（EHR）的目标试验模拟（Target Trial Emulation, TTE）逐步替代传统简单回顾性对比，成为顶刊观察性因果推断的新黄金准则
- [ ] 基于 MCP 协议与 Scientific Agent Skills 的可复现生物统计自治智能体，实现从临床纳排流程图、抽样加权到 R/Python 双栈统计代码的零幻觉闭环验证
- [ ] 面向时序多模态临床数据（纵向实验室指标 + 病理/影像 + 基因组）的深度学习生存分析与竞争风险基础模型（如动态时间-事件 Transformer）
- [ ] 医院院内专病库基于联邦学习（Federated Survival Analysis）与差分隐私的跨院区无数据出域联合预后建模商业化落地
- [ ] 临床预测模型从静态论文列线图（Nomogram）向交互式 Web 风险计算器（Shiny/Streamlit）及医疗器械级 CDSS 临床决策支持系统的合规转化

</details>

<a id="cat-04-medical-imaging-pathology"></a>

### 04. 医学影像分割、数字病理与放射科开源 AI 框架（22 条）

> 系统梳理医学影像三维分割（MONAI、nnU-Net、MedSAM、TotalSegmentator）、计算病理全切片分析（QuPath、OpenSlide、UNI、Prov-GigaPath）与放射科临床阅片部署（3D Slicer、OHIF Viewer、Orthanc、DICOM MCP）三大开源生态栈，打通从算法预训练、主动学习标注到院内 PACS 合规落地的工程闭环。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/04-medical-imaging-pathology.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**nnU-Net (v2)**](https://github.com/MIC-DKFZ/nnUNet) | 医学影像深度学习与三维分割基座 | `Framework` | 必看核心 | ⭐ 9.21k | 医学影像语义分割领域的“黄金基准”自配置框架，可根据输入数据集的指纹特征自动适配预处理、网络架构、训练超参数与后处理全链路。 |
| [**MONAI (Medical Open Network for AI)**](https://github.com/Project-MONAI/MONAI) | 医学影像深度学习与三维分割基座 | `Framework` | 必看核心 | ⭐ 8.94k | 基于 PyTorch 的医疗影像深度学习工业级开源标准框架，提供覆盖三维体数据加载、物理空间变换、预训练模型库（Model Zoo）与分布式训练的端到端基础设施。 |
| [**MedSAM (Medical Segment Anything)**](https://github.com/bowang-lab/MedSAM) | 医学影像深度学习与三维分割基座 | `GitHub Repo` | 必看核心 | ⭐ 4.47k | 发表于 Nature Communications 的通用可提示医学影像分割基础模型，支持通过边界框或交互点提示在 CT、MRI、内镜、超声等十余种模态上实现零样本高精度病灶与器官分割。 |
| [**OHIF Viewer**](https://github.com/OHIF/Viewers) | 放射科阅片终端、交互标注与临床部署架构 | `Platform` | 必看核心 | ⭐ 4.47k | 基于 React 与 Cornerstone3D 构建的企业级开源“零足迹（Zero-footprint）”Web 端 DICOM 放射科阅片平台，支持在现代浏览器中直接进行三维阅片、测量与 AI 标注交互。 |
| [**TotalSegmentator**](https://github.com/wasserth/TotalSegmentator) | 医学影像深度学习与三维分割基座 | `GitHub Repo` | 必看核心 | ⭐ 3.28k | 基于 nnU-Net 构建的全身解剖结构自动分割工具，支持在全身 CT 与 MRI 影像中稳健分割超过 100 种主要器官、骨骼、肌肉与大血管结构。 |
| [**3D Slicer**](https://github.com/Slicer/Slicer) | 放射科阅片终端、交互标注与临床部署架构 | `Platform` | 必看核心 | ⭐ 2.81k | 国际顶级的跨平台开源医学影像三维可视化、多模态配准、手术导航规划与放射组学研究桌面平台，拥有极其丰富的临床 AI 插件生态。 |
| [**QuPath**](https://github.com/qupath/qupath) | 数字病理分析与全切片基础模型 | `Platform` | 必看核心 | ⭐ 1.50k | 全球装机量最大的开源数字病理与全切片生物图像（WSI）定量分析桌面平台，集成了超大图像金字塔渲染、交互标注、细胞检测与机器学习工作流。 |
| [**OpenSlide**](https://github.com/openslide/openslide) | 数字病理分析与全切片基础模型 | `GitHub Repo` | 必看核心 | ⭐ 529 | 数字病理生态最底层的 C 语言标准读取库（含 Python/Java 绑定），为读取与切片访问各厂商私有格式的十亿像素级全切片病理图像（WSI）提供统一接口。 |
| [**NCI Imaging Data Commons (IDC) & TCIA**](https://learn.canceridc.dev/) | 权威医学影像开放数据云与基准清单 | `Data/API` | 必看核心 | — | 美国国家癌症研究所（NCI）建设的 PB 级云原生公开肿瘤放射与数字病理影像数据基础设施，整合 TCIA 海量多中心临床影像、DICOM-SEG 专家标注与基因组临床随访元数据。 |
| [**TorchIO**](https://github.com/TorchIO-project/torchio) | 医学影像深度学习与三维分割基座 | `Framework` | 强烈推荐 | ⭐ 2.46k | 专为三维医学影像深度学习设计的 PyTorch 数据加载、空间预处理、医学物理伪影仿真增强与基于滑窗补丁（Patch-based）采样的核心库。 |
| [**CLAM (Weakly-Supervised Computational Pathology)**](https://github.com/mahmoodlab/CLAM) | 数字病理分析与全切片基础模型 | `Workflow` | 强烈推荐 | ⭐ 1.78k | 发表于 Nature Biomedical Engineering 的高通量弱监督计算病理标准工作流，涵盖 WSI 前景组织自动分割、瓦片切分、预训练特征提取与注意力多实例学习（MIL）。 |
| [**Cornerstone3D**](https://github.com/cornerstonejs/cornerstone3D) | 放射科阅片终端、交互标注与临床部署架构 | `Framework` | 强烈推荐 | ⭐ 1.18k | 支撑 OHIF v3 等现代医疗影像 Web 应用的高性能 TypeScript/WebGL 渲染引擎库，提供浏览器端三维体渲染、多平面重建与像素级三维分割交互原语。 |
| [**SimpleITK**](https://github.com/SimpleITK/SimpleITK) | 医学影像深度学习与三维分割基座 | `Framework` | 强烈推荐 | ⭐ 1.11k | 构建于经典 C++ 医学图像工具包 ITK 之上的多语言简化编程接口，提供高性能多维医学图像 I/O、空间重采样、滤波与多模态图像配准能力。 |
| [**MONAI Label**](https://github.com/Project-MONAI/MONAILabel) | 放射科阅片终端、交互标注与临床部署架构 | `Workflow` | 强烈推荐 | ⭐ 929 | 开源智能医学影像交互标注与主动学习（Active Learning）服务端-客户端协同系统，将基础分割模型实时桥接至放射与病理医生的日常阅片软件中。 |
| [**UNI (Universal Pathology Foundation Model)**](https://github.com/mahmoodlab/UNI) | 数字病理分析与全切片基础模型 | `GitHub Repo` | 强烈推荐 | ⭐ 804 | 哈佛医学院 Mahmood 实验室发表于 Nature Medicine 的通用计算病理视觉基础模型，专为十亿像素组织病理切片特征提取与下游泛癌种任务迁移设计。 |
| [**Orthanc DICOM Server**](https://github.com/jodogne/OrthancMirror) | 放射科阅片终端、交互标注与临床部署架构 | `Platform` | 强烈推荐 | ⭐ 44 | 轻量级、自带完整 RESTful API 的开源独立 DICOM 服务器与迷你 PACS 系统（GitHub 官方镜像），支持 DICOMweb、全切片病理 WSI 插件与自动化 Python AI 路由脚本。 |
| [**BiomedParse**](https://github.com/microsoft/BiomedParse) | 医学影像深度学习与三维分割基座 | `GitHub Repo` | 前沿追踪 | ⭐ 722 | 微软研究院开源的生物医学图像解析联合基础模型，支持通过自然语言文本提示在放射、病理、显微镜等 9 大生物医学成像模态中联合完成目标分割、检测与识别。 |
| [**Prov-GigaPath**](https://github.com/prov-gigapath/prov-gigapath) | 数字病理分析与全切片基础模型 | `GitHub Repo` | 前沿追踪 | ⭐ 650 | 发表于 Nature 的开放权重全切片数字病理基础模型，结合 DINOv2 瓦片编码器与 LongNet 超长上下文切片编码器，原生建模全切片级空间全局依赖。 |
| [**MONAI VISTA (VISTA-3D & VISTA-2D)**](https://github.com/Project-MONAI/VISTA) | 医学影像深度学习与三维分割基座 | `GitHub Repo` | 前沿追踪 | ⭐ 306 | Project MONAI 官方推出的多用途医学影像分割基础模型套件，涵盖面向三维 CT/MRI 体积交互与自动分割的 VISTA-3D 以及面向细胞显微成像的 VISTA-2D。 |
| [**DICOM MCP Server (dicom-mcp)**](https://github.com/ChristianHinge/dicom-mcp) | 放射科阅片终端、交互标注与临床部署架构 | `MCP Server` | 前沿追踪 | ⭐ 110 | 面向医疗影像基础设施的开源 Model Context Protocol (MCP) 服务端，让大语言模型与临床 AI Agent 能够安全地查询 PACS 节点、解析 DICOM 元数据与提取结构化临床报告。 |
| [**Medical Imaging Datasets Awesome List**](https://github.com/sfikas/medical-imaging-datasets) | 权威医学影像开放数据云与基准清单 | `Awesome List` | 进阶扩展 | ⭐ 2.59k | GitHub 社区高星维护的公开医学影像数据集全景索引清单，系统汇总脑科学、胸腹部放射、眼科、超声与组织病理等数百个权威公开基准数据集与挑战赛入口。 |
| [**TIAToolbox**](https://github.com/TissueImageAnalytics/tiatoolbox) | 数字病理分析与全切片基础模型 | `Framework` | 进阶扩展 | ⭐ 577 | 英国华威大学开源的端到端 Python 计算病理学工具箱，提供染色标准化、瓦片流处理、细胞核分割分类（HoVer-Net）与全切片组织微环境量化分析模块。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 三维视觉-语言放射大模型（3D Radiology VLM，如 CT-CLIP、Merlin、MedGemma 多模态演进）实现从体数据分割向自动结构化征象报告生成跨越
- [ ] 十亿像素全切片数字病理基础模型（如 UNI v2、Prov-GigaPath、Virchow、CONCH）的开源商用权重松绑与伴随诊断（CDx）临床试验落地
- [ ] 基于视频记忆机制的三维与动态超声/内镜实时分割基座（如 MedSAM2 与医疗流式推理框架 NVIDIA Holoscan 融合）
- [ ] DICOM-WSI（病理 DICOM 标准）在主流扫描仪与 PACS 中的全面普及，推动放射科与病理科多模态影像在统一 OHIF/Orthanc 架构下融合阅片
- [ ] 医疗影像智能体协议（DICOMweb MCP Server 与 MONAI Deploy Agentic Workflows）在院内多学科会诊（MDT）中的受控编排与审计追踪
- [ ] 面向 FDA PCCP（预定变更控制计划）与欧盟 AI 法案的持续学习医疗影像模型可解释性、漂移监测与联邦学习平台（如 Kaapana / NVIDIA FLARE）

</details>

<a id="cat-05-bioinformatics-singlecell"></a>

### 05. 生物信息学、单细胞测序与多组学分析工作流（20 条）

> 覆盖现代生物信息学自动化工作流（Nextflow/nf-core、Snakemake）、单细胞与空间多组学双核心技术栈（Python scverse 生态与 R Seurat/Bioconductor 生态）、千万级单细胞图谱数据基础设施（CZ CELLxGENE Census）以及新一代 AI 科学生信智能体技能与 MCP 工具链。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/05-bioinformatics-singlecell.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Biopython**](https://github.com/biopython/biopython) | 基础工具库、可视化平台与单细胞图谱 API | `GitHub Repo` | 必看核心 | ⭐ 5.31k | 计算分子生物学与生物信息学领域最基础的 Python 标准工具库，提供序列读写、结构生物学解析与公共生物数据库 API 访问能力。 |
| [**Nextflow**](https://github.com/nextflow-io/nextflow) | 生信工作流引擎与标准化流水线 | `Workflow` | 必看核心 | ⭐ 3.56k | 工业界与大型基因组计划首选的云原生数据流工作流编排引擎，为大规模高通量测序提供高并发、可移植且严格可复现的计算调度底座。 |
| [**Snakemake**](https://github.com/snakemake/snakemake) | 生信工作流引擎与标准化流水线 | `Workflow` | 必看核心 | ⭐ 2.93k | 基于 Python 声明式规则引擎的经典生物信息学工作流管理系统，以极高的可读性与灵活性深受计算生物学实验室与定制化多组学研发青睐。 |
| [**Seurat**](https://github.com/satijalab/seurat) | 单细胞与统计基因组学（R / Bioconductor 栈） | `Framework` | 必看核心 | ⭐ 2.83k | R 语言生态使用最广泛的单细胞基因组学、空间转录组与多模态数据质控、整合及探索性分析旗舰工具包。 |
| [**Scanpy**](https://github.com/scverse/scanpy) | 单细胞与空间多组学（Python / scverse 栈） | `Framework` | 必看核心 | ⭐ 2.65k | Python 生态最核心的可扩展单细胞基因表达分析框架，构建于 AnnData 数据结构之上，连接预处理、聚类注释与下游深度学习工具链。 |
| [**scvi-tools**](https://github.com/scverse/scvi-tools) | 单细胞与空间多组学（Python / scverse 栈） | `Framework` | 必看核心 | ⭐ 1.75k | 基于 PyTorch 构建的单细胞、多组学与空间组学深度概率生成模型库，在跨批次整合与多模态联合表征任务中长期稳居基准评测前列。 |
| [**Single-Cell Best Practices**](https://github.com/theislab/single-cell-best-practices) | AI 生信智能体、单细胞大模型与权威基准 | `Guide` | 必看核心 | ⭐ 1.32k | 单细胞与空间多组学计算分析领域的百科全书式社区最佳实践指南，与 scverse 生态深度协同并同步前沿算法选型共识。 |
| [**nf-core/scrnaseq**](https://github.com/nf-core/scrnaseq) | 生信工作流引擎与标准化流水线 | `Workflow` | 必看核心 | ⭐ 368 | nf-core 社区官方维护的单细胞转录组测序标准化生产流水线，开箱即用完成从原始 FASTQ 质控、比对定量到空液滴过滤的全自动化处理。 |
| [**CZ CELLxGENE Discover Census**](https://github.com/chanzuckerberg/cellxgene-census) | 基础工具库、可视化平台与单细胞图谱 API | `Data/API` | 必看核心 | ⭐ 133 | 由 CZI 构建的云端千万级标准化单细胞图谱查询平台与高性能 Python/R API，为单细胞参考映射与基础大模型预训练提供核心数据底座。 |
| [**Bioconductor**](https://www.bioconductor.org/) | 单细胞与统计基因组学（R / Bioconductor 栈） | `Platform` | 必看核心 | — | 全球最大的开源统计生物信息学与高通量基因组学 R 软件生态平台，定义了差异表达、变异注释与临床组学统计推断的行业金标准。 |
| [**Galaxy Project**](https://github.com/galaxyproject/galaxy) | 基础工具库、可视化平台与单细胞图谱 API | `Platform` | 强烈推荐 | ⭐ 1.92k | 开源 Web 交互式生物医学计算与工作流平台，赋予无编程背景的湿实验与临床医学研究者透明、可复现、可共享的生信分析能力。 |
| [**MultiQC**](https://github.com/MultiQC/MultiQC) | 生信工作流引擎与标准化流水线 | `GitHub Repo` | 强烈推荐 | ⭐ 1.52k | 跨工具、多样本生信质控日志自动聚合与交互式报告生成引擎，是几乎所有现代测序自动化流水线（如 nf-core）的标配收尾环节。 |
| [**nf-core/rnaseq**](https://github.com/nf-core/rnaseq) | 生信工作流引擎与标准化流水线 | `Workflow` | 强烈推荐 | ⭐ 1.42k | nf-core 生信标准自动化流水线生态中应用最广的转录组定量黄金管线，代表社区模块化 CI 测试与临床转化级可复现工程规范。 |
| [**Squidpy**](https://github.com/scverse/squidpy) | 单细胞与空间多组学（Python / scverse 栈） | `GitHub Repo` | 强烈推荐 | ⭐ 624 | 构建于 Scanpy 与 AnnData 之上的空间分子组学分析与可视化工具包，支持空间邻域图统计与病理组织图像特征联合挖掘。 |
| [**Signac**](https://github.com/stuart-lab/signac) | 单细胞与统计基因组学（R / Bioconductor 栈） | `GitHub Repo` | 强烈推荐 | ⭐ 433 | 与 Seurat 无缝衔接的 R 语言单细胞染色质组学（scATAC-seq、单细胞表观多组学）端到端分析框架。 |
| [**Muon**](https://github.com/scverse/muon) | 单细胞与空间多组学（Python / scverse 栈） | `Framework` | 强烈推荐 | ⭐ 281 | 面向单细胞多模态组学联合分析的 Python 框架及 MuData 容器实现，打通转录组、染色质可及性与蛋白质组跨模态协同建模。 |
| [**Orchestrating Single-Cell Analysis with Bioconductor (OSCA)**](https://bioconductor.org/books/release/OSCA/) | 单细胞与统计基因组学（R / Bioconductor 栈） | `Guide` | 强烈推荐 | ⭐ 112 | 基于 Bioconductor 生态编撰的单细胞测序分析权威开源专著与实战教程，深度阐明单细胞统计建模与多样本实验设计避坑法则。 |
| [**scGPT**](https://github.com/bowang-lab/scGPT) | AI 生信智能体、单细胞大模型与权威基准 | `GitHub Repo` | 前沿追踪 | ⭐ 1.69k | 面向单细胞生物学与多组学表征学习的生成式预训练 Transformer 基础大模型，将细胞视为“句子”、基因视为“词元”解码细胞状态与调控网络。 |
| [**SpatialData**](https://github.com/scverse/spatialdata) | 单细胞与空间多组学（Python / scverse 栈） | `Framework` | 前沿追踪 | ⭐ 415 | 新一代开放式多模态空间组学统一数据框架与 OME-Zarr 存储标准，适配 10x Xenium、Visium HD、MERSCOPE 等亚细胞级空间技术。 |
| [**Open Problems in Single-Cell Analysis**](https://github.com/openproblems-bio/openproblems) | AI 生信智能体、单细胞大模型与权威基准 | `Paper/Benchmark` | 进阶扩展 | ⭐ 450 | 单细胞计算生物学最权威的社区持续集成基准评测平台（Living Benchmark），用于客观量化和横向对比各类单细胞与多组学算法在真实数据集上的表现。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 虚拟细胞与单细胞基础大模型（Virtual Cell & Single-Cell Foundation Models，如 scGPT、TranscriptFormer、STATE）在零样本药物扰动与基因敲除预测中的工业化落地
- [ ] 亚细胞级高分辨率空间多组学（10x Visium HD、Xenium、Stereo-seq）与病理全切片图像（WSI）基于 SpatialData + OME-Zarr 的统一多模态融合分析
- [ ] 基于 TileDB-SOMA 与云原生流式加载架构的亿级单细胞全景图谱（Population-scale Single-Cell Atlases）免下载在线训练管线
- [ ] AI 生信科研智能体标准化协议演进：Agent Skills（SKILL.md）与生物医学 MCP Server（BioMCP / BioContext）对湿实验设计到干实验报告的端到端闭环自动化
- [ ] 长读长单细胞测序（Oxford Nanopore / PacBio 单细胞全长转录本与异构体分析）在肿瘤新抗原发现与罕见病剪接变异诊断中的标准化 nf-core 流水线
- [ ] 隐私增强计算与联邦单细胞学习（Federated Single-Cell Integration）在跨国多中心临床队列合规联合建模中的应用

</details>

<a id="cat-06-ai-drug-discovery-proteins"></a>

### 06. AI 药物发现、蛋白质结构预测与分子生成开源生态（21 条）

> 聚焦诺奖级蛋白质三维结构预测、全原子生物分子复合物建模、蛋白质从头设计、化学信息学与小分子生成优化，以及 ChEMBL/PubChem 权威活性数据 API 与 MCP 科研智能体的全栈 AI 制药开源生态图谱。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/06-ai-drug-discovery-proteins.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**AlphaFold 3**](https://github.com/google-deepmind/alphafold3) | 全原子生物分子结构预测 | `GitHub Repo` | 必看核心 | ⭐ 8.93k | 诺奖团队 Google DeepMind 开源的第三代全原子生物分子结构与相互作用预测推理引擎，支持蛋白质、DNA、RNA、小分子配体及共价修饰的联合三维建模。 |
| [**Boltz (Boltz-1 & Boltz-2)**](https://github.com/jwohlwend/boltz) | 全原子结构与结合亲和力预测 | `GitHub Repo` | 必看核心 | ⭐ 4.40k | 首个在全原子生物分子结构预测精度上追平 AlphaFold 3 且完全开放商用许可的开源基础模型体系，Boltz-2 更进一步实现了结构与结合亲和力的联合预测。 |
| [**RDKit**](https://github.com/rdkit/rdkit) | 化学信息学底层引擎 | `Framework` | 必看核心 | ⭐ 3.77k | 全球化学信息学与 AI 小分子制药领域无可替代的开源基础设施，几乎所有分子机器学习框架、虚拟筛选管线与化学 Agent 均构建于 RDKit 之上。 |
| [**RFdiffusion**](https://github.com/RosettaCommons/RFdiffusion) | 蛋白质骨架从头生成 | `GitHub Repo` | 必看核心 | ⭐ 3.17k | 华盛顿大学蛋白质设计研究所（Baker Lab）开源的蛋白质三维骨架生成扩散模型，彻底重塑了从头蛋白质设计（De Novo Protein Design）的工业级研发范式。 |
| [**ESM3 & ESMC (EvolutionaryScale)**](https://github.com/Biohub/esm) | 多模态蛋白质基础模型 | `GitHub Repo` | 必看核心 | ⭐ 3.06k | 由原 Meta FAIR 蛋白质团队创立的 EvolutionaryScale 推出的前沿生成式蛋白质语言模型体系，能够同时对蛋白质的序列、三维结构与功能进行联合推理与可编程生成。 |
| [**ColabFold**](https://github.com/sokrypton/ColabFold) | 蛋白质高通量结构预测 | `Workflow` | 必看核心 | ⭐ 3.04k | 结合 MMseqs2 极速序列检索与 AlphaFold2/ESMFold 的开源高通量蛋白质结构预测工作流，是目前全球结构生物学实验室与制药团队使用率最高的折叠工具。 |
| [**ProteinMPNN**](https://github.com/dauparas/ProteinMPNN) | 蛋白质逆折叠与序列设计 | `GitHub Repo` | 必看核心 | ⭐ 1.95k | 基于消息传递图神经网络的蛋白质逆折叠（Inverse Folding）黄金标准工具，给定 RFdiffusion 等生成的三维骨架即可极速设计出能稳定折叠为该构象的氨基酸序列。 |
| [**ChEMBL Web Services & Python Client**](https://github.com/chembl/chembl_webresource_client) | 药物生物活性数据库与 API | `Data/API` | 必看核心 | ⭐ 457 | 欧洲生物信息研究所（EMBL-EBI）官方维护的 ChEMBL 药物生物活性数据库 Python 客户端与 REST API 接口，是构建靶点 SAR/QSAR 训练集最权威的真实实验数据源。 |
| [**PubChem PUG REST API**](https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest) | 全球最大开放化学数据 API | `Data/API` | 必看核心 | — | 美国国立卫生研究院（NIH/NCBI）提供的 PubChem Power User Gateway（PUG）官方 RESTful 接口，为化学信息学管线与科研 Agent 提供全球最大规模的公共化合物属性与活性检索服务。 |
| [**DeepChem**](https://github.com/deepchem/deepchem) | AI 分子机器学习框架 | `Framework` | 强烈推荐 | ⭐ 7.23k | 致力于普及生命科学与材料科学深度学习的开源 Python 平台，提供从分子特征工程、MoleculeNet 基准测试到图神经网络建模的一站式工具链。 |
| [**FAIR ESM (ESM-2 & ESMFold)**](https://github.com/Biohub/esm-archive) | 蛋白质语言模型 | `GitHub Repo` | 强烈推荐 | ⭐ 4.17k | Meta 基础人工智能研究院开源的经典蛋白质语言模型仓库，包含被广泛用作生物特征提取器的 ESM-2、免 MSA 快速折叠模型 ESMFold 及逆折叠模型 ESM-IF1。 |
| [**OpenFold**](https://github.com/aqlaboratory/openfold) | 可训练蛋白质结构预测底座 | `Framework` | 强烈推荐 | ⭐ 3.47k | 基于 PyTorch 完整复现并深度优化的可训练蛋白质结构预测框架，打破了原版 AlphaFold2 不可重训练的局限，是药企利用内部专有晶体数据微调模型的标准底座。 |
| [**Chai-1**](https://github.com/chaidiscovery/chai-lab) | 全原子生物分子结构预测 | `GitHub Repo` | 强烈推荐 | ⭐ 2.03k | Chai Discovery 推出的多模态生物分子结构预测基础模型，统一预测蛋白质、小分子、DNA、RNA 与共价修饰复合物，代码与权重均对商业应用开放。 |
| [**DiffDock**](https://github.com/gcorso/DiffDock) | 扩散模型分子盲对接 | `GitHub Repo` | 强烈推荐 | ⭐ 1.62k | MIT 团队提出的基于扩散生成模型的小分子-蛋白质盲对接（Molecular Docking）开创性开源工具，无需预先指定结合口袋即可快速采样高置信度配体结合姿态。 |
| [**Therapeutics Data Commons (TDC)**](https://github.com/mims-harvard/TDC) | AI 制药数据集与评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 1.31k | 哈佛医学院团队主导的贯穿新药研发全生命周期的 AI 就绪（AI-Ready）数据集、标准划分策略、分子生成 Oracle 与权威评测基准平台。 |
| [**REINVENT 4**](https://github.com/MolecularAI/REINVENT4) | 小分子从头生成与多目标优化 | `GitHub Repo` | 强烈推荐 | ⭐ 943 | 跨国药企阿斯利康（AstraZeneca）开源的生产级 AI 小分子生成设计框架，经过真实新药研发管线千锤百炼，是先导化合物多目标优化的标杆工程实现。 |
| [**Biomni**](https://github.com/snap-stanford/Biomni) | 生物医药通用科研 Agent | `Agent Skill` | 前沿追踪 | ⭐ 4.17k | 斯坦福大学 SNAP 实验室开源的通用生物医学 AI 智能体框架，能够自主规划并执行跨靶点组学分析、蛋白质结构探查与早期药物发现的复杂多步科研任务。 |
| [**Protenix**](https://github.com/bytedance/Protenix) | 全原子生物分子结构预测 | `GitHub Repo` | 前沿追踪 | ⭐ 2.15k | 字节跳动 AI4Science 团队开源的 AlphaFold 3 级全原子生物分子结构预测与训练套件，提供完整的训练与推理框架及可商用开源权重。 |
| [**ChEMBL MCP Server**](https://github.com/Augmented-Nature/ChEMBL-MCP-Server) | 化学信息学 MCP 协议服务 | `MCP Server` | 前沿追踪 | ⭐ 89 | 基于 Model Context Protocol 标准封装的 ChEMBL 药物生物活性数据库工具网关，让 AI 助手与科研智能体能够零幻觉地实时查询真实药化活性与靶点机制数据。 |
| [**TorchDrug**](https://github.com/DeepGraphLearning/torchdrug) | 图神经网络与药物研发框架 | `Framework` | 进阶扩展 | ⭐ 1.59k | 由 Mila 研究院开源的 PyTorch 原生药物发现机器学习框架，专注于分子图神经网络（GNN）、蛋白质几何深度学习、逆合成分析与从头分子生成。 |
| [**Awesome-SBDD (Structure-Based Drug Design)**](https://github.com/zaixizhang/Awesome-SBDD) | 基于结构的药物设计精选集 | `Awesome List` | 进阶扩展 | ⭐ 153 | 专注于基于靶点三维结构的 AI 药物设计（SBDD）高口碑开源文献与代码索引清单，全面覆盖三维口袋感知分子生成、分子对接与亲和力预测前沿工作。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 全原子结构与结合亲和力一体化开源模型（如 Boltz-2 演进与 OpenFold3 正式权重）：突破静态构象预测，迈向接近自由能微扰（FEP）精度的工业级亲和力快速评估。
- [ ] 蛋白质动态构象系综（Conformational Ensembles）生成模型：从单一静态晶体结构走向变构调节、隐匿口袋（Cryptic Pockets）与热力学分布采样。
- [ ] 全原子协同从头设计（如 RFdiffusion All-Atom / PXDesign）：围绕小分子配体、金属离子或核酸靶点直接在原子精度上同步生成结合口袋骨架与侧链。
- [ ] 生命科学 MCP 协议生态与自主湿实验闭环（Self-Driving Labs）：以 Biomni 与 ChEMBL-MCP-Server 为代表的工具协议对接云端自动化合成与高通量筛选工作站。
- [ ] 跨尺度基因组-蛋白质组-化学扰动统一基础模型（如 ESM3 扩展生态）：打通序列进化、三维折叠结构与细胞级小分子药效响应表征。
- [ ] 合成可及性内生约束生成（Synthesizability-Constrained Generation）与生物安全护栏：将商业分子砌块与真实反应模板嵌入流匹配/扩散过程，从源头消除不可合成幻觉。

</details>

<a id="cat-07-fhir-ehr-opensource"></a>

### 07. 开源电子病历 (EMR/HIS)、HL7 FHIR 标准与医疗互操作（19 条）

> 全面覆盖现代开源无头医疗开发平台（Medplum）、企业级 HL7 FHIR 服务器（HAPI FHIR、Microsoft FHIR、LinuxForHealth）、主流开源电子病历与医院信息系统（OpenEMR、OpenMRS、Bahmni、GNU Health、Frappe Health）、轻量级 DICOM 影像生态（Orthanc + OHIF）以及 SMART on FHIR、Mirth 互操作引擎与临床 AI MCP 工具链。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/07-fhir-ehr-opensource.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**OpenEMR**](https://github.com/openemr/openemr) | 开源电子病历与医院信息系统 (EMR/HIS) | `Platform` | 必看核心 | ⭐ 5.74k | 全球装机量最大的全功能开源电子健康档案（EHR）与诊所运营管理系统之一，广泛服务于全球中小型医疗机构、专科诊所与医学教学培训。 |
| [**Medplum**](https://github.com/medplum/medplum) | FHIR 服务器与无头临床数据底座 | `Platform` | 必看核心 | ⭐ 2.90k | 现代开源无头（Headless）医疗开发平台与 FHIR 原生临床数据仓库（CDR），专为快速构建定制化电子病历、远程医疗、AI 辅助诊断及实验室互操作应用而设计。 |
| [**HAPI FHIR**](https://github.com/hapifhir/hapi-fhir) | FHIR 服务器与无头临床数据底座 | `Framework` | 必看核心 | ⭐ 2.47k | Java 生态事实标准的开源 HL7 FHIR 核心开发框架与 API 实现库，由 Smile Digital Health 主导维护，支撑全球众多国家级健康信息交换平台与商业 EHR 底层。 |
| [**OpenMRS Core**](https://github.com/openmrs/openmrs-core) | 开源电子病历与医院信息系统 (EMR/HIS) | `Platform` | 必看核心 | ⭐ 2.04k | 全球公共卫生与数字医疗领域最具影响力的模块化开源电子病历平台核心引擎，在数十个国家的国家级初级卫生保健、HIV/结核病及慢病纵向追踪网络中大规模运行。 |
| [**NextGen Connect (Mirth Connect)**](https://github.com/nextgenhealthcare/connect) | SMART on FHIR 与医疗集成互操作引擎 | `Platform` | 必看核心 | ⭐ 1.23k | 医疗行业应用最广泛的开源跨协议临床消息集成引擎（医疗 ESB），是打通医院封闭遗留 HIS/LIS 系统与现代云端 FHIR 数据底座的核心桥梁。 |
| [**SMART on FHIR JavaScript Client (fhirclient)**](https://github.com/smart-on-fhir/client-js) | SMART on FHIR 与医疗集成互操作引擎 | `Framework` | 必看核心 | ⭐ 358 | SMART Health IT 官方维护的 JavaScript/TypeScript 核心客户端 SDK，是开发跨厂商可插拔临床决策支持（CDS）与医生工作站嵌入式微应用的必备库。 |
| [**Synthea Patient Population Simulator**](https://github.com/synthetichealth/synthea) | 开发建模、合成数据与移动端工具链 | `Data/API` | 强烈推荐 | ⭐ 3.54k | MITRE 机构开源的高保真合成患者人群与全生命周期电子病历生成器，是全球医疗互操作测试、FHIR 服务器性能压测与医疗 AI 算法预验证的标准数据引擎。 |
| [**Microsoft FHIR Server**](https://github.com/microsoft/fhir-server) | FHIR 服务器与无头临床数据底座 | `GitHub Repo` | 强烈推荐 | ⭐ 1.41k | 微软开源的 .NET / C# 企业级 HL7 FHIR 服务器实现，针对大规模云原生临床数据持久化、高并发检索与医疗安全合规场景深度优化。 |
| [**Frappe Health (Marley)**](https://github.com/earthians/marley) | 开源电子病历与医院信息系统 (EMR/HIS) | `GitHub Repo` | 强烈推荐 | ⭐ 570 | 基于 Python/JS Frappe 框架与 ERPNext 生态打造的现代开源医院与连锁诊所运营系统（HIS/EMR），兼具清爽现代 Web 交互与强大的业财一体化能力。 |
| [**HAPI FHIR JPA Server Starter**](https://github.com/hapifhir/hapi-fhir-jpaserver-starter) | FHIR 服务器与无头临床数据底座 | `GitHub Repo` | 强烈推荐 | ⭐ 553 | HAPI FHIR 官方提供的开箱即用企业级 FHIR JPA 服务器启动工程，无需从零编写持久层即可快速部署符合 HL7 规范的临床数据中心。 |
| [**Bahmni HIS (Docker Distribution)**](https://github.com/Bahmni/bahmni-docker) | 开源电子病历与医院信息系统 (EMR/HIS) | `Platform` | 强烈推荐 | ⭐ 49 | 由 Thoughtworks 发起并由社区联盟维护的开源一体化医院信息系统（HIS）发行版，专为中小型医院与资源受限地区提供覆盖“挂号-诊疗-检验-影像-收费”全闭环的数字底座。 |
| [**SMART App Launcher v2**](https://github.com/smart-on-fhir/smart-launcher-v2) | SMART on FHIR 与医疗集成互操作引擎 | `Workflow` | 强烈推荐 | ⭐ 37 | SMART on FHIR 官方提供的 EHR 应用启动仿真沙箱与测试工作流引擎，用于在研发阶段全真模拟电子病历内嵌应用的上下文授权与安全启动流程。 |
| [**GNU Health**](https://www.gnuhealth.org/) | 开源电子病历与医院信息系统 (EMR/HIS) | `Platform` | 强烈推荐 | — | 屡获联合国与世界卫生组织认可的自由软件医院信息系统与公共卫生管理平台，适用于公立医院网络、区域流行病学监测及精准医学档案管理。 |
| [**WSO2 FHIR MCP Server**](https://github.com/wso2/fhir-mcp-server) | 医疗 AI 智能体互操作与生态索引 | `MCP Server` | 前沿追踪 | ⭐ 145 | 企业级集成厂商 WSO2 开源的 HL7 FHIR Model Context Protocol（MCP）服务器，为临床 AI 智能体提供安全连接底层 FHIR 电子病历 API 的标准化上下文工具桥接层。 |
| [**fhir.resources (Python Pydantic Models)**](https://github.com/nazrulworld/fhir.resources) | 开发建模、合成数据与移动端工具链 | `GitHub Repo` | 进阶扩展 | ⭐ 549 | Python 医疗数据工程与临床 AI 生态最主流的 HL7 FHIR 强类型数据模型库，借助 Pydantic 实现对全量 FHIR 资源的高性能序列化与结构合规性校验。 |
| [**LinuxForHealth FHIR Server**](https://github.com/LinuxForHealth/FHIR) | FHIR 服务器与无头临床数据底座 | `GitHub Repo` | 进阶扩展 | ⭐ 378 | LinuxForHealth 基金会托管的企业级高性能 Java HL7 FHIR 服务器（前身为 IBM FHIR Server），专注于大规模健康数据交换与严格规范校验。 |
| [**OpenELIS Global 2**](https://github.com/DIGI-UW/OpenELIS-Global-2) | 开源电子病历与医院信息系统 (EMR/HIS) | `GitHub Repo` | 进阶扩展 | ⭐ 328 | 由华盛顿大学数字健康团队主导维护的企业级开源临床实验室信息管理系统（LIS/LIMS），广泛用于国家级参比实验室与医院检验科互操作网络。 |
| [**FHIR Shorthand SUSHI Compiler**](https://github.com/FHIR/sushi) | 开发建模、合成数据与移动端工具链 | `Framework` | 进阶扩展 | ⭐ 194 | HL7 官方认证的 FHIR Shorthand（FSH）领域特定语言编译器，大幅降低编写国家级、区域级或专科级 FHIR 实施指南（Implementation Guides）与临床数据约束模型的门槛。 |
| [**Awesome FHIR**](https://github.com/fhir-fuel/awesome-FHIR) | 医疗 AI 智能体互操作与生态索引 | `Awesome List` | 进阶扩展 | ⭐ 146 | GitHub 社区维护的高质量 HL7 FHIR 开源生态全景导航清单，汇集了全球主流开源 FHIR 服务端、开发工具包、公开测试端点与学习指南。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] FHIR R5 与 R6 规范演进及跨版本平滑迁移：追踪 HL7 FHIR R6 核心资源成熟度固化与存量 R4 系统向 R5 SubscriptionTopic 事件驱动架构的无损迁移工具链。
- [ ] FHIR 原生 MCP Server 与受控临床 Agent 编排：关注遵循 SMART Backend Services 鉴权与 FHIR AuditEvent 可追溯规范的医疗级 MCP 协议实现，防范大模型越权读写与结构化幻觉。
- [ ] SQL-on-FHIR v2 与真实世界数据（RWD）湖仓一体：追踪 HL7 官方 ViewDefinition 扁平化投影标准与 Bulk Data $export 在临床科研队列筛选、药物警戒与医保精算中的规模化普及。
- [ ] openEHR 与 HL7 FHIR 双核互补架构：关注以 openEHR 承担院内高复杂度纵向临床原型持久化、以 HL7 FHIR 承担跨机构 REST API 交换的新一代大型医院核心系统重构范式。
- [ ] DICOMweb + FHIR ImagingStudy 多模态 AI 闭环：追踪 Orthanc、OHIF 与医学影像推理流水线通过 DICOM SR（结构化报告）自动回写电子病历临床工作流的标准实践。
- [ ] 全球强制医疗互操作法规催生的接口商业红利：持续监测欧盟健康数据空间（EHDS）、美国 CMS 先期授权 FHIR API 强制令及新兴市场国家级数字卫生底座（OpenMRS 3 / OpenHIE）带来的合规中间件需求。

</details>

<a id="cat-08-medical-llms-ai-scribe"></a>

### 08. 医疗垂直大模型、门诊语音自动写病历 (AI Scribe) 与评测（20 条）

> 聚焦开源医疗垂直大模型（MedGemma、OpenBioLLM、BioMistral、HuatuoGPT）、真实临床多轮评测基准（HealthBench、ACI-Bench、MedQA、CMB）以及门诊语音自动生成结构化 SOAP 病历与病案质控（MedASR、WhisperX、LangExtract、MedCAT、FHIR MCP）的全栈开源架构与落地指南。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/08-medical-llms-ai-scribe.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**LangExtract (Google 溯源级临床文本结构化抽取库)**](https://github.com/google/langextract) | 病历结构化质控、FHIR 集成与生态目录 | `Framework` | 必看核心 | ⭐ 40.1k | Google 开源的带精确原文字符级溯源定位（Source Grounding）的结构化信息抽取 Python 库，广泛应用于门诊转写稿与非结构化病历中的用药、剂量、不良反应及体征防幻觉提取。 |
| [**WhisperX (词级时间戳与医患说话人分离引擎)**](https://github.com/m-bain/whisperX) | 门诊语音识别与自动写病历工作流 | `Framework` | 必看核心 | ⭐ 27.3k | 生产级开源门诊 AI Scribe 标配语音底座，在 faster-whisper 基础上融合音素强制对齐（Wav2Vec2）与 Pyannote 说话人分离，精准区分“医生提问”与“患者主诉”。 |
| [**MedGemma**](https://github.com/Google-Health/medgemma) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 必看核心 | ⭐ 1.76k | Google 推出的开放权重医疗多模态与临床文本基座大模型家族，针对电子病历（EHR）摘要、临床问答、影像报告解读及智能体工具调用深度优化。 |
| [**HuatuoGPT-o1 (华佗慢思考医疗大模型)**](https://github.com/FreedomIntelligence/HuatuoGPT-o1) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 必看核心 | ⭐ 1.38k | 面向复杂临床鉴别诊断的开源医疗慢思考（o1 范式）推理大模型，通过医学验证器引导的长思维链显著降低临床幻觉并提升多步诊断准确率。 |
| [**MedQA (USMLE 多语种执业医师资格考试基准)**](https://github.com/jind11/MedQA) | 临床问答与自动病历评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 415 | 源自美国（USMLE）与中国大陆/台湾地区国家执业医师资格考试真题的跨语种临床医学知识与病例推理经典基准。 |
| [**MedASR (Google 医疗垂直自动语音识别模型)**](https://github.com/Google-Health/medasr) | 门诊语音识别与自动写病历工作流 | `GitHub Repo` | 必看核心 | ⭐ 149 | Google Health 专为临床口述听写、放射科报告语音录入与门诊医患对话转写而微调的医疗领域专用自动语音识别（ASR）开放模型。 |
| [**ACI-Bench (门诊环境临床智能病历生成基准)**](https://github.com/wyim/aci-bench) | 临床问答与自动病历评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 91 | 专为评测“门诊医患口语对话自动转写为结构化临床病历（SOAP Note）”而构建的环境临床智能（Ambient Clinical Intelligence）权威开源基准。 |
| [**HealthBench (OpenAI 真实临床对话评测集)**](https://huggingface.co/datasets/openai/healthbench) | 临床问答与自动病历评测基准 | `Paper/Benchmark` | 必看核心 | — | OpenAI 联合全球 60 个国家 262 名执业医师打造的下一代开放式医疗多轮对话、临床安全性与信息追问完整性评测基准。 |
| [**OpenBioLLM (Llama-3-8B / 70B)**](https://huggingface.co/aaditya/OpenBioLLM-Llama3-70B) | 医疗垂直基座与推理大模型 | `Data/API` | 必看核心 | — | 基于 Meta Llama 3 深度领域自适应与 DPO 对齐的顶尖开源生物医学大模型，在 MedQA、MedMCQA 与临床文档摘要任务中表现优异。 |
| [**Meditron (7B / 70B)**](https://github.com/epfLLM/meditron) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 强烈推荐 | ⭐ 2.23k | 由 EPFL 团队研发、基于权威临床实践指南（Clinical Practice Guidelines）与 PubMed 全文持续预训练的开源医学基座大模型。 |
| [**MedCAT (医疗概念标注与 SNOMED-CT/ICD 编码质控引擎)**](https://github.com/CogStack/MedCAT) | 病历结构化质控、FHIR 集成与生态目录 | `GitHub Repo` | 强烈推荐 | ⭐ 527 | 源自英国 NHS 临床实践的旗舰级电子病历命名实体识别与链接（NER+L）工具，可将自由病历文本精准对齐至 SNOMED-CT、UMLS 与 ICD-10 标准医学本体。 |
| [**HuatuoGPT-II (华佗二代中文医疗大模型)**](https://github.com/FreedomIntelligence/HuatuoGPT-II) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 强烈推荐 | ⭐ 418 | 采用创新“一阶段领域自适应协议”训练的高性能中文医疗对话与执业医考大模型，在中文临床问诊与中医/西医规范表述上极具优势。 |
| [**CMB (中文综合医疗大模型评测基准)**](https://github.com/FreedomIntelligence/CMB) | 临床问答与自动病历评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 259 | 全面覆盖中国执业医护药技全科资格考试（CMB-Exam）与真实复杂临床病历多轮循证问诊（CMB-Clin）的中文医疗权威评测体系。 |
| [**OpenScribe (本地优先开源门诊 AI Scribe)**](https://github.com/sammargolis/OpenScribe) | 门诊语音识别与自动写病历工作流 | `Workflow` | 强烈推荐 | ⭐ 247 | 采用 MIT 许可证的轻量级开源临床 AI Scribe 完整工作流，结合 Whisper 语音转写与大模型提示工程，支持浏览器本地存储与结构化 SOAP 病历一键生成。 |
| [**PriMock57 (初级保健门诊音频与 SOAP 病历配对集)**](https://github.com/babylonhealth/primock57) | 临床问答与自动病历评测基准 | `Data/API` | 强烈推荐 | ⭐ 129 | 包含 57 场模拟全科门诊问诊原始录音音频、逐句人工精确转写稿及医生撰写的对应临床 SOAP 病历的端到端多模态评测数据集。 |
| [**BioMistral**](https://github.com/BioMistral/BioMistral) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 强烈推荐 | ⭐ 82 | 基于 Mistral-7B 并在大规模 PubMed Central 医学文献上继续预训练与模型融合（Model Merging）的轻量级Apache-2.0开源医疗大模型。 |
| [**Open Medical-LLM Leaderboard**](https://huggingface.co/spaces/openlifescienceai/open_medical_llm_leaderboard) | 临床问答与自动病历评测基准 | `Platform` | 强烈推荐 | — | 由 Open Life Science AI 联合 Hugging Face 运营的开源医疗大模型标准化横向对比排行榜，追踪全球开源医疗权重真实能力演进。 |
| [**ScribeAId OSS (流式自托管临床语音写病历系统)**](https://github.com/ReportAId/scribeaid-oss) | 门诊语音识别与自动写病历工作流 | `GitHub Repo` | 前沿追踪 | ⭐ 16 | 面向诊所与医院私有化自托管设计的模块化开源临床 AI Scribe 平台，支持 WebSocket 实时录音流转写与可插拔医疗语音/大模型后端。 |
| [**PyHealth (医疗电子病历纵向建模与数据质控工具箱)**](https://github.com/sunlabuiuc/PyHealth) | 病历结构化质控、FHIR 集成与生态目录 | `Framework` | 进阶扩展 | ⭐ 1.74k | 专为临床 AI 打造的端到端 Python 深度学习与数据验证工具包，原生支持 MIMIC-III/IV、eICU 与 OMOP-CDM 等主流电子病历标准模型。 |
| [**Awesome Medical LLMs and Agents**](https://github.com/ZJU4HealthCare/Awesome-Medical-LLMs-and-Agents) | 病历结构化质控、FHIR 集成与生态目录 | `Awesome List` | 进阶扩展 | ⭐ 2 | 由浙江大学智慧医疗团队持续维护的医疗垂直大模型、多智能体协同会诊（Multi-Agent Clinical Workflows）及电子病历质控全景开源资源目录。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 端侧离线多模态 AI Scribe：基于 MedGemma 2 E4B（LiteRT-LM）与本地量化 MedASR 的全离线诊室平板/工牌方案，彻底消除医院云端传输隐私顾虑
- [ ] 医嘱自动提取与预下单 Agent（Order Extraction）：从门诊医患对话中自动提取检验、检查、处方草稿并通过 FHIR MCP Server 推送至 HIS 待签队列（参考 MEDIQA-OE 竞赛演进）
- [ ] 实时病历内涵质控（Real-time CDI）与医保 DRG/DIP 协同：在写病历同时实时校验诊断依据完整性与 ICD-10 编码合规性，辅助减少医保拒付与漏编
- [ ] 基于评分细则（Rubric-based）的临床智能体动态评测：效仿 OpenAI HealthBench，将多轮追问主动性、临床危险红旗征象拦截纳入院内上线准入测试
- [ ] 多语种与方言门诊声学鲁棒性：针对老年患者口音、中英夹杂药名缩写的端到端语音-病历联合微调（Speech-to-SOAP Audio LLM）
- [ ] 计算机操作智能体（Clinical CUA）与传统封闭 HIS 兼容：针对无开放 FHIR 接口的老旧院内系统，结合受控 UI 自动化与审计日志完成病历回填

</details>

<a id="cat-09-fda-nmpa-pharmacovigilance"></a>

### 09. 药械注册申报 (FDA/NMPA)、openFDA 与药物警戒监控（19 条）

> 全面覆盖中美药械注册申报（FDA 510(k)/NDA/BLA 与中国 NMPA/CDE/CMDE/UDI）、openFDA/DailyMed/AccessGUDID 核心监管 API、FAERS/MAUDE 药物警戒信号挖掘算法库、CDISC/eCTD 电子申报自动化质检引擎及新一代监管情报 MCP Server 与 Agent Skills。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/09-fda-nmpa-pharmacovigilance.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**FDA/openfda (Official ETL & Backend)**](https://github.com/FDA/openfda) | FDA 开放数据与 API | `GitHub Repo` | 必看核心 | ⭐ 727 | openFDA 平台官方开源后端与数据工程仓库，包含基于 Python 和 Luigi 构建的完整监管数据抽取、清洗、实体对齐与 Elasticsearch 索引构建流水线。 |
| [**openEBGM (经验贝叶斯药物警戒信号检测算法库)**](https://github.com/cran/openEBGM) | 药物警戒与不良事件信号挖掘 | `Framework` | 必看核心 | ⭐ 2 | 实现 DuMouchel 经验贝叶斯伽马-泊松收缩（GPS）模型的标准 R 语言软件包，专用于从 FAERS 等大规模稀疏药物-不良事件列联表中稳健挖掘安全风险信号。 |
| [**DailyMed RESTful Web Services API**](https://dailymed.nlm.nih.gov/dailymed/app-dev-web-services.cfm) | FDA 开放数据与 API | `Data/API` | 必看核心 | — | 美国国立医学图书馆（NLM）运营的 FDA 获批上市药品结构化产品说明书（SPL）权威数据库与官方 API，覆盖处方药、OTC、生物制品的完整标签、适应症与 NDC 映射。 |
| [**openFDA Official API Platform**](https://open.fda.gov/apis/) | FDA 开放数据与 API | `Data/API` | 必看核心 | — | 美国 FDA 官方开放监管数据 API 枢纽，提供药品不良事件（FAERS）、说明书（SPL）、Drugs@FDA 获批记录、医疗器械 510(k)/PMA 审批、MAUDE 器械不良事件及召回通告等 20 余个核心 REST 端点。 |
| [**国家药品监督管理局 (NMPA) 政务与数据查询平台**](https://www.nmpa.gov.cn) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `Platform` | 必看核心 | — | 中国药品、医疗器械与化妆品最高监管机构官方门户，提供全品类获批产品批文数据库、生产经营企业许可资质、医疗器械分类目录及飞行检查召回公告检索。 |
| [**国家药监局药品审评中心 (CDE) 信息公开平台**](https://www.cde.org.cn) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `Platform` | 必看核心 | — | 中国新药与仿制药技术审评核心机构门户，实时披露 IND/NDA/ANDA 受理动态、临床试验登记与信息公示、优先审评审批品种及《中国上市药品目录集》。 |
| [**pharmaverse/admiral (eCTD 临床分析数据集 ADaM 构建工具箱)**](https://github.com/pharmaverse/admiral) | eCTD 电子申报与器械 510(k) 质检 | `Framework` | 强烈推荐 | ⭐ 332 | 由罗氏、GSK、强生等跨国药企在 pharmaverse 社区联合共建的模块化开源 R 框架，用于可复现地构建符合 FDA、EMA 与 NMPA eCTD 审评要求的 CDISC ADaM 数据集。 |
| [**510k.fyi (FDA 510(k) 实质等同对比器械血缘图谱)**](https://github.com/wcedmisten/510k.fyi) | eCTD 电子申报与器械 510(k) 质检 | `GitHub Repo` | 强烈推荐 | ⭐ 12 | 自动抓取并解析 FDA 510(k) Summary PDF 审批摘要的开源情报项目，从非结构化审评文档中提取实质等同对比器械（Predicate Device）编号，构建医疗器械获批谱系图。 |
| [**china-medical-device-regs (中国医疗器械法规库与 Agent Skill)**](https://github.com/Alynxiao/china-medical-device-regs) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `Agent Skill` | 强烈推荐 | ⭐ 7 | 结构化汇总国家药监局（NMPA）、器审中心（CMDE）及多省局医疗器械条例、部门规章与技术审评指导原则的离线法规库及 AI Agent 辅助技能。 |
| [**openfda-mcp-server (全端点 openFDA 模型上下文协议服务)**](https://github.com/cyanheads/openfda-mcp-server) | 监管情报 MCP 与 Agent 技能 | `MCP Server` | 强烈推荐 | ⭐ 6 | 支持 STDIO 与 Streamable HTTP 的高可靠 openFDA MCP Server，向 AI 智能体暴露药品不良事件、召回、说明书、短缺、NDC 及 510(k) 器械审批检索工具。 |
| [**AutonLab/fda_maude (医疗器械不良事件批量清洗管道)**](https://github.com/autonlab/fda_maude) | 药物警戒与不良事件信号挖掘 | `GitHub Repo` | 强烈推荐 | ⭐ 1 | 卡内基梅隆大学 AutonLab 开源的 FDA MAUDE 医疗器械不良事件数据库自动化拉取、解压与扁平化清洗脚本，适用于上市后器械安全监控（PMS）与故障模式定量分析。 |
| [**faers-signal (openFDA 实时失衡分析信号检测框架)**](https://github.com/belalzaky/faers-signal) | 药物警戒与不良事件信号挖掘 | `GitHub Repo` | 强烈推荐 | ⭐ 1 | 直连 openFDA FAERS 实时接口的 Python 药物警戒分析工具，自动构建 2x2 列联表并计算比例报告比（PRR）、报告比值比（ROR）、卡方值及 Evans 判定准则。 |
| [**AccessGUDID Medical Device UDI API**](https://accessgudid.nlm.nih.gov/api/v2) | FDA 开放数据与 API | `Data/API` | 强烈推荐 | — | 全球医疗器械唯一标识数据库（GUDID）官方公共查询接口 v2，提供在美上市医疗器械的设备标识符（DI）、型号规格、灭菌参数、GMDN 术语及版本变更历史。 |
| [**国家药监局医疗器械唯一标识 (UDI) 数据库**](https://udi.nmpa.gov.cn) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `Data/API` | 强烈推荐 | — | 中国境内上市医疗器械唯一标识（UDI-DI）官方公共数据库，汇总第一/二/三类器械的产品标识、包装层级、存储操作条件、注册备案号及医保医用耗材代码映射。 |
| [**openpharma-org/fda-mcp (融合橙皮书/紫皮书专利情报的 FDA MCP)**](https://github.com/openpharma-org/fda-mcp) | 监管情报 MCP 与 Agent 技能 | `MCP Server` | 前沿追踪 | ⭐ 5 | 面向医药商业情报与立项尽调的深度 MCP Server，将 openFDA 实时接口与本地缓存的 FDA Orange Book（化药专利、市场独占期、TE 代码）及 Purple Book（生物类似药）关联查询。 |
| [**gxp-agent-skills (医药 GxP 质量合规与注册申报 Agent 技能集)**](https://github.com/opvia/gxp-agent-skills) | 监管情报 MCP 与 Agent 技能 | `Agent Skill` | 前沿追踪 | ⭐ 0 | 专为制药、生物技术与医疗器械 QA/RA 团队打造的开源 Agent Skills 集合，内置直连 api.fda.gov 的 510(k) 审批路径核查、药品短缺追踪及 GxP 合规审查工作流。 |
| [**adepedia-on-ohdsi (基于 AEOLUS 与 OMOP CDM 的 FAERS 标准化管道)**](https://github.com/adepedia/adepedia-on-ohdsi) | 药物警戒与不良事件信号挖掘 | `Workflow` | 进阶扩展 | ⭐ 9 | 融合 AEOLUS 框架与 OHDSI OMOP 通用数据模型的 FAERS 清洗工作流，实现原始季度报告病例去重，并将非标药品名与结局统一映射至 RxNorm 与 SNOMED-CT。 |
| [**RATools-for-eCTD (开源 eCTD 3.2.2 编排发布与校验系统)**](https://github.com/PharmaRA/RATools-for-eCTD) | eCTD 电子申报与器械 510(k) 质检 | `GitHub Repo` | 进阶扩展 | ⭐ 3 | 基于 .NET 与 React 构建的开源 eCTD 电子通用技术文档发布与生命周期管理系统，支持 US FDA eCTD v3.2.2 目录骨架（index.xml / us-regional.xml）生成、MD5 校验与叶子节点验证。 |
| [**nmpa-device-search (NMPA 医疗器械数据检索导出工具)**](https://github.com/cniven1978/nmpa-device-search) | 中国药监 (NMPA/CDE/CMDE) 数据与工具 | `GitHub Repo` | 进阶扩展 | ⭐ 2 | 面向国家药监局医疗器械十余个公开子库（境内/进口注册备案、生产经营许可等）的开源查询与结构化导出工具，支持输出 Excel、CSV 与 JSON 格式。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] ICH eCTD v4.0 全球强制切换周期：跟踪 FDA、EMA、PMDA 与中国 NMPA 从 eCTD v3.2.2 向基于 HL7 RPS 双向消息标准的 eCTD v4.0 迁移路线及开源校验器演进。
- [ ] FDA R-Submissions 原生统计递交生态：关注 R Consortium 与 FDA 推进的临床试验全 R 代码及交互式 Shiny 审评应用直接封装入 eCTD Module 5 的标准化实践。
- [ ] 领域大模型赋能 510(k) 与临床评价报告（CER）撰写：结合 GxP Agent Skills 自动比对最新 CMDE/FDA 指导原则、ISO/IEC 共识标准与同品种对比器械技术参数。
- [ ] 主动药物警戒（Active PV）与真实世界证据（RWE）融合：从被动自发呈报的 FAERS 统计监测转向基于 OHDSI OMOP CDM 跨院电子病历的主动因果推断信号验证。
- [ ] ICH M11 临床电子结构化方案（CeSHarP）：追踪临床试验方案从非结构化文档转向机器可读数字标准并直连 CDISC 数据集定义与 eCTD 编排管线的落地进展。
- [ ] 中国 NMPA UDI 与医保医用耗材编码全链路贯通：关注国家药监局 UDI 数据库与医保分类代码、医院 SPD 供应链及上市后不良事件自动监测接口的数据联动红利。

</details>

<a id="cat-10-clinic-followup-digital-health"></a>

### 10. 专科诊所（口腔/医美/康养）预约、术后随访与私域增长（20 条）

> 面向民营口腔、眼科、医美及慢病康养机构的全栈数字化提效指南：深度整合开源分时预约与专科门诊系统（PMS）、FHIR 术后临床路径自动化随访、企业微信/WhatsApp 私域 SCRM、WebRTC 免安装远程视频问诊、电子知情同意与患者满意度（NPS/PROMs）闭环，并附国家卫健委健康科普短视频与医疗广告穿透式合规避坑框架。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/10-clinic-followup-digital-health.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**n8n**](https://github.com/n8n-io/n8n) | 术后康复随访自动化与临床路径 | `Workflow` | 必看核心 | ⭐ 215.9k | 支持私有化部署的开源 AI 工作流自动化中枢，被全球大量民营诊所用于低代码搭建“预约前 24h/2h 确认提醒 + 术后 D1/D3/D7/D30 康复关怀 + AI 常见问题分诊”流水线。 |
| [**Cal.com**](https://github.com/calcom/cal.diy) | 患者预约与专科门诊管理 | `GitHub Repo` | 必看核心 | ⭐ 51.2k | 全球标杆级开源预约调度基础设施，可灵活配置医美面诊、口腔分时就诊、术前检查等复杂排班规则，内置多轮短信/邮件/日历防爽约自动提醒。 |
| [**Formbricks**](https://github.com/formbricks/formbricks) | 患者满意度收集与电子知情同意 | `GitHub Repo` | 必看核心 | ⭐ 13.5k | 开源客户体验管理与微调查平台（Qualtrics/Typeform 开源平替），完美契合诊所就诊后实时 NPS 口碑收集、差评预警拦截以及术后 PROMs（患者报告结局）结构化采集。 |
| [**HCW@Home**](https://hcw-at-home.com) | 开源远程医疗视频问诊 | `Platform` | 必看核心 | ⭐ 10 | 源自日内瓦大学医院（HUG@Home）的机构级开源远程医疗视频问诊系统，专为医院与专科门诊打造免安装、低带宽适应、高隐私合规的线上术后复查与远程慢病会诊平台。 |
| [**国家卫健委健康科普负面行为清单与医疗广告认定指南体系**](https://www.nhc.gov.cn) | 健康科普短视频合规创作与前沿智能体 | `Guide` | 必看核心 | — | 涵盖《医务人员互联网健康科普负面行为清单（试行）》、《医疗广告认定指南》及 11 部门医美行业监管指导意见的官方权威合规准则，划定口腔、医美与康养短视频获客的法律生命线。 |
| [**Chatwoot**](https://github.com/chatwoot/chatwoot) | 私域增长与全渠道医患沟通 | `GitHub Repo` | 强烈推荐 | ⭐ 42.1k | 开源全渠道医患沟通与客户支持工作台（Intercom/Zendesk 开源替代），是出海医疗、涉外高端诊所及跨境医美康养机构管理全渠道患者咨询与随访的首选底座。 |
| [**Documenso**](https://github.com/documenso/documenso) | 患者满意度收集与电子知情同意 | `GitHub Repo` | 强烈推荐 | ⭐ 16.2k | 开源电子签名基础设施（DocuSign 开源替代），广泛用于口腔种植/医美有创项目术前风险知情同意书、术前术后案例肖像授权书及远程医疗免责协议的数字化签署存证。 |
| [**Easy!Appointments**](https://github.com/alextselegidis/easyappointments) | 患者预约与专科门诊管理 | `GitHub Repo` | 强烈推荐 | ⭐ 4.58k | 轻量级自托管开源门诊预约 Web 系统，专为中小单体口腔诊所、中医理疗馆与心理/康复工作室打造零 SaaS 订阅费的客户自助预约门户。 |
| [**MoChat**](https://github.com/mochat-cloud/mochat) | 私域增长与全渠道医患沟通 | `GitHub Repo` | 强烈推荐 | ⭐ 2.61k | 轻量高性能的多租户开源企业微信 SCRM 开发框架，帮助多门店专科诊所低成本落地导医分配、老带新裂变追踪与术后周期性复购唤醒。 |
| [**Awell Extensions (Care Orchestration)**](https://github.com/awell-health/awell-extensions) | 术后康复随访自动化与临床路径 | `Workflow` | 强烈推荐 | ⭐ 14 | 专注于医疗临床路径与术后康复编排（Care Flows）的开源集成生态，打通从离院触发、分阶段症状采集、异常指标预警到医助工单分派的自动化闭环。 |
| [**OpenPMS - Dental**](https://github.com/Marysville-Dental-Center/OpenPMS-Dental) | 患者预约与专科门诊管理 | `GitHub Repo` | 强烈推荐 | ⭐ 2 | 源自经典 Open Dental 代码库并全面现代化的免费开源口腔诊所管理系统（PMS），覆盖口腔专科从初诊预约、椅旁电子牙位图到复诊计划的全流程。 |
| [**LiveKit**](https://github.com/livekit/livekit) | 开源远程医疗视频问诊 | `Framework` | 前沿追踪 | ⭐ 22.9k | 高性能开源 WebRTC 实时音视频与多模态语音 AI Agent 基础设施，支撑新一代专科诊所自建高清远程视频问诊室及自动化 AI 语音电话术后回访系统。 |
| [**Duix-Avatar (原 HeyGem.ai)**](https://github.com/duixcom/Duix-Avatar) | 健康科普短视频合规创作与前沿智能体 | `GitHub Repo` | 前沿追踪 | ⭐ 17.0k | 支持全离线私有化部署的开源 AI 数字人与声音克隆工具包，在落实执业医师本人实名授权、院内内容三审与 AI 合成显式标识前提下，大幅降低医生出镜录制标准化术前宣教与术后康复科普短视频的时间成本。 |
| [**LangCare FHIR MCP Server**](https://github.com/langcare/langcare-mcp-fhir) | 健康科普短视频合规创作与前沿智能体 | `MCP Server` | 前沿追踪 | ⭐ 80 | 面向医疗 AI 智能体的企业级开源 FHIR R4 MCP Server，打通电子病历库与术后随访 Agent 之间的标准化语义查询接口。 |
| [**OpenDentist**](https://github.com/clawnify/OpenDentist) | 患者预约与专科门诊管理 | `GitHub Repo` | 前沿追踪 | ⭐ 32 | 云原生 Web 架构的开源口腔门诊运营软件，对标现代商业云牙科套件，提供高颜值的多诊室预约议程与可视化齿科诊疗计划管理。 |
| [**Novu**](https://github.com/novuhq/novu) | 术后康复随访自动化与临床路径 | `GitHub Repo` | 进阶扩展 | ⭐ 40.6k | 开源多渠道通知与患者触达编排基础设施，解决诊所预约变更、术前准备事项与术后康复打卡在短信、邮件、Push 等多通道间的降级重试与防骚扰频控问题。 |
| [**Jitsi Meet**](https://github.com/jitsi/jitsi-meet) | 开源远程医疗视频问诊 | `GitHub Repo` | 进阶扩展 | ⭐ 30.5k | 成熟稳定的开源加密视频会议套件，被众多开源 EHR（如 OpenEMR）与康养平台集成为内嵌式一对一远程视频复诊与多学科居家康复指导工具。 |
| [**WAHA (WhatsApp HTTP API)**](https://github.com/devlikeapro/waha) | 私域增长与全渠道医患沟通 | `Data/API` | 进阶扩展 | ⭐ 8.18k | 自托管开源 WhatsApp HTTP API 网关，常与 n8n 和 Chatwoot 组合，用于东南亚、港澳及涉外专科诊所构建自动化预约确认、术后问候与满意度问卷推送通道。 |
| [**Awesome Healthcare**](https://github.com/kakoni/awesome-healthcare) | 健康科普短视频合规创作与前沿智能体 | `Awesome List` | 进阶扩展 | ⭐ 4.12k | GitHub 最具代表性的开源医疗与数字健康软件精选清单，为民营医院与连锁诊所 CTO 提供从底层临床存储到患者运营工具的全景选型索引。 |
| [**LimeSurvey**](https://github.com/LimeSurvey/LimeSurvey) | 患者满意度收集与电子知情同意 | `GitHub Repo` | 进阶扩展 | ⭐ 3.83k | 企业级开源专业问卷与临床调查管理系统，适用于大型专科医院与慢病康养机构开展严肃临床结局评估、出院患者满意度普查及多中心康复效果跟踪。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 多模态 AI 语音随访医助（基于 LiveKit Agents 等低延迟实时语音框架实现术后 D1/D3 拟人化电话疼痛评估与异常症状自动升级转人工）
- [ ] 视觉大模型居家创面与康复自检（口腔正畸牙套贴合度拍照巡检、植发/医美光电术后红肿恢复期计算机视觉辅助分级预警）
- [ ] FHIR MCP Server 与诊所私域 Agent 深度融合（在严格 RBAC 权限与 PHI 脱敏网关下，让企微医助侧边栏实时调取患者过敏史与疗程节点生成千人千面关怀话术）
- [ ] 医疗健康科普 AIGC 合成标识与院内三审自动化合规网关（自动拦截医疗广告极限词、变相导流话术及未备案医务人员数字人视频发布）
- [ ] 可穿戴设备与慢病康养居家连续监测闭环（CGM 动态血糖、智能血压/睡眠指环数据通过 Apple HealthKit / FHIR Observation 自动触发康养管家干预工单）
- [ ] 标准化患者报告结局（PROMs，如 ICHOM 国际标准量表）与大众点评/美团口碑声誉管理的数据驱动联动体系

</details>

<a id="cat-11-hipaa-medical-privacy"></a>

### 11. 医疗隐私脱敏 (HIPAA/伦理合规)、DICOM 匿名化与安全部署（20 条）

> 全面覆盖医疗数据进入 AI 训练与推理前强制要求的隐私脱敏与安全合规技术栈：涵盖临床自由文本与 HL7 FHIR 结构化病历去隐私（Presidio、Philter、Stanford-Penn-MIDRC）、DICOM 影像元数据清洗与像素烧录文字擦除（pydicom/deid、dicompixelanon、Karnak、CTP）、跨院联邦学习与隐私计算（Flower、NVIDIA FLARE、MedPerf）以及医院纯内网（Air-Gapped）离线合规推理架构。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/11-hipaa-medical-privacy.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Microsoft Presidio**](https://github.com/data-privacy-stack/presidio) | 临床文本与 EHR 隐私脱敏 | `Framework` | 必看核心 | ⭐ 12.9k | 微软开源的企业级上下文感知 PII/PHI 数据保护与去标识化 SDK，结合正则表达式、校验和、上下文词典与 SpaCy/Transformer 命名实体识别实现可插拔脱敏。 |
| [**Flower Federated AI Framework**](https://github.com/flwrlabs/flower) | 医疗联邦学习与隐私计算 | `Framework` | 必看核心 | ⭐ 7.25k | 全球社区最活跃的框架无关联邦学习与跨机构协同 AI 框架，让多家医院在严守“原始病历与影像绝不出院”红线的前提下联合训练高泛化性医疗模型。 |
| [**NVIDIA FLARE (NVFlare)**](https://github.com/NVIDIA/NVFlare) | 医疗联邦学习与隐私计算 | `Framework` | 必看核心 | ⭐ 1.03k | 英伟达开源的企业级联邦学习应用运行时 SDK，专为跨医院医学影像分割、基因组学与新药研发设计，已在多项跨国多中心肿瘤与胸部 CT 临床研究中经过大规模验证。 |
| [**Microsoft Tools for Health Data Anonymization**](https://github.com/microsoft/Tools-for-Health-Data-Anonymization) | 临床文本与 EHR 隐私脱敏 | `GitHub Repo` | 必看核心 | ⭐ 317 | 微软医疗团队开源的标准化健康数据匿名化引擎，同时支持 HL7 FHIR（R4/STU3）结构化临床记录与 DICOM 医学影像元数据批处理脱敏。 |
| [**Pydicom deid**](https://github.com/pydicom/deid) | DICOM 影像匿名化与像素擦除 | `GitHub Repo` | 必看核心 | ⭐ 184 | Python 医学影像生态核心组织 pydicom 官方维护的 DICOM 匿名化库，支持声明式 Recipe 脱敏配方以及烧录进图像像素矩阵的患者隐私（Burned-in PHI）筛查与遮罩。 |
| [**UCSF Philter (philter-ucsf)**](https://github.com/BCHSI/philter-ucsf) | 临床文本与 EHR 隐私脱敏 | `GitHub Repo` | 必看核心 | ⭐ 165 | 加州大学旧金山分校开源的临床自由文本去隐私命令行引擎，采用医学安全术语白名单、高危黑名单、词性标注（POS）与正则矩阵协同过滤患者隐私信息。 |
| [**MONAI Deploy App SDK**](https://github.com/Project-MONAI/monai-deploy-app-sdk) | 医院纯内网离线推理与合规架构 | `Framework` | 必看核心 | ⭐ 147 | 医疗 AI 临床落地标准框架 MONAI 的核心部署 SDK，用于把医学影像与多模态临床推理模型打包为标准化的 MONAI Application Package（MAP）离线容器。 |
| [**Stanford-Penn-MIDRC Deidentifier**](https://github.com/MIDRC/Stanford_Penn_MIDRC_Deidentifier) | 临床文本与 EHR 隐私脱敏 | `GitHub Repo` | 必看核心 | ⭐ 110 | 斯坦福大学 AIMI 中心与宾夕法尼亚大学医学院联合为 MIDRC 打造的放射学报告与临床文本自动脱敏流水线，结合深度学习实体检测与 Hide-in-Plain-Sight 伪装替换策略。 |
| [**HHS Official Guidance on HIPAA De-identification (Safe Harbor & Expert Determination)**](https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html) | 医院纯内网离线推理与合规架构 | `Guide` | 必看核心 | — | 美国卫生与公众服务部民权办公室（OCR）发布的 HIPAA 隐私规则受保护健康信息（PHI）去标识化官方权威指南，明确界定了医疗数据豁免隐私监管的两大法定合规路径。 |
| [**LiteLLM AI Gateway (with Presidio Guardrails)**](https://github.com/BerriAI/litellm) | 医院纯内网离线推理与合规架构 | `Platform` | 强烈推荐 | ⭐ 66.3k | 开源企业级大模型统一代理网关，支持统一路由本地离线推理引擎（vLLM、Ollama）与专属合规端点，并在请求转发前自动调用 Presidio 实时掩码拦截临床 Prompt 中的患者隐私。 |
| [**RSNA Clinical Trial Processor (CTP)**](https://github.com/johnperry/CTP) | DICOM 影像匿名化与像素擦除 | `Platform` | 强烈推荐 | ⭐ 73 | 北美放射学会（RSNA）主导研发的工业级临床试验医学影像处理与匿名化管道系统，提供从院内 PACS 接收、深度私有标签清洗、像素遮罩到多中心汇总的全闭环能力。 |
| [**Karnak DICOM De-identification Gateway**](https://github.com/nroduit/karnak) | DICOM 影像匿名化与像素擦除 | `Platform` | 强烈推荐 | ⭐ 57 | 由 OsiriX 基金会支持的企业级开源 DICOM 路由与去标识化安全网关，严格遵循 DICOM PS3.15 标准保密配置文件实现自动化院内影像脱敏出库。 |
| [**MONAI Deploy Informatics Gateway**](https://github.com/Project-MONAI/monai-deploy-informatics-gateway) | 医院纯内网离线推理与合规架构 | `Platform` | 强烈推荐 | ⭐ 31 | MONAI 临床部署生态的院内医疗信息网关，负责从医院 PACS/VNA 与 EHR 安全摄取 DICOM 及 FHIR 数据流、触发内网离线推理工作流并将诊断结果回写临床终端。 |
| [**SMI dicompixelanon**](https://github.com/SMI/dicompixelanon) | DICOM 影像匿名化与像素擦除 | `GitHub Repo` | 强烈推荐 | ⭐ 14 | 苏格兰医学影像中心开源的 DICOM 像素级隐私擦除与审计套件，融合 DICOM Overlay 图层剥离、深度学习/Tesseract OCR 文字框检测与可视化质量复核。 |
| [**Stanford Deidentifier Base (Hugging Face Model)**](https://huggingface.co/StanfordAIMI/stanford-deidentifier-base) | 临床文本与 EHR 隐私脱敏 | `Data/API` | 强烈推荐 | — | 由斯坦福 AIMI 开源在 Hugging Face 上的临床文本 PHI 序列标注权重模型，基于 PubMedBERT 针对患者姓名、医疗机构、日期、ID 与联系方式等精细类别微调。 |
| [**MLCommons MedPerf**](https://github.com/mlcommons/medperf) | 医疗联邦学习与隐私计算 | `Paper/Benchmark` | 前沿追踪 | ⭐ 175 | 由国际权威基准组织 MLCommons 打造的医疗 AI 联邦评测与临床验证开源平台，通过将加密容器化模型安全分发至各医院防火墙内执行本地基准测试并仅汇总统计指标。 |
| [**PyTorch Opacus**](https://github.com/meta-pytorch/opacus) | 医疗联邦学习与隐私计算 | `Framework` | 进阶扩展 | ⭐ 1.98k | PyTorch 官方生态的高性能差分隐私（Differential Privacy）深度学习训练库，常与医疗联邦学习或院内临床大模型微调结合，防止攻击者从模型权重逆向推断特定罕见病患者身份。 |
| [**OpenFL (Open Federated Learning)**](https://github.com/securefederatedai/openfederatedlearning) | 医疗联邦学习与隐私计算 | `Framework` | 进阶扩展 | ⭐ 845 | 最初由 Intel 联合宾夕法尼亚大学医学院共同研发并捐献至 Linux 基金会的跨机构联邦学习框架，专门针对多中心医学影像协同建模的严苛安全隔离需求打造。 |
| [**Kitware dicom-anonymizer**](https://github.com/KitwareMedical/dicom-anonymizer) | DICOM 影像匿名化与像素擦除 | `GitHub Repo` | 进阶扩展 | ⭐ 147 | 轻量级纯 Python 命令行与 API 医学影像头信息脱敏工具，适合直接嵌入深度学习医学图像预处理脚本中批量剥离符合 DICOM 标准保密规范的敏感元数据。 |
| [**PhysioNet De-Identification Software Package (deid)**](https://physionet.org/content/deid/1.1/) | 临床文本与 EHR 隐私脱敏 | `Paper/Benchmark` | 进阶扩展 | — | MIT 计算生理学实验室为构建全球最著名的重症监护开源数据库 MIMIC 而研发的经典临床记录脱敏软件包与权威公开评测基准数据集。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 头颈部 3D 医学影像无损去面部化 (Deep Defacing)：利用生成式解剖替代表面擦除，在防止 CT/MRI 三维重建还原患者相貌的同时保留颅脑配准精度。
- [ ] 机密计算 GPU (Confidential Computing TEE) 医疗推理：依托硬件级显存加密，实现医院不暴露明文 PHI、算法厂商不暴露核心权重的双向零信任部署。
- [ ] 差分隐私约束下的多模态合成医疗数据 (DP-Synthetic EHR & DICOM)：以具备数学隐私上界保证的合成患者队列替代高风险的个体病历脱敏外发。
- [ ] 数字病理全切片 (WSI) 玻片宏图像与问诊声纹脱敏：针对玻片边缘手写条码残留、基因组罕见位点及医患对话语音生物特征的跨模态自动化清洗。
- [ ] 端侧轻量级临床脱敏专用小模型 (1B-3B SLM) 与医疗 Agent 专用 HIPAA 脱敏 MCP Server 中间件生态。
- [ ] 临床大模型记忆反演红队测试与机器遗忘 (Machine Unlearning)：防范微调后的医疗 LLM 被诱导还原罕见病患者隐私，满足 FDA 与欧盟 AI 法案审计要求。

</details>

<a id="cat-12-healthtech-monetization-awesome"></a>

### 12. 医疗大健康 AI 商业变现路径与开源医疗科技合集（10 条）

> 系统梳理 GitHub 高星医疗健康、生物信息学、AI 药物研发开源合集及 PhysioNet MIMIC 公共重症数据库生态，深度拆解临床科研实训工具、专科诊所 FHIR 数字化代建与药企循证文献/管线情报订阅三大低合规门槛、高毛利商业变现路径。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/12-healthtech-monetization-awesome.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Awesome Bioinformatics**](https://github.com/danielecook/Awesome-Bioinformatics) | 医疗与生信开源全景合集 | `Awesome List` | 必看核心 | ⭐ 4.41k | 社区驱动的高星生物信息学开源工具库、测序数据处理软件与工作流引擎全景导航。 |
| [**PhysioNet MIMIC-IV Database**](https://physionet.org/content/mimic-iv/) | MIMIC 重症生态与临床科研变现 | `Data/API` | 必看核心 | — | MIT 计算生理学实验室与 BIDMC 联合发布的全球最权威开源重症与急诊临床脱敏电子病历数据库。 |
| [**Awesome Healthcare AI**](https://github.com/medtorch/awesome-healthcare-ai) | 医疗与生信开源全景合集 | `Awesome List` | 强烈推荐 | ⭐ 365 | 精选医疗人工智能机器学习算法、临床预测基准与开源医学多模态数据集索引。 |
| [**Awesome Drug Discovery**](https://github.com/yboulaamane/awesome-drug-discovery) | 医疗与生信开源全景合集 | `Awesome List` | 强烈推荐 | ⭐ 164 | 聚焦计算机辅助药物设计（CADD）、分子建模、化合物数据库与深度学习制药的精选资源合集。 |
| [**ClinicalTrials.gov REST API v2**](https://clinicaltrials.gov/api/v2) | 药企文献情报与 AI 生物医药工具链 | `Data/API` | 强烈推荐 | — | 美国国立医学图书馆官方开放的全球临床试验注册库现代化 RESTful 数据接口。 |
| [**Medical MCP**](https://github.com/JamesANZ/medical-mcp) | 药企文献情报与 AI 生物医药工具链 | `MCP Server` | 前沿追踪 | ⭐ 127 | 聚合 PubMed、FDA、WHO、RxNorm 与临床试验注册库的多源权威医学检索与循证评级 MCP 服务器。 |
| [**Awesome Medical MCP Servers**](https://github.com/sunanhe/awesome-medical-mcp-servers) | 医疗与生信开源全景合集 | `Awesome List` | 前沿追踪 | ⭐ 70 | 医疗与生命科学领域 Model Context Protocol（MCP）服务器全景目录。 |
| [**Fasten Health On-Prem**](https://github.com/fastenhealth/fasten-onprem) | 诊所数字化代建与开源医疗底座 | `GitHub Repo` | 进阶扩展 | ⭐ 2.79k | 开源自托管个人与家庭终身健康档案（PHR）聚合管理平台。 |
| [**Awesome Drug Discovery Knowledge Graphs**](https://github.com/AstraZeneca/awesome-drug-discovery-knowledge-graphs) | 医疗与生信开源全景合集 | `Awesome List` | 进阶扩展 | ⭐ 281 | 阿斯利康开源的药物研发知识图谱专项合集，覆盖靶点优先级排序、老药新用与毒性预测。 |
| [**OHDSI MIMIC-IV to OMOP ETL**](https://github.com/OHDSI/MIMIC) | MIMIC 重症生态与临床科研变现 | `Workflow` | 进阶扩展 | ⭐ 101 | OHDSI 官方开源的 ETL 转换工作流，用于将 MIMIC-IV 临床数据库映射至 OMOP 通用数据模型。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] FHIR-Native 无头电子病历（Headless EHR）与门诊 AI 语音病历自动录入（AI Scribes）的一体化私有代建潮
- [ ] 基于 BioMCP 等标准协议的多源生物医学权威库（PubMed + ClinicalTrials.gov + openFDA）强制证据溯源 Agent 工作台
- [ ] MIMIC-IV 多模态扩展生态（临床文本 Note + 胸片 CXR + 波形）与 OHDSI OMOP 跨中心联邦真实世界研究（RWE）自动化流水线
- [ ] 面向院内专病库不出域合规要求的边缘侧轻量医学大模型与自动化 PHI/DICOM 隐私脱敏网关
- [ ] 生信与计算制药开源工具链（Nextflow / Scanpy / DeepChem）面向湿实验课题组的低代码云端算力工作台 SaaS 化
- [ ] 消费医疗（口腔、医美、康复连锁）“开源 ERP+HIS 内核（Frappe Health）+ 术后随访复购 Agent”的按效分成模式

</details>

## 🗓️ 未来更新留空区与定时自动更新机制

### 1. 预留重点扩充槽位（Reserved Slots）

| 槽位编号 | 所属分类 | 预留主题 | 状态 | 备注 |
| :--- | :--- | :--- | :-: | :--- |
| `MED-01` | `biostatistics-survival-sci` | 临床公共数据库（CHARLS / UK Biobank / SEER）标准化数据清洗脚本集 | 🟡 待补充 | 预留高分临床回顾性研究常用数据库入门指南 |
| `MED-02` | `fda-nmpa-pharmacovigilance` | AI 医疗器械软件（SaMD）国内外注册分类与审评要点汇编 | 🟡 待补充 | 整理 FDA AI/ML SaMD 与国内三类软件注册公开指南 |

当前待审核自动发现候选数：**0** 条（详见 [BACKLOG.md](BACKLOG.md) 与 `data/pending_inbox.json`）。

### 2. GitHub Actions 定时自动更新流水线

本仓库内置完整的自动化巡检与文档重渲染管线，无需人工手动维护数据：

1. **定时触发**：`.github/workflows/scheduled-update.yml` 每周一 `02:00 UTC`（北京时间 `10:00`）自动运行，也可在 GitHub Actions 页面一键点击 **Run workflow** 手动触发。
2. **元数据保鲜**：`scripts/scheduled_update.py` 通过 GitHub GraphQL API 批量刷新 `data/catalog.json` 中全部开源仓库的最新 Stars、Forks、最近推送日期与归档状态。
3. **增量趋势发现**：按 `data/watch_queries.json` 中的关键词检索新晋高星项目，自动去重后写入 `data/pending_inbox.json` 留空候选池，绝不破坏已精选主表结构。
4. **文档与可视化同步**：自动调用 `scripts/render_docs.py` 重新渲染 `README.md`、`INDEX.md`、`BACKLOG.md`、`categories/*.md` 与 `docs/` 数据，并触发 GitHub Pages 自动部署。

```bash
# 本地一键重渲染全部 Markdown 文档与可视化门户数据
python scripts/render_docs.py
```

## 📄 License

本项目采用 [MIT License](LICENSE) 开源，欢迎 Star、Fork 或通过 [Issue 表单](.github/ISSUE_TEMPLATE/submit-resource.yml) 提交优质新资源。
