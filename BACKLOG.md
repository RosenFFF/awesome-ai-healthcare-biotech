# 📥 未来更新留空区与定时发现池 — Awesome AI Healthcare, Clinical Research & Biotech Skills

[← 返回 README](README.md) · [📋 全量索引表](INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/)

> 最后同步时间：`2026-12-29`。本文件用于集中管理后续新增条目、各方向追踪清单以及每周 GitHub Actions 自动发现的新项目候选。

## 1. 顶层预留主题槽位（Reserved Slots）

| 槽位 ID | 目标分类 | 预留扩展方向 | 当前状态 | 说明 |
| :--- | :--- | :--- | :-: | :--- |
| `MED-01` | `biostatistics-survival-sci` | 临床公共数据库（CHARLS / UK Biobank / SEER）标准化数据清洗脚本集 | 🟡 待补充 | 预留高分临床回顾性研究常用数据库入门指南 |
| `MED-02` | `fda-nmpa-pharmacovigilance` | AI 医疗器械软件（SaMD）国内外注册分类与审评要点汇编 | 🟡 待补充 | 整理 FDA AI/ML SaMD 与国内三类软件注册公开指南 |

## 2. 定时巡检自动发现候选池（Auto-Discovered Inbox）

> 🟢 当前候选池为空。每周一定时工作流（或手动运行 `scheduled-update.yml`）会自动将新发现的高星项目填充到此处与 `data/pending_inbox.json`。

## 3. 手动快速录入模板（复制到 `data/catalog.json` 对应分类后运行 `python scripts/render_docs.py`）

```json
{
  "id": "custom-01",
  "name": "待补充项目或文章名称",
  "url": "https://github.com/owner/repo",
  "github_repo": "owner/repo",
  "category_id": "medical-literature-evidence",
  "category_title": "医学文献检索 (PubMed/Cochrane)、循证医学与系统综述 AI",
  "subcategory": "子分类名",
  "resource_type": "GitHub Repo",
  "summary": "一句话清晰说明核心价值与适用场景",
  "highlights": "关键亮点或实测指标",
  "tags": [
    "Tag1",
    "Tag2"
  ],
  "author_or_org": "作者或机构",
  "year_or_status": "2026",
  "install_or_usage": "可选安装命令或入口",
  "recommended_level": "强烈推荐"
}
```

## 4. 12 大分类细分追踪清单（Watchlist）

### 01. 医学文献检索 (PubMed/Cochrane)、循证医学与系统综述 AI

- [ ] PRISMA-AI 与 Cochrane 官方人工智能辅助证据合成报告规范（AI 介入透明度、提示词留痕与停止准则行业标准）
- [ ] 面向药企医学事务与指南制定机构的活体系统综述（Living Systematic Reviews, LSR）全天候 Agent 自动监测与增量 Meta 更新管线
- [ ] 多模态视觉大模型（VLM）对临床 RCT 论文复杂三线基线表、森林图及 Kaplan-Meier 生存曲线的高精度数字化重构与溯源校验
- [ ] 基于 MCP 协议打通医院真实世界电子病历（EHR/RWD）与 PubMed/ClinicalTrials 外部循证证据的临床决策闭环系统
- [ ] 欧盟 MDR/IVDR 医疗器械临床评价报告（CER）与医保准入卫生技术评估（HTA）领域的垂直合规 AI 工作台商业化落地
- [ ] 个体患者数据荟萃分析（IPD Meta-Analysis）与多中心隐私计算、联邦学习统计引擎的深度融合

### 02. 全球临床试验数据库、受试者招募匹配与方案设计

- [ ] CDISC USDM (Unified Study Definitions Model) 与 TransCelerate 数字化临床试验方案（DDF）机器可读标准普及，从源头消除自由文本入排标准解析误差
- [ ] 院内私有化多模态医疗大模型与 HL7 FHIR ResearchStudy / Vulcan 加速器深度耦合，实现门诊电子病历书写时毫秒级触发诊间临床试验招募提醒（Point-of-Care Trial Matching）
- [ ] 基于 OMOP CDM 跨国联邦网络与因果推断（OHDSI HADES）构建监管级外部对照臂（ECA）及数字孪生合成对照组，加速罕见病与晚期肿瘤单臂临床试验获批
- [ ] 去中心化临床试验（DCT）开源栈演进：可穿戴设备数字生物标志物（Digital Biomarkers）与电子患者报告结局（ePRO / eConsent）向 EDC 与 OMOP 模型的实时流式汇聚
- [ ] 面向临床试验全周期的多智能体协同（Clinical Trial Agents）：从竞争管线挖掘、研究中心（Site）选址评分、受试者预筛随访到基于风险的中心化监查（RBQM）自动化闭环
- [ ] 欧盟 CTIS（临床试验信息系统）、WHO ICTRP 与各国药监注册库同 ClinicalTrials.gov 的跨语种统一知识图谱对齐及全球多中心招募均衡性优化

