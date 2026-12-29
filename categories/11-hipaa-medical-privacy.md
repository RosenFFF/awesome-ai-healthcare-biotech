# 11. 医疗隐私脱敏 (HIPAA/伦理合规)、DICOM 匿名化与安全部署

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=hipaa-medical-privacy) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖医疗数据进入 AI 训练与推理前强制要求的隐私脱敏与安全合规技术栈：涵盖临床自由文本与 HL7 FHIR 结构化病历去隐私（Presidio、Philter、Stanford-Penn-MIDRC）、DICOM 影像元数据清洗与像素烧录文字擦除（pydicom/deid、dicompixelanon、Karnak、CTP）、跨院联邦学习与隐私计算（Flower、NVIDIA FLARE、MedPerf）以及医院纯内网（Air-Gapped）离线合规推理架构。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **91,800** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、 跨行业核心信息差：为什么通用脱敏在医疗场景必然翻车？
1. **召回率生死线与 HIPS 伪装策略**：通用互联网 PII 脱敏追求精确率与召回率平衡，但在 HIPAA《安全港法则》(Safe Harbor) 下，遗漏单个罕见姓名或家属电话即构成法定 PHI 泄露。临床级引擎（如 `Philter`）采用“医学术语白名单 + 高召回兜底（Recall > 99%）”；前沿方案（如 `Stanford-Penn-MIDRC`）进一步引入 **Hide-in-Plain-Sight (HIPS)** 逼真假名替换，既防止满屏 `[REDACTED]` 破坏下游医疗大模型微调的语义连贯性，又令攻击者无法从文本中逆向甄别极少数漏检的真实标识符。
2. **DICOM 影像的“双重隐私暗雷”**：跨界团队常误以为清空标准 DICOM Header Tag 即完成匿名化，实则设备厂商常将患者信息写入**私有标签 (Private Tags)**；更致命的是超声、内镜与床旁便携 X 光会将患者姓名直接**烧录进图像像素矩阵 (Burned-in Pixel PHI)**，头颈部高分辨率 3D CT/MRI 甚至可通过表面三维重建还原患者真实面容（需执行 Defacing 去面部化）。
3. **一致性时间偏移 (Consistent Date-Shifting)**：粗暴抹除所有日期会摧毁肿瘤生存期与 ICU 病程演进等核心医学时序价值。成熟医疗脱敏引擎会对同一患者跨模态记录施加统一随机天数平移（且将 89 岁以上高龄统一聚合），在隐匿真实就诊年份的同时完整保留临床时间间隔。

### 二、 架构师技术选型矩阵
- **临床自由文本与结构化 EHR**：离线批量高召回清洗首选 `BCHSI/philter-ucsf` 与 `MIDRC/Stanford_Penn_MIDRC_Deidentifier`；HL7 FHIR 与 DICOM 统一合规管线首选 `microsoft/Tools-for-Health-Data-Anonymization`；大模型实时推理护栏采用 `microsoft/presidio` + `BerriAI/litellm`。
- **DICOM 影像与院内边界网关**：医院 PACS 出口部署 `OsiriX-Foundation/karnak` 或 `johnperry/CTP`；像素级烧录文字擦除必须串联 `pydicom/deid` 设备灰名单筛查与 `SMI/dicompixelanon` OCR 遮罩审计。
- **跨院联邦与纯内网离线推理**：“数据不出院”多中心联合训练选 `NVIDIA/NVFlare` 或 `adap/flower`（叠加 `pytorch/opacus` 差分隐私），独立临床泛化盲测用 `mlcommons/medperf`；医院物理隔离内网（Air-Gapped）通过 `MONAI Deploy` 离线容器闭环对接院内 PACS 与本地 `vLLM`。

### 三、 商业变现与合规避坑
严禁在未签署 BAA（商业伙伴协议）前将任何含 PHI 数据发往公有云商业大模型 API。在药企真实世界数据（RWD）商业变现中，**专家裁定法 (Expert Determination)** 比一刀切的安全港法则更能保留地区与精确时序等高价值商业特征；而面向三甲医院信息科拿单，交付“院内前置脱敏网关 + 纯内网离线推理一体机”是绕开漫长数据出院伦理审批的最优商业路径。

