# 01. 医学文献检索 (PubMed/Cochrane)、循证医学与系统综述 AI

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=medical-literature-evidence) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦临床医生与循证医学团队开展系统综述（Systematic Review）及 Meta 分析的全链路开源基础设施、官方文献检索 API/MCP、主动学习筛选平台与 PRISMA/Cochrane 合规统计工具链。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **65,624** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、跨行业信息差：通用 RAG 与临床循证合成的方法学鸿沟
多数通用 AI 开发者误将“医学文献综述”等同于抓取摘要做大模型总结，但临床医生撰写 Meta 分析及药企医学事务部出具证据报告时，必须严守 **Cochrane 方法学与 PRISMA 2020 国际规范**。其核心壁垒不在于文本生成，而在于**零漏检的高敏布尔检索（MeSH 主题词与自由词跨库转译）、双人独立盲筛与冲突仲裁（Kappa 一致性检验）、临床试验注册库（ClinicalTrials.gov）防发表偏倚核查，以及每个效应量（OR/RR/HR）可精确溯源至原文图表的零幻觉审计链**。在数据源层，工程师常死磕限流且仅含摘要的 PubMed E-utilities，却忽略了无需 API Key 即可免费批量拉取数百万篇 JATS XML 结构化全文、预印本与生物实体标注的 **Europe PMC RESTful API**。

### 二、技术选型：确定性检索 + 主动学习初筛 + R 统计内核
工业级管线切忌用大模型直接遍历数万篇题录（成本高且召回率不可控），成熟架构普遍采用**三层混合范式**：
1. **检索与去重层**：用 **BioMCP / Entrez / Europe PMC** 拉取题录，结合 `litsearchr` 共现网络扩增检索词、借 `SR-Accelerator Polyglot` 完成跨库语法转译与高敏去重。
2. **人机协同筛选层**：用 **ASReview** 主动学习动态重排优先级，在保障 95%+ 召回率下削减 80%~90% 盲筛工作量；全文复筛借鉴 **TrialGPT** 逐条纳排标准证据推理，或在 **Rayyan / Covidence** 完成双盲留痕。
3. **统计与出图层**：严禁大模型心算统计量，必须将结构化数据交由 R **`metafor`** 计算效应量与异质性（$I^2$），再调用 **`PRISMA2020`** 与 **`robvis`** 渲染顶刊级流程图与 RoB 2 偏倚交通灯图。

### 三、商业变现与合规避坑
纯 ToC 论文辅助客单价有限，高毛利变现集中于 **ToB 药企/CRO 活体系统综述（Living Systematic Reviews）、医疗器械欧盟 MDR 临床评价报告（CER）自动化及医保准入卫生技术评估（HTA）SaaS**。合规三大红线：① 投稿顶刊须在筛选前完成 **PROSPERO** 预注册，并如实披露 AI 工具版本、停止准则与人工复核比例；② 严禁无商业 TDM 授权批量抓取付费墙 PDF 喂给公有云 API；③ 未发表临床课题涉密，医院内网优先部署 ASReview 与本地模型栈。

## ⚡ 实操落地路线

