# 03. 医学 SCI 生物统计、生存分析、孟德尔随机化与临床预测模型

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=biostatistics-survival-sci) · [📥 待补充留空区](../BACKLOG.md)

> 面向临床医生 SCI 论文发表、流行病学公共数据库挖掘与转化医学研究的开源工具链全景库，覆盖 Python/R 双栈生存分析（lifelines、scikit-survival、R survival/rms）、一键基线特征表 Table 1（tableone、gtsummary）、NHANES/MIMIC 队列提取、双样本孟德尔随机化（TwoSampleMR、MR-PRESSO、OpenGWAS）、SHAP 可解释临床预测模型与 DCA 决策曲线，以及 TRIPOD+AI 和 STROBE-MR 国际报告规范。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **38,519** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 1. 跨行业信息差与临床科研痛点
临床医生面临强烈的 SCI 发表与基金刚需，却受困于缺自有队列及 SPSS 手工点选不可复现；而算法工程师跨界医疗时，常因违背医学统计审稿铁律被秒拒——如挖掘 NHANES 漏掉复杂抽样权重、Cox 回归未检验等比例风险假定、竞争死亡场景未用 Fine-Gray 模型，或只报 AUC 却缺失校准曲线与临床决策曲线（DCA）。弥合“流行病学严谨推断”与“可解释机器学习”正是核心信息差。

### 2. R + Python 双栈黄金技术选型
- **R 生态（生物统计与发表级排版霸主）**：用 `nhanesA` / `mimic-code` 提取公共队列，`MatchIt` 完成倾向性评分匹配（PSM），`gtsummary` / `tableone` 一键导出三线表 Table 1；依托 `survival`、`survminer` 与 `rms` 绘制 KM 曲线、限制性立方样条（RCS）及列线图，`dcurves` 输出 DCA 净获益；遗传因果推断用 `TwoSampleMR` + `MR-PRESSO` 直连 OpenGWAS。
- **Python 生态（机器学习预后与解释首选）**：以 `tableone` 汇总基线，`lifelines`、`scikit-survival`、`AutoPrognosis` 与 `pycox` 训练生存森林及深度时间-事件模型，再经 `SHAP` 输出蜂群图与单患者瀑布图，破解临床黑盒信任壁垒。

### 3. 商业变现与学术合规避坑
**院内专病库统计一体机、公共数据库分析 SaaS 与合规科研 Agent** 具备高客单价变现空间。避坑红线：严禁论文代写造假；单一“两样本 MR 套路文”已被多本期刊预警拒稿，须升级为“人群真实队列 + 靶点 MR + 外部验证”三角证据链；投稿前必须逐项对齐 **TRIPOD+AI** 与 **STROBE-MR** 国际报告规范，严防数据泄露。

## ⚡ 实操落地路线