## ⚡ 实操落地路线

1. 合规基线裁定与假名主索引构建：盘点非结构化病历、HL7 FHIR 与多模态 DICOM 资产，依据业务场景在 HIPAA 安全港法则（剥离 18 类标识符）与专家裁定法间确立标准，并在医院隔离区建立主患者假名映射库（Pseudonymization Vault）。
2. 临床文本高召回脱敏与 HIPS 重构：串联 Philter 白名单规则与 Stanford-Penn-MIDRC 医学微调模型扫描病历及放射报告，执行跨文档一致性随机日期偏移（Consistent Date-Shifting）与 Hide-in-Plain-Sight 逼真替代词注入。
3. DICOM 双层净化与烧录像素擦除：在 PACS 出口通过 Karnak 或 RSNA CTP 网关按 DICOM PS3.15 规范剥离敏感 Header 与厂商私有标签，再运行 pydicom/deid 灰名单与 dicompixelanon OCR 流水线涂黑超声及内镜图像上的烧录文字水印。
4. 纯内网离线推理与实时护栏审计：将临床视觉及本地医学大模型打包为 MONAI Deploy 离线容器部署于医院 Air-Gapped 机房，前端挂载集成 Presidio 的 LiteLLM 网关实现二次脱敏兜底、RBAC 鉴权与不可篡改审计日志留存。
5. 跨院联邦协同训练与零出院盲测：多中心联合建模时利用 NVIDIA FLARE 或 Flower 结合 Opacus 差分隐私在各院原地训练并仅聚合加密梯度，最后通过 MLCommons MedPerf 下发评测容器在各院防火墙内完成独立临床泛化验证。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Hospital["医院内网安全域 (Air-Gapped Clinical Zone)"]
        EHR["EHR 临床病历 / HL7 FHIR"] --> TextDeID["文本与结构化脱敏 (Philter / Presidio / FHIR Anonymizer)"]
        PACS["院内 PACS / 影像设备"] --> DicomGW["DICOM 脱敏网关 (Karnak / CTP / Orthanc)"]
        DicomGW --> PixelScrub["烧录像素 OCR 擦除 (pydicom-deid / dicompixelanon)"]
        TextDeID --> DateShift["一致性日期偏移与 HIPS 伪装替换"]
        PixelScrub --> DateShift
        DateShift --> AirGapAI["纯内网离线推理闭环 (MONAI Deploy + 本地 vLLM + LiteLLM 审计)"]
    end
    subgraph FedZone["跨院合规协同与科研域 (HIPAA Safe Harbor / FL)"]
        DateShift --> SafeData["合规科研数据集 (HIPAA Safe Harbor / 伦理审批)"]
        AirGapAI <-->|"仅交换加密梯度 (SecAgg + Opacus DP)"| FLServer["跨院联邦学习中心 (Flower / NVIDIA FLARE)"]
        AirGapAI <-->|"模型加密容器进院盲测"| MedPerf["联邦临床基准验证 (MLCommons MedPerf)"]
    end
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Microsoft Presidio**](https://github.com/data-privacy-stack/presidio) | 临床文本与 EHR 隐私脱敏 | `Framework` | 必看核心 | ⭐ 12.9k<br><sub>2026-12-27</sub> | 微软开源的企业级上下文感知 PII/PHI 数据保护与去标识化 SDK，结合正则表达式、校验和、上下文词典与 SpaCy/Transformer 命名实体识别实现可插拔脱敏。<br><sub>💡 支持文本、结构化 JSON 及 DICOM 图像像素文字涂黑（presidio-image-redactor）；可无缝接入 LiteLLM 与 NeMo Guardrails 作为医疗大模…</sub> | `pip install presidio-analyzer presidio-anonymizer presidio-image-reda…` |
| 2 | [**Flower Federated AI Framework**](https://github.com/flwrlabs/flower) | 医疗联邦学习与隐私计算 | `Framework` | 必看核心 | ⭐ 7.25k<br><sub>2026-12-27</sub> | 全球社区最活跃的框架无关联邦学习与跨机构协同 AI 框架，让多家医院在严守“原始病历与影像绝不出院”红线的前提下联合训练高泛化性医疗模型。<br><sub>💡 现托管于 flwrlabs/flower（adap/flower 自动跳转）；完全兼容 PyTorch、MONAI、Hugging Face 及联邦大模型 LoRA 微调，支持安全聚合（S…</sub> | `pip install flwr && flwr new healthcare-fl-app` |
| 3 | [**NVIDIA FLARE (NVFlare)**](https://github.com/NVIDIA/NVFlare) | 医疗联邦学习与隐私计算 | `Framework` | 必看核心 | ⭐ 1.03k<br><sub>2026-12-28</sub> | 英伟达开源的企业级联邦学习应用运行时 SDK，专为跨医院医学影像分割、基因组学与新药研发设计，已在多项跨国多中心肿瘤与胸部 CT 临床研究中经过大规模验证。<br><sub>💡 与医学影像深度学习标准框架 MONAI 原生无缝集成；内置企业级多院区证书准入治理、同态加密（HE）、差分隐私梯度裁剪、机密计算及联邦生存分析统计模块。</sub> | `pip install nvflare && nvflare simulator ./job_config -w ./workspace…` |
| 4 | [**Microsoft Tools for Health Data Anonymization**](https://github.com/microsoft/Tools-for-Health-Data-Anonymization) | 临床文本与 EHR 隐私脱敏 | `GitHub Repo` | 必看核心 | ⭐ 317<br><sub>2026-10-09</sub> | 微软医疗团队开源的标准化健康数据匿名化引擎，同时支持 HL7 FHIR（R4/STU3）结构化临床记录与 DICOM 医学影像元数据批处理脱敏。<br><sub>💡 开箱内置严格映射 HIPAA Safe Harbor 18 类标识符的 JSON 配置文件，原生支持同一患者一致性日期偏移（DateShift）、加密哈希、数值微扰（Perturb）与节点…</sub> | `dotnet run --project ./FHIR/src/Microsoft.Health.Fhir.Anonymizer.R4.C…` |
| 5 | [**Pydicom deid**](https://github.com/pydicom/deid) | DICOM 影像匿名化与像素擦除 | `GitHub Repo` | 必看核心 | ⭐ 184<br><sub>2026-11-07</sub> | Python 医学影像生态核心组织 pydicom 官方维护的 DICOM 匿名化库，支持声明式 Recipe 脱敏配方以及烧录进图像像素矩阵的患者隐私（Burned-in PHI）筛查与遮罩。<br><sub>💡 独创移植自 CTP 的设备厂商与模态灰名单（Greylist）评估机制，可在无需全量运行高耗时 OCR 的前提下自动标记超声、内镜等高风险烧录像素区域并按坐标置零涂黑。</sub> | `pip install deid && python -c "from deid.dicom import get_files, repl…` |
| 6 | [**UCSF Philter (philter-ucsf)**](https://github.com/BCHSI/philter-ucsf) | 临床文本与 EHR 隐私脱敏 | `GitHub Repo` | 必看核心 | ⭐ 165<br><sub>2024-08-20</sub> | 加州大学旧金山分校开源的临床自由文本去隐私命令行引擎，采用医学安全术语白名单、高危黑名单、词性标注（POS）与正则矩阵协同过滤患者隐私信息。<br><sub>💡 研究成果发表于 npj Digital Medicine；设计哲学极端优先 PHI 召回率（Recall > 99%），宁可过度遮蔽边缘词也绝不放过罕见患者标识符，经受过数百万份真实临床病…</sub> | `pip install philter-ucsf && python3 -m philter_ucsf -i ./notes_in -o…` |
| 7 | [**MONAI Deploy App SDK**](https://github.com/Project-MONAI/monai-deploy-app-sdk) | 医院纯内网离线推理与合规架构 | `Framework` | 必看核心 | ⭐ 147<br><sub>2026-12-11</sub> | 医疗 AI 临床落地标准框架 MONAI 的核心部署 SDK，用于把医学影像与多模态临床推理模型打包为标准化的 MONAI Application Package（MAP）离线容器。<br><sub>💡 将医学预处理、AI 推理与 DICOM 结构化报告（DICOM SR）后处理封装为符合临床互操作规范的独立离线容器镜像，彻底消除医院物理隔离内网（Air-Gapped）环境下的依赖缺失与外…</sub> | `pip install monai-deploy-app-sdk && monai-deploy package my_app -t my…` |
| 8 | [**Stanford-Penn-MIDRC Deidentifier**](https://github.com/MIDRC/Stanford_Penn_MIDRC_Deidentifier) | 临床文本与 EHR 隐私脱敏 | `GitHub Repo` | 必看核心 | ⭐ 110<br><sub>2026-08-22</sub> | 斯坦福大学 AIMI 中心与宾夕法尼亚大学医学院联合为 MIDRC 打造的放射学报告与临床文本自动脱敏流水线，结合深度学习实体检测与 Hide-in-Plain-Sight 伪装替换策略。<br><sub>💡 首创将医学预训练 Transformer 与 HIPS（逼真伪造替代词）规则深度融合：既保护下游大模型微调所需的自然语言连贯性，又令攻击者无法区分极少数漏检真值与合成假名。</sub> | `git clone https://github.com/MIDRC/Stanford_Penn_MIDRC_Deidentifier.g…` |
| 9 | [**HHS Official Guidance on HIPAA De-identification (Safe Harbor & Expert Determination)**](https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html) | 医院纯内网离线推理与合规架构 | `Guide` | 必看核心 | —<br><sub>Official Regulatory…</sub> | 美国卫生与公众服务部民权办公室（OCR）发布的 HIPAA 隐私规则受保护健康信息（PHI）去标识化官方权威指南，明确界定了医疗数据豁免隐私监管的两大法定合规路径。<br><sub>💡 逐条拆解安全港法则强制剥离的 18 类标识符细则（精确到年龄 > 89 岁必须聚合为 90+、邮政编码前三位的百万人口阈值限制）以及专家裁定法的重识别风险统计论证要求，是所有医疗 AI 合…</sub> | `架构设计与伦理审查（IRB）必读官方文档，直接对照核验开源脱敏引擎的规则覆盖完整性。` |
| 10 | [**LiteLLM AI Gateway (with Presidio Guardrails)**](https://github.com/BerriAI/litellm) | 医院纯内网离线推理与合规架构 | `Platform` | 强烈推荐 | ⭐ 66.3k<br><sub>2026-12-29</sub> | 开源企业级大模型统一代理网关，支持统一路由本地离线推理引擎（vLLM、Ollama）与专属合规端点，并在请求转发前自动调用 Presidio 实时掩码拦截临床 Prompt 中的患者隐私。<br><sub>💡 原生内置 Microsoft Presidio PII/PHI 实时双向脱敏护栏、细粒度 RBAC 访问控制与全量审计日志落库；医院可将其架设在本地 vLLM/Ollama 集群前端，满足…</sub> | `pip install 'litellm[proxy]' && litellm --config hipaa_presidio_confi…` |
| 11 | [**RSNA Clinical Trial Processor (CTP)**](https://github.com/johnperry/CTP) | DICOM 影像匿名化与像素擦除 | `Platform` | 强烈推荐 | ⭐ 73<br><sub>2025-10-31</sub> | 北美放射学会（RSNA）主导研发的工业级临床试验医学影像处理与匿名化管道系统，提供从院内 PACS 接收、深度私有标签清洗、像素遮罩到多中心汇总的全闭环能力。<br><sub>💡 医药器械多中心临床试验（Clinical Trials）合规汇交的行业事实标准；内置高度可编程的 DICOM Anonymizer 脚本语言、PixelAnonymizer 坐标涂黑与断点…</sub> | `基于 Java 运行独立服务端（Runner.jar），通过 Web 管理控制台配置 Pipeline Stages 与脱敏脚本。` |
| 12 | [**Karnak DICOM De-identification Gateway**](https://github.com/nroduit/karnak) | DICOM 影像匿名化与像素擦除 | `Platform` | 强烈推荐 | ⭐ 57<br><sub>2026-12-11</sub> | 由 OsiriX 基金会支持的企业级开源 DICOM 路由与去标识化安全网关，严格遵循 DICOM PS3.15 标准保密配置文件实现自动化院内影像脱敏出库。<br><sub>💡 欧洲多家大型教学医院现役边界网关；支持外部科研项目级独立假名映射、基于项目配置的精确 Tag 变形（Tag Morphing）、私有标签清除及 DICOMweb STOW-RS 安全转发。</sub> | `使用官方 Docker Compose 一键部署在医院院内 PACS C-STORE 出口与科研存储集群之间。` |
| 13 | [**MONAI Deploy Informatics Gateway**](https://github.com/Project-MONAI/monai-deploy-informatics-gateway) | 医院纯内网离线推理与合规架构 | `Platform` | 强烈推荐 | ⭐ 31<br><sub>2026-03-05</sub> | MONAI 临床部署生态的院内医疗信息网关，负责从医院 PACS/VNA 与 EHR 安全摄取 DICOM 及 FHIR 数据流、触发内网离线推理工作流并将诊断结果回写临床终端。<br><sub>💡 充当医院传统临床信息系统（DICOM DIMSE / DICOMweb / HL7 FHIR）与现代容器化内网 GPU 推理集群之间的高可靠协议桥梁，所有患者数据全程驻留医院机房内网闭环流…</sub> | `通过官方 Helm Chart 或 Docker镜像部署于医院本地离线 Kubernetes / 工作站集群。` |
| 14 | [**SMI dicompixelanon**](https://github.com/SMI/dicompixelanon) | DICOM 影像匿名化与像素擦除 | `GitHub Repo` | 强烈推荐 | ⭐ 14<br><sub>2026-07-31</sub> | 苏格兰医学影像中心开源的 DICOM 像素级隐私擦除与审计套件，融合 DICOM Overlay 图层剥离、深度学习/Tesseract OCR 文字框检测与可视化质量复核。<br><sub>💡 专为填补传统元数据脱敏工具无法清除图像角落烧录患者姓名的致命漏洞而生，内置 dcmaudit 图形化人工抽检复核工作台，适合国家级或院级大规模历史影像库上 AI 前清洗。</sub> | `克隆仓库后通过 Conda 安装 Tesseract/EasyOCR 与 pydicom 依赖运行像素擦除与 dcmaudit 审计管线。` |
| 15 | [**Stanford Deidentifier Base (Hugging Face Model)**](https://huggingface.co/StanfordAIMI/stanford-deidentifier-base) | 临床文本与 EHR 隐私脱敏 | `Data/API` | 强烈推荐 | —<br><sub>Active Open Weights</sub> | 由斯坦福 AIMI 开源在 Hugging Face 上的临床文本 PHI 序列标注权重模型，基于 PubMedBERT 针对患者姓名、医疗机构、日期、ID 与联系方式等精细类别微调。<br><sub>💡 在多机构放射科报告与 i2b2/n2c2 临床脱敏基准集上展现出远超传统词典法的泛化能力，支持本地离线加载至医院内网 GPU/CPU 节点零外联运行。</sub> | `from transformers import AutoTokenizer, AutoModelForTokenClassificati…` |
| 16 | [**MLCommons MedPerf**](https://github.com/mlcommons/medperf) | 医疗联邦学习与隐私计算 | `Paper/Benchmark` | 前沿追踪 | ⭐ 175<br><sub>2026-12-12</sub> | 由国际权威基准组织 MLCommons 打造的医疗 AI 联邦评测与临床验证开源平台，通过将加密容器化模型安全分发至各医院防火墙内执行本地基准测试并仅汇总统计指标。<br><sub>💡 完美破解医疗 AI 商业化采购中的“隐私与知识产权双盲悖论”——医院无需外传半张患者切片，AI 厂商也无需交出核心模型明文源码，即可在多院真实临床分布上完成权威泛化盲测。</sub> | `pip install medperf && medperf auth login` |
| 17 | [**PyTorch Opacus**](https://github.com/meta-pytorch/opacus) | 医疗联邦学习与隐私计算 | `Framework` | 进阶扩展 | ⭐ 1.98k<br><sub>2026-09-24</sub> | PyTorch 官方生态的高性能差分隐私（Differential Privacy）深度学习训练库，常与医疗联邦学习或院内临床大模型微调结合，防止攻击者从模型权重逆向推断特定罕见病患者身份。<br><sub>💡 仅需数行代码即可包装现有 PyTorch 临床模型优化器，基于矢量化逐样本梯度裁剪实现高速 DP-SGD 训练，并实时追踪累计消耗的隐私预算（Epsilon / Delta），为防范模型记…</sub> | `pip install opacus` |
| 18 | [**OpenFL (Open Federated Learning)**](https://github.com/securefederatedai/openfederatedlearning) | 医疗联邦学习与隐私计算 | `Framework` | 进阶扩展 | ⭐ 845<br><sub>2026-08-25</sub> | 最初由 Intel 联合宾夕法尼亚大学医学院共同研发并捐献至 Linux 基金会的跨机构联邦学习框架，专门针对多中心医学影像协同建模的严苛安全隔离需求打造。<br><sub>💡 曾成功驱动由美国国立卫生研究院（NIH/NCI）资助、横跨全球 6 大洲数十家顶尖医院的联邦脑胶质瘤分割网络（FeTS），具备成熟的双向 TLS 证书认证与可信执行环境（TEE）部署经验。</sub> | `pip install openfl && fx workspace create --prefix my_med_workspace -…` |
| 19 | [**Kitware dicom-anonymizer**](https://github.com/KitwareMedical/dicom-anonymizer) | DICOM 影像匿名化与像素擦除 | `GitHub Repo` | 进阶扩展 | ⭐ 147<br><sub>2026-09-04</sub> | 轻量级纯 Python 命令行与 API 医学影像头信息脱敏工具，适合直接嵌入深度学习医学图像预处理脚本中批量剥离符合 DICOM 标准保密规范的敏感元数据。<br><sub>💡 由医学图像计算权威团队 Kitware（ITK 与 3D Slicer 核心维护方）打造，默认严格执行 DICOM PS3.15 附录 E 基本应用级保密配置文件规范，支持对任意指定 Ta…</sub> | `pip install dicom-anonymizer && dicom-anonymizer ./input_dcm ./output…` |
| 20 | [**PhysioNet De-Identification Software Package (deid)**](https://physionet.org/content/deid/1.1/) | 临床文本与 EHR 隐私脱敏 | `Paper/Benchmark` | 进阶扩展 | —<br><sub>Classic Benchmark (…</sub> | MIT 计算生理学实验室为构建全球最著名的重症监护开源数据库 MIMIC 而研发的经典临床记录脱敏软件包与权威公开评测基准数据集。<br><sub>💡 随包附带经过专家人工双盲标注的真实护理记录黄金测试语料（Gold-Standard Corpus），奠定了临床医疗数据库一致时间平移与姓名词典过滤的行业工程基石。</sub> | `通过 PhysioNet 官网下载源码包与词典并在本地离线 Perl/Python 环境执行批处理脱敏。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 头颈部 3D 医学影像无损去面部化 (Deep Defacing)：利用生成式解剖替代表面擦除，在防止 CT/MRI 三维重建还原患者相貌的同时保留颅脑配准精度。
- [ ] 机密计算 GPU (Confidential Computing TEE) 医疗推理：依托硬件级显存加密，实现医院不暴露明文 PHI、算法厂商不暴露核心权重的双向零信任部署。
- [ ] 差分隐私约束下的多模态合成医疗数据 (DP-Synthetic EHR & DICOM)：以具备数学隐私上界保证的合成患者队列替代高风险的个体病历脱敏外发。
- [ ] 数字病理全切片 (WSI) 玻片宏图像与问诊声纹脱敏：针对玻片边缘手写条码残留、基因组罕见位点及医患对话语音生物特征的跨模态自动化清洗。
- [ ] 端侧轻量级临床脱敏专用小模型 (1B-3B SLM) 与医疗 Agent 专用 HIPAA 脱敏 MCP Server 中间件生态。
- [ ] 临床大模型记忆反演红队测试与机器遗忘 (Machine Unlearning)：防范微调后的医疗 LLM 被诱导还原罕见病患者隐私，满足 FDA 与欧盟 AI 法案审计要求。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