### 03. 医学 SCI 生物统计、生存分析、孟德尔随机化与临床预测模型

- [ ] 从单一两样本孟德尔随机化（MR）向“NHANES/院内真实队列 + 药物靶点 cis-pQTL/eQTL MR + 单细胞共定位（Colocalization）”三角证据链范式升级，应对 SCI 期刊对套路化 MR 论文的审稿收紧
- [ ] TRIPOD+AI 与 PROBAST+AI 指南全面强制执行后，临床机器学习预测模型对多中心外部验证、概率校准度（Calibration）及亚组公平性审计的标准化工具需求爆发
- [ ] 基于观察性电子病历（EHR）的目标试验模拟（Target Trial Emulation, TTE）逐步替代传统简单回顾性对比，成为顶刊观察性因果推断的新黄金准则
- [ ] 基于 MCP 协议与 Scientific Agent Skills 的可复现生物统计自治智能体，实现从临床纳排流程图、抽样加权到 R/Python 双栈统计代码的零幻觉闭环验证
- [ ] 面向时序多模态临床数据（纵向实验室指标 + 病理/影像 + 基因组）的深度学习生存分析与竞争风险基础模型（如动态时间-事件 Transformer）
- [ ] 医院院内专病库基于联邦学习（Federated Survival Analysis）与差分隐私的跨院区无数据出域联合预后建模商业化落地
- [ ] 临床预测模型从静态论文列线图（Nomogram）向交互式 Web 风险计算器（Shiny/Streamlit）及医疗器械级 CDSS 临床决策支持系统的合规转化

### 04. 医学影像分割、数字病理与放射科开源 AI 框架

- [ ] 三维视觉-语言放射大模型（3D Radiology VLM，如 CT-CLIP、Merlin、MedGemma 多模态演进）实现从体数据分割向自动结构化征象报告生成跨越
- [ ] 十亿像素全切片数字病理基础模型（如 UNI v2、Prov-GigaPath、Virchow、CONCH）的开源商用权重松绑与伴随诊断（CDx）临床试验落地
- [ ] 基于视频记忆机制的三维与动态超声/内镜实时分割基座（如 MedSAM2 与医疗流式推理框架 NVIDIA Holoscan 融合）
- [ ] DICOM-WSI（病理 DICOM 标准）在主流扫描仪与 PACS 中的全面普及，推动放射科与病理科多模态影像在统一 OHIF/Orthanc 架构下融合阅片
- [ ] 医疗影像智能体协议（DICOMweb MCP Server 与 MONAI Deploy Agentic Workflows）在院内多学科会诊（MDT）中的受控编排与审计追踪
- [ ] 面向 FDA PCCP（预定变更控制计划）与欧盟 AI 法案的持续学习医疗影像模型可解释性、漂移监测与联邦学习平台（如 Kaapana / NVIDIA FLARE）

### 05. 生物信息学、单细胞测序与多组学分析工作流

- [ ] 虚拟细胞与单细胞基础大模型（Virtual Cell & Single-Cell Foundation Models，如 scGPT、TranscriptFormer、STATE）在零样本药物扰动与基因敲除预测中的工业化落地
- [ ] 亚细胞级高分辨率空间多组学（10x Visium HD、Xenium、Stereo-seq）与病理全切片图像（WSI）基于 SpatialData + OME-Zarr 的统一多模态融合分析
- [ ] 基于 TileDB-SOMA 与云原生流式加载架构的亿级单细胞全景图谱（Population-scale Single-Cell Atlases）免下载在线训练管线
- [ ] AI 生信科研智能体标准化协议演进：Agent Skills（SKILL.md）与生物医学 MCP Server（BioMCP / BioContext）对湿实验设计到干实验报告的端到端闭环自动化
- [ ] 长读长单细胞测序（Oxford Nanopore / PacBio 单细胞全长转录本与异构体分析）在肿瘤新抗原发现与罕见病剪接变异诊断中的标准化 nf-core 流水线
- [ ] 隐私增强计算与联邦单细胞学习（Federated Single-Cell Integration）在跨国多中心临床队列合规联合建模中的应用

### 06. AI 药物发现、蛋白质结构预测与分子生成开源生态