1. 步骤 1：界定结构化临床问题（PICO/PECO），查阅 PROSPERO 排除重复选题并完成研究方案（Protocol）前瞻性预注册。
2. 步骤 2：基于种子文献使用 litsearchr 挖掘高权重检索词，并通过 SR-Accelerator Polyglot 将 PubMed MeSH 布尔检索式精准转译适配 Cochrane、Embase 等多库语法。
3. 步骤 3：调用 NCBI Entrez API、Europe PMC REST API、ClinicalTrials.gov API v2（或通过 BioMCP 智能体网关）批量拉取多源题录与在研试验，执行高敏去重。
4. 步骤 4：在 ASReview LAB 中利用主动学习对海量题录做智能优先级初筛，或导入 Rayyan / Covidence 开展符合 Cochrane 规范的双人独立盲筛与第三方冲突仲裁。
5. 步骤 5：获取入选文献全文（结合 Europe PMC XML 与 metapub FindIt），提取基线与结局指标数据，参照 TrialGPT 逐条核验范式与 RobotReviewer 辅助完成 RoB 2 偏倚风险评价。
6. 步骤 6：使用 R 语言 metafor 拟合固定/随机效应模型、检验异质性与发表偏倚，调用 PRISMA2020 与 robvis 生成出版级流程图和偏倚交通灯图，并按 GRADE 体系输出证据分级表。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["1. 临床 PICO 界定与方案预注册 (PROSPERO / Cochrane Handbook)"] --> B["2. 检索词挖掘与跨库语法转译 (litsearchr / SR-Accelerator Polyglot)"]
    B --> C1["PubMed / MEDLINE (NCBI Entrez API / metapub)"]
    B --> C2["开放获取全文与预印本 (Europe PMC API / europepmc)"]
    B --> C3["在研试验与灰色文献 (ClinicalTrials.gov API v2 / BioMCP)"]
    C1 --> D["3. 多源题录合并与高敏去重 (SR-Accelerator Deduplicator / revtools)"]
    C2 --> D
    C3 --> D
    D --> E["4. 主动学习重排与双人独立盲筛 (ASReview LAB / Rayyan / Covidence)"]
    E --> F["5. 全文 PICO 提取与偏倚风险评估 (TrialGPT / RobotReviewer / Cochrane RoB 2)"]
    F --> G1["定量效应合成与异质性检验 (R metafor)"]
    F --> G2["出版级合规图表渲染 (PRISMA2020 / robvis)"]
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**ASReview LAB**](https://github.com/asreview/asreview) | AI 文献筛选与协同综述平台 | `GitHub Repo` | 必看核心 | ⭐ 1.11k<br><sub>2026-12-21</sub> | 荷兰乌得勒支大学研发的开源机器学习文献筛选神器，根据审稿人的实时纳排标注动态重排剩余数万篇文献优先级，在确保 95% 以上高召回率的同时节省高达 80%~95% 的标题摘要盲筛时间。<br><sub>💡 采用人机协同主动学习（Active Learning）机制，支持 TF-IDF、SBERT、BioBERT 等特征提取与多种分类器切换；纯本地运行保障未发表临床课题绝对隐私，内置 Simu…</sub> | `执行 pip install asreview 后运行 asreview lab，即可在本地浏览器启动可视化文献导入（RIS/CSV）与智…` |
| 2 | [**BioMCP**](https://github.com/genomoncology/biomcp) | 生物医学 MCP Server 与 Agent Skills | `MCP Server` | 必看核心 | ⭐ 712<br><sub>2026-12-26</sub> | 开源生物医学领域标杆级 Model Context Protocol（MCP）服务器，使 AI 智能体无需编写胶水代码即可跨库执行精准的循证医学文献检索、临床试验筛选与生物医学实体核验。<br><sub>💡 单一 MCP 服务端统一打通 PubMed/PubTator3 生物实体文献检索、ClinicalTrials.gov 试验匹配、ClinVar 变异解读与 openFDA 药物不良反应库…</sub> | `使用 uvx biomcp-python 或 pip install biomcp-python 安装，并在 Claude Desktop…` |
| 3 | [**metafor**](https://github.com/wviechtb/metafor) | PRISMA 流程图、偏倚评估与 Meta 统计 | `Framework` | 必看核心 | ⭐ 329<br><sub>2026-12-21</sub> | 全球医学统计学与循证医学界公认最权威、算法验证最严密的开源 R 语言 Meta 分析核心引擎，也是现代 AI 循证系统替代大模型算术幻觉、执行精确统计合成的标准计算底座。<br><sub>💡 覆盖医学研究几乎全部效应量计算（escalc：OR/RR/RD/SMD/HR/灵敏度特异度），支持固定/随机/混合效应模型、Meta 回归、多层多变量模型、累积 Meta 分析及漏斗图/E…</sub> | `在 R 环境中执行 install.packages("metafor")，使用 escalc() 计算效应量并传入 rma() / rm…` |
| 4 | [**PRISMA2020 Flow Diagram Generator**](https://github.com/prisma-flowdiagram/PRISMA2020) | PRISMA 流程图、偏倚评估与 Meta 统计 | `GitHub Repo` | 必看核心 | ⭐ 316<br><sub>2026-09-05</sub> | 循证医学界生成 PRISMA 2020 标准文献筛选流程图的官方级开源 R 包与在线 Shiny 应用，彻底告别手工使用 Word/Visio 排版错位与格式不符顶刊规范的难题。<br><sub>💡 由 PRISMA 2020 声明核心作者团队联合研发，严格贴合最新数据库/注册库/其他途径双轨流转模板；既支持免编程在线 Shiny 生成矢量 PDF/SVG，也支持导出带悬停提示与超链接…</sub> | `在线直接使用 https://estech.shinyapps.io/prisma_flowdiagram/ 填入各阶段文献数量，或在 R…` |
| 5 | [**Cochrane Handbook for Systematic Reviews of Interventions**](https://www.cochrane.org/handbook) | 循证方法学规范、注册库与前沿基准 | `Guide` | 必看核心 | —<br><sub>v6.5 持续更新官方指南</sub> | 国际 Cochrane 协作网编撰的循证医学系统综述最高方法学宪章，定义了全球临床实践指南与高质量 Meta 分析在证据检索、质量评价与定量合成上的底层行业标准。<br><sub>💡 系统阐述干预措施与诊断试验系统综述的全流程金标准：从界定临床 PICO、多库检索策略构建、RoB 2 偏倚风险评价、统计异质性处理到结合 GRADE 方法进行证据确定性分级。</sub> | `在线免费查阅最新版官方数字手册，作为设计临床系统综述方案、制定 AI 辅助筛选质控 SOP 与撰写论文方法学部分的权威准绳。` |
| 6 | [**Europe PMC RESTful Web Service**](https://europepmc.org/RestfulWebService) | 医学文献数据源与官方检索 API | `Data/API` | 必看核心 | —<br><sub>官方长期维护 (Active)</sub> | 欧洲生物信息学研究所（EMBL-EBI）运营的生命科学文献与全文检索 API，突破了 PubMed 仅返回摘要的限制，是临床系统综述进行全文数据挖掘与预印本追踪的高性价比核心接口。<br><sub>💡 无需申请 API Key 即可免费调用；除同步全部 PubMed 记录外，独享数百万篇开放获取 JATS XML 结构化全文、预印本（medRxiv/bioRxiv）、被引网络及 SciL…</sub> | `通过 REST/SOAP 访问 https://www.ebi.ac.uk/europepmc/webservices/rest/sear…` |
| 7 | [**NCBI Entrez E-utilities (PubMed Official API)**](https://www.ncbi.nlm.nih.gov/books/NBK25499/) | 医学文献数据源与官方检索 API | `Data/API` | 必看核心 | —<br><sub>官方长期维护 (Active)</sub> | 美国国家生物技术信息中心（NCBI）官方提供的底层编程接口体系，是构建所有 PubMed/MEDLINE 自动化文献检索、MeSH 主题词解析与引文追踪管线的权威数据源基座。<br><sub>💡 覆盖 PubMed、PMC、MeSH、ClinVar 等 38+ 核心生物医学数据库；提供 ESearch、EFetch、ESummary、ELink 等原子接口，配置免费 API Key…</sub> | `通过 HTTPS 直接调用 https://eutils.ncbi.nlm.nih.gov/entrez/eutils/ 端点，建议携带…` |
| 8 | [**PROSPERO**](https://www.crd.york.ac.uk/prospero/) | 循证方法学规范、注册库与前沿基准 | `Platform` | 必看核心 | —<br><sub>国际循证注册基础设施 (Active)</sub> | 英国约克大学维护的国际系统综述前瞻性注册平台，是临床医生发表高质量系统综述与 Meta 分析不可跳过的合规预注册基础设施。<br><sub>💡 全球健康与临床相关系统综述方案的权威公开预注册数据库；锁定初始 PICO 问题、检索策略与主要结局指标，既能帮助研究者排查选题撞车，也是顶级医学期刊审稿核查选择性报告偏倚的硬指标。</sub> | `在正式启动数据提取前登录官网免费提交综述研究方案（Protocol），获取唯一 CRD 注册号并写入论文摘要与方法学章节。` |
| 9 | [**Rayyan**](https://rayyan.ai) | AI 文献筛选与协同综述平台 | `Platform` | 必看核心 | —<br><sub>商业与学术免费版并行 (Active)</sub> | 全球超百万临床医生与医学研究生使用的在线系统综述协同筛选平台，凭借极致的键盘快捷键交互、严谨的双盲冲突解决留痕与 AI 辅助排序成为临床初筛阶段的事实通用工具。<br><sub>💡 行业标杆级一键盲筛开关（Blind On/Off）完美契合 Cochrane 双人独立筛选与第三方冲突仲裁要求；支持智能去重、PICO 纳排关键词高亮、移动端离线刷文献与机器学习相关性五星…</sub> | `访问 https://rayyan.ai 注册创建综述项目，上传 PubMed/Embase 导出的 RIS、NBIB 或 EndNote…` |
| 10 | [**pubmed-mcp-server**](https://github.com/cyanheads/pubmed-mcp-server) | 生物医学 MCP Server 与 Agent Skills | `MCP Server` | 强烈推荐 | ⭐ 180<br><sub>2026-12-29</sub> | 专注于医学文献深潜与系统检索的 TypeScript MCP 服务端，帮助科研智能体规范化生成 PubMed 布尔检索式、批量获取文献摘要与 PMC 开放获取全文并验证 PMID 引文真实性。<br><sub>💡 原生封装 NCBI E-utilities 与 PubMed Central 全文抓取能力，内置 MeSH 医学主题词表查询、高级布尔检索语法构造、引文格式化导出及自动速率限制重试机制。</sub> | `通过 npx @cyanheads/pubmed-mcp-server 启动并配置 NCBI_API_KEY 环境变量以解锁高并发检索配额。` |
| 11 | [**metapub**](https://github.com/metapub/metapub) | 医学文献数据源与官方检索 API | `GitHub Repo` | 强烈推荐 | ⭐ 161<br><sub>2026-09-28</sub> | Python 生态深受欢迎的医学文献元数据拉取与全文寻址工具库，大幅简化了从 PubMed 批量抓取题录、清洗期刊信息与构建本地医学文献知识库的工程复杂度。<br><sub>💡 对 NCBI E-utilities 做了高度工程化封装与本地 SQLite 缓存，支持 PMID/DOI/CrossRef 互转、MedGen/ClinVar 联动查询，内置 FindI…</sub> | `执行 pip install metapub，在 Python 中通过 from metapub import PubMedFetcher…` |
| 12 | [**robvis (Risk-Of-Bias VISualization)**](https://github.com/mcguinlu/robvis) | PRISMA 流程图、偏倚评估与 Meta 统计 | `GitHub Repo` | 强烈推荐 | ⭐ 83<br><sub>2026-09-02</sub> | 临床系统综述与 Meta 分析绘制文献偏倚风险评估图的事实标准开源工具，能够将枯燥的质量评价表格快速转化为符合 BMJ、Lancet 等期刊出版规范的矢量可视化图表。<br><sub>💡 原生内置 Cochrane RoB 2（随机对照试验）、ROBINS-I（非随机干预研究）、ROBINS-E 与 QUADAS-2（诊断准确性试验）标准配色与域模板，一键渲染顶刊审美级红黄…</sub> | `在 R 中执行 install.packages("robvis") 调用 rob_summary() 与 rob_traffic_lig…` |
| 13 | [**ClinicalTrials.gov REST API v2**](https://clinicaltrials.gov/data-api/api) | 医学文献数据源与官方检索 API | `Data/API` | 强烈推荐 | —<br><sub>v2 正式版 (Active)</sub> | 全球最大临床试验注册库官方 v2 数据接口，临床医生撰写高分 Meta 分析时核查在研试验、挖掘灰色文献以及规避发表偏倚（Publication Bias）的必备官方数据通道。<br><sub>💡 提供全球超 50 万项注册临床试验的方案设计、纳排标准（Eligibility Criteria）、终点指标及未公开发表的阴性试验结果数据，无需密钥即可返回现代化 OpenAPI 3.0…</sub> | `直接请求 GET https://clinicaltrials.gov/api/v2/studies 并按疾病、干预措施、NCT 编号或试…` |
| 14 | [**Covidence**](https://www.covidence.org) | AI 文献筛选与协同综述平台 | `Platform` | 强烈推荐 | —<br><sub>行业标准 SaaS 平台 (Activ…</sub> | 循证医学界标准化的全流程系统综述管理 SaaS 工作台，专为大规模跨机构临床指南制定、药企证据合成及高影响因子期刊投稿的全周期审计留痕而设计。<br><sub>💡 Cochrane 官方指定系统综述生产平台，贯通多库导入去重、双盲初筛、全文 PDF 复筛、自定义数据提取表单、偏倚风险评价及实时更新的 PRISMA 流程图，支持一键导出至 RevMan…</sub> | `通过医学院校/医院机构订阅或官网创建工作区，导入检索题录即可按标准 Cochrane SOP 推进多团队成员权限协同与质量控制。` |
| 15 | [**Systematic Review Accelerator (SR-Accelerator / Polyglot)**](https://sr-accelerator.com/#/polyglot) | AI 文献筛选与协同综述平台 | `Workflow` | 强烈推荐 | —<br><sub>学术公益长期运营 (Active)</sub> | 澳大利亚邦德大学循证医学研究所研发的免费系统综述加速工作流套件，彻底解决了临床医生跨多个医学数据库手工改写 MeSH/Emtree 字段标签与多源题录去重易误删的高频痛点。<br><sub>💡 旗下 Polyglot Search Translator 可自动将 PubMed/MEDLINE 复杂布尔检索语法精准转译为 Cochrane、Embase、Ovid、Scopus 等语…</sub> | `直接在浏览器打开 Web 工作台粘贴 PubMed 检索式或上传题录文件，免费导出跨库检索脚本与去重后 RIS 文件。` |
| 16 | [**Scientific Agent Skills (Literature & PubMed)**](https://github.com/K-Dense-AI/scientific-agent-skills) | 生物医学 MCP Server 与 Agent Skills | `Agent Skill` | 前沿追踪 | ⭐ 62.1k<br><sub>2026-12-28</sub> | 面向生命科学与临床医学研究的开源智能体技能集合，将可复现的系统性文献检索策略、多源数据库 API 调用及学术证据综述规范编码为标准化 Agent Skills。<br><sub>💡 提供开箱即用的模块化 SKILL.md 规范与验证脚本，涵盖 PubMed/Europe PMC/bioRxiv 多库联合文献综述、ClinicalTrials 检索、引文交叉防幻觉核验及…</sub> | `执行 npx skills add K-Dense-AI/scientific-agent-skills 或克隆仓库挂载至 Claude…` |
| 17 | [**TrialGPT**](https://github.com/ncbi-nlp/TrialGPT) | 循证方法学规范、注册库与前沿基准 | `Paper/Benchmark` | 前沿追踪 | ⭐ 190<br><sub>2025-01-24</sub> | 美国 NIH/NCBI 自然语言处理团队开源并发表于 Nature Communications 的临床试验纳排匹配框架，其逐条标准可解释证据核验范式已成为开发 LLM 自动化系统综述全文复筛 Agent 的核心架构参考。<br><sub>💡 提出 TrialGPT-Retrieval（大规模粗排过滤）、TrialGPT-Matching（逐条纳排标准忠实推理与原文证据引用）及 TrialGPT-Ranking（聚合打分排序）三…</sub> | `克隆 GitHub 仓库配置 Python 环境与大模型 API，即可复现零样本临床试验纳排标准逐条匹配、解释生成与候选排序管线。` |
| 18 | [**RobotReviewer**](https://github.com/ijmarshall/robotreviewer) | PRISMA 流程图、偏倚评估与 Meta 统计 | `Framework` | 前沿追踪 | ⭐ 181<br><sub>2022-07-18</sub> | 循证医学自动化领域的奠基性开源机器学习系统，开创了从临床试验 PDF 中自动定位方法学描述句并辅助完成 Cochrane 偏倚风险半自动化评估的工程范式。<br><sub>💡 直接读取临床随机对照试验（RCT）PDF 全文，利用 NLP 模型自动抽取人群、干预、对照、结局（PICO）样本量特征，并按 Cochrane 偏倚域自动判定高/低风险且高亮标注原文证据句。</sub> | `支持通过 Docker 容器化部署本地 Web 服务（docker run robotreviewer），批量上传 RCT 全文 PDF…` |
| 19 | [**litsearchr**](https://github.com/elizagrames/litsearchr) | AI 文献筛选与协同综述平台 | `GitHub Repo` | 进阶扩展 | ⭐ 129<br><sub>2021-04-07</sub> | 基于文本挖掘与网络图论的开源 R 语言检索策略优化包，帮助系统综述团队以可量化、可复现的客观算法替代纯主观拍脑袋凑检索词，有效降低早期检索漏检偏倚。<br><sub>💡 利用快速自动关键词抽取（RAKE）与词语共现网络中心度分析，从初步种子文献中客观挖掘遗漏的高价值同义词与临床术语，自动化组装高敏感度布尔检索串。</sub> | `通过 remotes::install_github("elizagrames/litsearchr") 安装，导入初始探索性检索结果运行…` |
| 20 | [**revtools**](https://github.com/mjwestgate/revtools) | AI 文献筛选与协同综述平台 | `GitHub Repo` | 进阶扩展 | ⭐ 60<br><sub>2026-07-07</sub> | 面向证据合成早期数据清洗与探索性分析的开源 R 工具箱，适合偏好全代码可复现管线的统计学者在本地完成多源题录合并去重与主题聚类鸟瞰。<br><sub>💡 集成多格式题录（.ris/.bib/.ciw）解析、基于字符串距离与模糊匹配的交互式去重，以及融合 LDA 主题模型（Topic Modeling）可视化的本地 Shiny 筛选器。</sub> | `在 R 中执行 install.packages("revtools")，调用 screen_duplicates()、screen_to…` |
| 21 | [**Awesome Evidence Synthesis**](https://github.com/evidencesynthesis-tools/awesome-evidence-synthesis) | 循证方法学规范、注册库与前沿基准 | `Awesome List` | 进阶扩展 | ⭐ 39<br><sub>2026-08-26</sub> | 由国际证据合成黑客松（ESHackathon）社区维护的开源系统综述与 Meta 分析工具全景导航清单，是技术团队盘点细分环节开源替代方案的高价值索引库。<br><sub>💡 按系统综述全生命周期（方案制定、检索词挖掘、多源爬取、去重、机器学习筛选、PDF 表格数据提取、Meta 统计建模、可视化报告）精细分类，持续追踪开源 R/Python 工具链。</sub> | `在线浏览索引目录或结合 GitHub 仓库元数据按需选型组装自定义开源证据合成自动化流水线。` |
| 22 | [**europepmc (rOpenSci R Client)**](https://github.com/ropensci/europepmc) | 医学文献数据源与官方检索 API | `GitHub Repo` | 进阶扩展 | ⭐ 33<br><sub>2024-07-01</sub> | Europe PMC 官方 REST API 的权威 R 语言封装包，使临床流行病学与生物统计团队能够在 RStudio 内完成从多源文献采集、引文滚雪球追踪到统计建模的一体化闭环。<br><sub>💡 通过 rOpenSci 同行评审认证，支持分页批量拉取数万条题录、解析开放获取 JATS XML 全文、提取参考文献及被引关系，与 R 语言 tidyverse 及 Meta 分析工作流无…</sub> | `在 R 环境中执行 install.packages("europepmc")，调用 epmc_search() 与 epmc_ftxt(…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] PRISMA-AI 与 Cochrane 官方人工智能辅助证据合成报告规范（AI 介入透明度、提示词留痕与停止准则行业标准）
- [ ] 面向药企医学事务与指南制定机构的活体系统综述（Living Systematic Reviews, LSR）全天候 Agent 自动监测与增量 Meta 更新管线
- [ ] 多模态视觉大模型（VLM）对临床 RCT 论文复杂三线基线表、森林图及 Kaplan-Meier 生存曲线的高精度数字化重构与溯源校验
- [ ] 基于 MCP 协议打通医院真实世界电子病历（EHR/RWD）与 PubMed/ClinicalTrials 外部循证证据的临床决策闭环系统
- [ ] 欧盟 MDR/IVDR 医疗器械临床评价报告（CER）与医保准入卫生技术评估（HTA）领域的垂直合规 AI 工作台商业化落地
- [ ] 个体患者数据荟萃分析（IPD Meta-Analysis）与多中心隐私计算、联邦学习统计引擎的深度融合

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