1. 步骤 1【队列构建与抽样加权】：使用 nhanesA 或 mimic-code 提取公共数据库/专病队列，严格绘制纳排流程图（Flowchart），对复杂抽样数据配置 survey 加权（svydesign）并采用多重插补处理缺失值。
2. 步骤 2【混杂控制与基线 Table 1】：针对观察性非随机队列使用 MatchIt 执行倾向性评分匹配（PSM）或逆概率加权（IPTW），调用 gtsummary 或 tableone 一键输出含 P 值与标准化均数差（SMD）的发表级 Table 1。
3. 步骤 3【生存分析与非线性效应探索】：使用 R survival + survminer 或 Python lifelines 绘制带风险表的 KM 曲线，拟合单/多因素 Cox 回归并检验 Schoenfeld 残差等比例假定，结合 rms 包限制性立方样条（RCS）揭示连续生物标志物的非线性拐点。
4. 步骤 4【遗传因果三角验证（可选增效）】：基于 IEU OpenGWAS 提取遗传工具变量，通过 TwoSampleMR 与 MR-PRESSO 执行双样本/多变量孟德尔随机化及水平多效性离群校正，与观察性队列结论形成因果三角互证。
5. 步骤 5【机器学习预测与 SHAP 可解释归因】：在严格隔离训练/外部验证集的前提下，使用 scikit-survival 或 AutoPrognosis 2.0 训练非线性预后模型，并利用 SHAP 生成全局特征蜂群图与单患者个体化风险瀑布图。
6. 步骤 6【临床效用评估与顶刊合规交付】：联合评估区分度（时间依赖性 AUC / C-index）、校准度（Calibration Curve）及临床净获益（dcurves DCA 决策曲线），最后逐条核对 TRIPOD+AI 或 STROBE-MR 清单完成可复现代码与论文交付。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Data["1. 队列与遗传数据源"]
        D1["CDC NHANES / MIMIC-IV (人群与重症队列)"]
        D2["IEU OpenGWAS (50,000+ GWAS 汇总数据)"]
    end
    subgraph Prep["2. 队列纳排、加权与基线表"]
        P1["nhanesA / mimic-code (数据提取与复杂抽样加权)"]
        P2["MatchIt (PSM 倾向性评分匹配降混杂)"]
        P3["tableone / gtsummary (一键导出基线 Table 1)"]
    end
    subgraph Model["3. 生存建模、预测与因果推断"]
        M1["R survival / lifelines (KM 曲线与 Cox 回归)"]
        M2["rms (RCS 非线性样条与 Nomogram 列线图)"]
        M3["scikit-survival / AutoPrognosis / pycox (ML 生存预测)"]
        M4["TwoSampleMR + MR-PRESSO (孟德尔随机化与多效性校正)"]
    end
    subgraph Eval["4. 临床解释、净获益与投稿合规"]
        E1["SHAP (全局蜂群图与单患者风险瀑布图)"]
        E2["survminer / dcurves (风险表、校准曲线与 DCA 净获益)"]
        E3["TRIPOD+AI / STROBE-MR (顶刊报告清单合规核查)"]
    end
    D1 --> P1
    P1 --> P2
    P2 --> P3
    P3 --> M1
    P3 --> M2
    P3 --> M3
    D2 --> M4
    M1 --> E2
    M2 --> E2
    M3 --> E1
    E1 --> E2
    M4 --> E3
    E2 --> E3
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**SHAP (SHapley Additive exPlanations)**](https://github.com/shap/shap) | 可解释临床机器学习与自动建模 | `GitHub Repo` | 必看核心 | ⭐ 26.0k<br><sub>2026-12-28</sub> | 基于合作博弈论 Shapley 值的模型可解释性事实标准库，是当前临床机器学习预测模型发高分 SCI 破解“AI 黑盒不可信”审稿质疑的必备核心组件。<br><sub>💡 提供针对 XGBoost/LightGBM/CatBoost/scikit-survival 树模型高速精确计算的 TreeExplainer；支持全局特征重要性蜂群图（Beeswarm）…</sub> | `pip install shap` |
| 2 | [**lifelines**](https://github.com/CamDavidsonPilon/lifelines) | 生存分析与时间-事件建模 | `GitHub Repo` | 必看核心 | ⭐ 2.64k<br><sub>2026-03-07</sub> | Python 生态最主流的纯原生生存分析核心库，专为存在右删失/左删失的临床随访数据设计，支持一行代码拟合 Kaplan-Meier 生存曲线、Log-Rank 组间比较与多因素 Cox 回归。<br><sub>💡 纯 Python 原生实现且 API 极其直观；内置 Kaplan-Meier、Nelson-Aalen、Cox 比例风险回归、时变协变量（Time-varying Cox）、Aalen…</sub> | `pip install lifelines` |
| 3 | [**scikit-survival**](https://github.com/sebp/scikit-survival) | 生存分析与时间-事件建模 | `GitHub Repo` | 必看核心 | ⭐ 1.34k<br><sub>2026-12-28</sub> | 构建于 scikit-learn 之上的机器学习生存分析标杆库，让临床研究者能够在删失随访数据上直接训练高维非线性树模型与正则化预后模型。<br><sub>💡 完整兼容 scikit-learn Pipeline、GridSearchCV 与交叉验证；内置随机生存森林（Random Survival Forests）、梯度提升生存分析、生存 SV…</sub> | `pip install scikit-survival` |
| 4 | [**gtsummary**](https://github.com/ddsjoberg/gtsummary) | 医学论文基线特征表 (Table 1) | `GitHub Repo` | 必看核心 | ⭐ 1.22k<br><sub>2026-11-28</sub> | 新一代 R 语言发表级医学统计制表天花板，打通了从患者基线描述表到单/多因素回归模型结果汇总表并直接导出 Word 三线表的全自动化排版流。<br><sub>💡 提供 tbl_summary()（基线表 Table 1）、tbl_svysummary()（NHANES 复杂抽样加权表）、tbl_regression() 与 tbl_uvregres…</sub> | `install.packages("gtsummary")` |
| 5 | [**TwoSampleMR**](https://github.com/MRCIEU/TwoSampleMR) | 孟德尔随机化与遗传因果推断 | `GitHub Repo` | 必看核心 | ⭐ 568<br><sub>2026-12-25</sub> | 英国布里斯托大学 MRC IEU 团队开发的双样本孟德尔随机化（MR）旗舰 R 包，定义了利用 GWAS 汇总数据推断暴露因素与疾病因果关系的全球标准分析流程。<br><sub>💡 直连 IEU OpenGWAS 云端 API 自动筛选工具变量（SNP）与连锁不平衡去除（LD Clumping）、自动对齐效应等位基因（Harmonisation）；集成逆方差加权（IV…</sub> | `remotes::install_github("MRCIEU/TwoSampleMR")` |
| 6 | [**R survival**](https://github.com/therneau/survival) | 生存分析与时间-事件建模 | `GitHub Repo` | 必看核心 | ⭐ 460<br><sub>2026-12-27</sub> | 由梅奥诊所（Mayo Clinic）生物统计学家 Terry Therneau 维护的 R 语言生存分析基石包，几乎所有医学 R 统计与可视化扩展包均构建于其底层对象之上。<br><sub>💡 R 官方推荐核心包与全球医学顶刊（NEJM/Lancet/JAMA）生存统计金标准；提供 Surv()、survfit()、coxph()、cox.zph() 等比例风险检验、分层/聚类脆…</sub> | `install.packages("survival")` |
| 7 | [**rms (Regression Modeling Strategies)**](https://github.com/harrelfe/rms) | 临床预测模型与决策评估 | `GitHub Repo` | 必看核心 | ⭐ 201<br><sub>2026-12-28</sub> | 范德堡大学生物统计泰斗 Frank Harrell 开发的回归建模策略权威 R 包，涵盖线性、Logistic 及 Cox 回归的非线性样条变换、模型验证、校准评估与列线图生成。<br><sub>💡 临床 SCI 两大高频杀手锏——限制性立方样条（rcs()，用于揭示生物标志物与结局的 U 型/J 型非线性剂量反应关系）与静态临床列线图（nomogram()）；内置 Bootstrap…</sub> | `install.packages("rms")` |
| 8 | [**tableone (Python)**](https://github.com/tompollard/tableone) | 医学论文基线特征表 (Table 1) | `GitHub Repo` | 必看核心 | ⭐ 196<br><sub>2026-02-10</sub> | 由 MIT 重症计算生理实验室团队专为医学与流行病学论文打造的 Python 基线特征汇总包，几行代码即可生成符合 BMJ/JAMA 排版规范的“Table 1”患者队列基线三线表。<br><sub>💡 自动识别连续变量（正态分布输出 Mean±SD，偏态分布输出 Median [IQR]）与分类变量（频数与百分比），自动执行 t 检验/Mann-Whitney U/卡方/Fisher 精…</sub> | `pip install tableone` |
| 9 | [**nhanesA**](https://github.com/cjendres1/nhanes) | 公共临床与流行病学数据库挖掘 | `GitHub Repo` | 必看核心 | ⭐ 82<br><sub>2026-04-17</sub> | 临床医生挖掘美国国家健康与营养调查（NHANES）公共数据库最核心的 R 接口包，实现从数据表检索、XPT 下载到分类字典自动解码的一站式读取。<br><sub>💡 无需手动逐个下载与拼接 SAS (.XPT) 文件；支持在 R 终端按年份周期与五大模块（Demographics、Dietary、Examination、Laboratory、Quest…</sub> | `install.packages("nhanesA")` |
| 10 | [**CDC NHANES Official Data Portal**](https://www.cdc.gov/nchs/nhanes/) | 公共临床与流行病学数据库挖掘 | `Data/API` | 必看核心 | —<br><sub>官方持续更新 (含最新周期数据)</sub> | 美国疾控中心（CDC）国家卫生统计中心官方维护的 NHANES 数据库门户，是全球临床医生在无自有大样本队列条件下发表横断面与前瞻性死亡队列 SCI 论文的第一大公共数据源。<br><sub>💡 完全免费免申请开放下载；涵盖自 1999 年以来每两年一周期的全国代表性复杂分层多阶段抽样人群数据，包含详尽的体格检查、生化/重金属/代谢生物标志物、膳食营养问卷及关联 NDI 国家死亡索…</sub> | `通过官网下载 .XPT 数据集与关联死亡率文件（Linked Mortality Files），或使用 R 包 nhanesA + sur…` |
| 11 | [**TRIPOD+AI Reporting Guideline (BMJ 2024)**](https://doi.org/10.1136/bmj-2023-078378) | 顶刊报告规范与科研 Agent 技能 | `Guide` | 必看核心 | —<br><sub>2024 国际现行标准</sub> | 发表于 BMJ (2024;385:e078378) 的临床诊断与预后预测模型（涵盖传统回归与机器学习/AI 算法）最新国际权威报告指南，已成为医学 SCI 期刊审稿的刚性准入标准。<br><sub>💡 全面取代 2015 版传统 TRIPOD 声明；提供 27 项强制性核查条目，重点规范了样本量计算、缺失数据处理、超参数调优防数据泄露、内部/外部验证策略、概率校准度（Calibratio…</sub> | `投稿临床预测模型（Logistic/Cox/机器学习/深度学习）SCI 论文前，下载官方 27 项 Checklist 作为论文 Supp…` |
| 12 | [**mimic-code**](https://github.com/MIT-LCP/mimic-code) | 公共临床与流行病学数据库挖掘 | `GitHub Repo` | 强烈推荐 | ⭐ 3.46k<br><sub>2026-12-22</sub> | MIT 官方维护的重症监护公共数据库（MIMIC-III、MIMIC-IV、eICU）代码与临床概念提取仓库，是急危重症、心血管与麻醉科医生挖掘重症 EHR 发表高分 SCI 的标准基础设施。<br><sub>💡 内置经全球重症医学专家交叉审校的标准化临床概念衍生脚本（如 Sepsis-3 脓毒症诊断标准、KDIGO 急性肾损伤分级、SOFA/SAPS-II/OASIS 危重评分、血管活性药物剂量换…</sub> | `git clone https://github.com/MIT-LCP/mimic-code.git (配合 Google BigQue…` |
| 13 | [**survminer**](https://github.com/kassambara/survminer) | 生存分析与时间-事件建模 | `GitHub Repo` | 强烈推荐 | ⭐ 577<br><sub>2026-07-30</sub> | 基于 ggplot2 的医学发表级生存分析可视化 R 包，彻底解决原生 R 绘图排版粗糙痛点，是临床 SCI 论文绘制 KM 生存曲线与风险表的标配工具。<br><sub>💡 核心函数 ggsurvplot() 一键输出附带风险人数表（Number at Risk Table）、累计事件表、删失刻度、中位生存期虚线及 Log-Rank P 值的 SCI 期刊级生…</sub> | `install.packages("survminer")` |
| 14 | [**MatchIt**](https://github.com/kosukeimai/MatchIt) | 观察性队列混杂控制与因果推断 | `GitHub Repo` | 强烈推荐 | ⭐ 241<br><sub>2026-10-31</sub> | 观察性临床研究与真实世界数据（RWD）中最权威的倾向性评分匹配（PSM）R 包，用于在非随机化队列中平衡治疗组与对照组的基线混杂因素以模拟随机对照试验。<br><sub>💡 支持最近邻匹配（Nearest Neighbor）、卡尺匹配（Caliper）、最优匹配（Optimal）、完全匹配（Full Matching）及粗化精确匹配（CEM）；与 cobalt…</sub> | `install.packages("MatchIt")` |
| 15 | [**tableone (R)**](https://github.com/kaz-yos/tableone) | 医学论文基线特征表 (Table 1) | `GitHub Repo` | 强烈推荐 | ⭐ 237<br><sub>2026-03-05</sub> | R 语言临床医学科研最经典的基线特征三线表生成包，原生兼容 survey 复杂抽样加权对象与 PSM 匹配后队列的 SMD 均衡性展示。<br><sub>💡 支持 CreateTableOne() 与针对复杂抽样/IPTW 逆概率加权队列的 svyCreateTableOne()（NHANES 分析刚需）；原生输出标准化均数差（SMD），与倾向…</sub> | `install.packages("tableone")` |
| 16 | [**MR-PRESSO**](https://github.com/rondolab/MR-PRESSO) | 孟德尔随机化与遗传因果推断 | `GitHub Repo` | 强烈推荐 | ⭐ 99<br><sub>2023-07-25</sub> | 孟德尔随机化研究中检测与校正“水平多效性（Horizontal Pleiotropy）”的权威 R 包，是几乎所有高分 MR 论文审稿人要求必做的核心敏感性检验工具。<br><sub>💡 源自 Nature Genetics (2018) 高引方法学论文；提供三大核心检验——Global Test（检测是否存在整体水平多效性）、Outlier Test（识别并剔除异常多效性…</sub> | `devtools::install_github("rondolab/MR-PRESSO")` |
| 17 | [**dcurves (Decision Curve Analysis)**](https://github.com/ddsjoberg/dcurves) | 临床预测模型与决策评估 | `GitHub Repo` | 强烈推荐 | ⭐ 44<br><sub>2025-11-15</sub> | 由纪念斯隆-凯特琳癌症中心（MSKCC）生物统计团队开发的临床决策曲线分析（DCA）现代 R 包，用于量化临床预测模型超越纯统计区分度（AUC）的实际临床净获益。<br><sub>💡 同时支持二分类结局（Logistic/ML 预测概率）与时间-事件生存结局（特定随访时间点风险概率）的决策曲线分析；无缝衔接 ggplot2 输出“全部干预 vs 全不干预 vs 预测模型…</sub> | `install.packages("dcurves")` |
| 18 | [**IEU OpenGWAS Database & API**](https://gwas.mrcieu.ac.uk/) | 孟德尔随机化与遗传因果推断 | `Data/API` | 强烈推荐 | —<br><sub>官方持续运营平台</sub> | 全球规模最大、标准化程度最高的开放全基因组关联分析（GWAS）汇总数据基础设施，为双样本孟德尔随机化、药物靶点重定位与遗传共定位分析提供一站式 API 数据底座。<br><sub>💡 收录来自 UK Biobank、FinnGen、GWAS Catalog、eQTLGen 及蛋白组 pQTL 等 50,000+ 套标准化 GWAS VCF 汇总统计数据集；提供 REST…</sub> | `注册获取 OpenGWAS JWT Token 后，通过 R 包 ieugwasr 或 https://api.opengwas.io/a…` |
| 19 | [**STROBE-MR Reporting Guideline (JAMA 2021)**](https://doi.org/10.1001/jama.2021.18236) | 顶刊报告规范与科研 Agent 技能 | `Guide` | 强烈推荐 | —<br><sub>国际现行标准</sub> | 发表于 JAMA (2021;326(16):1614-1621) 的孟德尔随机化流行病学研究国际报告规范，是区分严谨遗传因果研究与低质套路论文的核心审稿标尺。<br><sub>💡 围绕孟德尔随机化三大核心假定（关联性、独立性、排他性）制定 20 项报告清单；明确要求披露 GWAS 样本重叠率（Sample Overlap）、F 统计量弱工具变量检验、连锁不平衡阈值、…</sub> | `撰写孟德尔随机化论文时逐条对照 STROBE-MR 20 项清单核查方法学与结果部分，附于投稿附件以规避形式审查秒拒` |
| 20 | [**AutoPrognosis 2.0**](https://github.com/vanderschaarlab/autoprognosis) | 可解释临床机器学习与自动建模 | `Framework` | 前沿追踪 | ⭐ 187<br><sub>2025-03-26</sub> | 剑桥大学 Mihaela van der Schaar 实验室专为医疗诊断、预后与生存分析打造的临床级 AutoML 框架，相关成果多次发表于 Nature Medicine、Lancet Digital Health 等顶刊。<br><sub>💡 端到端自动化完成临床缺失值插补（HyperImpute）、特征预处理、分类/回归/时间-事件生存分析（含竞争风险）模型架构搜索与贝叶斯集成，并内置 SHAP/Symbolic 临床可解释性…</sub> | `pip install autoprognosis` |
| 21 | [**pycox**](https://github.com/havakv/pycox) | 生存分析与时间-事件建模 | `Framework` | 进阶扩展 | ⭐ 1.00k<br><sub>2024-09-04</sub> | 面向高维多模态医疗数据（电子病历、组学、影像特征融合）的 PyTorch 深度学习时间-事件与生存预测框架。<br><sub>💡 基于 PyTorch 与 torchtuples 构建；完整复现并统一了 DeepSurv、DeepHit（支持单风险与竞争风险）、Cox-Time、Cox-CC、Logistic-Haz…</sub> | `pip install pycox torchtuples` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 从单一两样本孟德尔随机化（MR）向“NHANES/院内真实队列 + 药物靶点 cis-pQTL/eQTL MR + 单细胞共定位（Colocalization）”三角证据链范式升级，应对 SCI 期刊对套路化 MR 论文的审稿收紧
- [ ] TRIPOD+AI 与 PROBAST+AI 指南全面强制执行后，临床机器学习预测模型对多中心外部验证、概率校准度（Calibration）及亚组公平性审计的标准化工具需求爆发
- [ ] 基于观察性电子病历（EHR）的目标试验模拟（Target Trial Emulation, TTE）逐步替代传统简单回顾性对比，成为顶刊观察性因果推断的新黄金准则
- [ ] 基于 MCP 协议与 Scientific Agent Skills 的可复现生物统计自治智能体，实现从临床纳排流程图、抽样加权到 R/Python 双栈统计代码的零幻觉闭环验证
- [ ] 面向时序多模态临床数据（纵向实验室指标 + 病理/影像 + 基因组）的深度学习生存分析与竞争风险基础模型（如动态时间-事件 Transformer）
- [ ] 医院院内专病库基于联邦学习（Federated Survival Analysis）与差分隐私的跨院区无数据出域联合预后建模商业化落地
- [ ] 临床预测模型从静态论文列线图（Nomogram）向交互式 Web 风险计算器（Shiny/Streamlit）及医疗器械级 CDSS 临床决策支持系统的合规转化

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