- [ ] 全原子结构与结合亲和力一体化开源模型（如 Boltz-2 演进与 OpenFold3 正式权重）：突破静态构象预测，迈向接近自由能微扰（FEP）精度的工业级亲和力快速评估。
- [ ] 蛋白质动态构象系综（Conformational Ensembles）生成模型：从单一静态晶体结构走向变构调节、隐匿口袋（Cryptic Pockets）与热力学分布采样。
- [ ] 全原子协同从头设计（如 RFdiffusion All-Atom / PXDesign）：围绕小分子配体、金属离子或核酸靶点直接在原子精度上同步生成结合口袋骨架与侧链。
- [ ] 生命科学 MCP 协议生态与自主湿实验闭环（Self-Driving Labs）：以 Biomni 与 ChEMBL-MCP-Server 为代表的工具协议对接云端自动化合成与高通量筛选工作站。
- [ ] 跨尺度基因组-蛋白质组-化学扰动统一基础模型（如 ESM3 扩展生态）：打通序列进化、三维折叠结构与细胞级小分子药效响应表征。
- [ ] 合成可及性内生约束生成（Synthesizability-Constrained Generation）与生物安全护栏：将商业分子砌块与真实反应模板嵌入流匹配/扩散过程，从源头消除不可合成幻觉。

### 07. 开源电子病历 (EMR/HIS)、HL7 FHIR 标准与医疗互操作

- [ ] FHIR R5 与 R6 规范演进及跨版本平滑迁移：追踪 HL7 FHIR R6 核心资源成熟度固化与存量 R4 系统向 R5 SubscriptionTopic 事件驱动架构的无损迁移工具链。
- [ ] FHIR 原生 MCP Server 与受控临床 Agent 编排：关注遵循 SMART Backend Services 鉴权与 FHIR AuditEvent 可追溯规范的医疗级 MCP 协议实现，防范大模型越权读写与结构化幻觉。
- [ ] SQL-on-FHIR v2 与真实世界数据（RWD）湖仓一体：追踪 HL7 官方 ViewDefinition 扁平化投影标准与 Bulk Data $export 在临床科研队列筛选、药物警戒与医保精算中的规模化普及。
- [ ] openEHR 与 HL7 FHIR 双核互补架构：关注以 openEHR 承担院内高复杂度纵向临床原型持久化、以 HL7 FHIR 承担跨机构 REST API 交换的新一代大型医院核心系统重构范式。
- [ ] DICOMweb + FHIR ImagingStudy 多模态 AI 闭环：追踪 Orthanc、OHIF 与医学影像推理流水线通过 DICOM SR（结构化报告）自动回写电子病历临床工作流的标准实践。
- [ ] 全球强制医疗互操作法规催生的接口商业红利：持续监测欧盟健康数据空间（EHDS）、美国 CMS 先期授权 FHIR API 强制令及新兴市场国家级数字卫生底座（OpenMRS 3 / OpenHIE）带来的合规中间件需求。

### 08. 医疗垂直大模型、门诊语音自动写病历 (AI Scribe) 与评测

- [ ] 端侧离线多模态 AI Scribe：基于 MedGemma 2 E4B（LiteRT-LM）与本地量化 MedASR 的全离线诊室平板/工牌方案，彻底消除医院云端传输隐私顾虑
- [ ] 医嘱自动提取与预下单 Agent（Order Extraction）：从门诊医患对话中自动提取检验、检查、处方草稿并通过 FHIR MCP Server 推送至 HIS 待签队列（参考 MEDIQA-OE 竞赛演进）
- [ ] 实时病历内涵质控（Real-time CDI）与医保 DRG/DIP 协同：在写病历同时实时校验诊断依据完整性与 ICD-10 编码合规性，辅助减少医保拒付与漏编
- [ ] 基于评分细则（Rubric-based）的临床智能体动态评测：效仿 OpenAI HealthBench，将多轮追问主动性、临床危险红旗征象拦截纳入院内上线准入测试
- [ ] 多语种与方言门诊声学鲁棒性：针对老年患者口音、中英夹杂药名缩写的端到端语音-病历联合微调（Speech-to-SOAP Audio LLM）
- [ ] 计算机操作智能体（Clinical CUA）与传统封闭 HIS 兼容：针对无开放 FHIR 接口的老旧院内系统，结合受控 UI 自动化与审计日志完成病历回填

### 09. 药械注册申报 (FDA/NMPA)、openFDA 与药物警戒监控

- [ ] ICH eCTD v4.0 全球强制切换周期：跟踪 FDA、EMA、PMDA 与中国 NMPA 从 eCTD v3.2.2 向基于 HL7 RPS 双向消息标准的 eCTD v4.0 迁移路线及开源校验器演进。
- [ ] FDA R-Submissions 原生统计递交生态：关注 R Consortium 与 FDA 推进的临床试验全 R 代码及交互式 Shiny 审评应用直接封装入 eCTD Module 5 的标准化实践。
- [ ] 领域大模型赋能 510(k) 与临床评价报告（CER）撰写：结合 GxP Agent Skills 自动比对最新 CMDE/FDA 指导原则、ISO/IEC 共识标准与同品种对比器械技术参数。
- [ ] 主动药物警戒（Active PV）与真实世界证据（RWE）融合：从被动自发呈报的 FAERS 统计监测转向基于 OHDSI OMOP CDM 跨院电子病历的主动因果推断信号验证。
- [ ] ICH M11 临床电子结构化方案（CeSHarP）：追踪临床试验方案从非结构化文档转向机器可读数字标准并直连 CDISC 数据集定义与 eCTD 编排管线的落地进展。
- [ ] 中国 NMPA UDI 与医保医用耗材编码全链路贯通：关注国家药监局 UDI 数据库与医保分类代码、医院 SPD 供应链及上市后不良事件自动监测接口的数据联动红利。

### 10. 专科诊所（口腔/医美/康养）预约、术后随访与私域增长

- [ ] 多模态 AI 语音随访医助（基于 LiveKit Agents 等低延迟实时语音框架实现术后 D1/D3 拟人化电话疼痛评估与异常症状自动升级转人工）
- [ ] 视觉大模型居家创面与康复自检（口腔正畸牙套贴合度拍照巡检、植发/医美光电术后红肿恢复期计算机视觉辅助分级预警）
- [ ] FHIR MCP Server 与诊所私域 Agent 深度融合（在严格 RBAC 权限与 PHI 脱敏网关下，让企微医助侧边栏实时调取患者过敏史与疗程节点生成千人千面关怀话术）
- [ ] 医疗健康科普 AIGC 合成标识与院内三审自动化合规网关（自动拦截医疗广告极限词、变相导流话术及未备案医务人员数字人视频发布）
- [ ] 可穿戴设备与慢病康养居家连续监测闭环（CGM 动态血糖、智能血压/睡眠指环数据通过 Apple HealthKit / FHIR Observation 自动触发康养管家干预工单）
- [ ] 标准化患者报告结局（PROMs，如 ICHOM 国际标准量表）与大众点评/美团口碑声誉管理的数据驱动联动体系

### 11. 医疗隐私脱敏 (HIPAA/伦理合规)、DICOM 匿名化与安全部署

- [ ] 头颈部 3D 医学影像无损去面部化 (Deep Defacing)：利用生成式解剖替代表面擦除，在防止 CT/MRI 三维重建还原患者相貌的同时保留颅脑配准精度。
- [ ] 机密计算 GPU (Confidential Computing TEE) 医疗推理：依托硬件级显存加密，实现医院不暴露明文 PHI、算法厂商不暴露核心权重的双向零信任部署。
- [ ] 差分隐私约束下的多模态合成医疗数据 (DP-Synthetic EHR & DICOM)：以具备数学隐私上界保证的合成患者队列替代高风险的个体病历脱敏外发。
- [ ] 数字病理全切片 (WSI) 玻片宏图像与问诊声纹脱敏：针对玻片边缘手写条码残留、基因组罕见位点及医患对话语音生物特征的跨模态自动化清洗。
- [ ] 端侧轻量级临床脱敏专用小模型 (1B-3B SLM) 与医疗 Agent 专用 HIPAA 脱敏 MCP Server 中间件生态。
- [ ] 临床大模型记忆反演红队测试与机器遗忘 (Machine Unlearning)：防范微调后的医疗 LLM 被诱导还原罕见病患者隐私，满足 FDA 与欧盟 AI 法案审计要求。

### 12. 医疗大健康 AI 商业变现路径与开源医疗科技合集

- [ ] FHIR-Native 无头电子病历（Headless EHR）与门诊 AI 语音病历自动录入（AI Scribes）的一体化私有代建潮
- [ ] 基于 BioMCP 等标准协议的多源生物医学权威库（PubMed + ClinicalTrials.gov + openFDA）强制证据溯源 Agent 工作台
- [ ] MIMIC-IV 多模态扩展生态（临床文本 Note + 胸片 CXR + 波形）与 OHDSI OMOP 跨中心联邦真实世界研究（RWE）自动化流水线
- [ ] 面向院内专病库不出域合规要求的边缘侧轻量医学大模型与自动化 PHI/DICOM 隐私脱敏网关
- [ ] 生信与计算制药开源工具链（Nextflow / Scanpy / DeepChem）面向湿实验课题组的低代码云端算力工作台 SaaS 化
- [ ] 消费医疗（口腔、医美、康复连锁）“开源 ERP+HIS 内核（Frappe Health）+ 术后随访复购 Agent”的按效分成模式
