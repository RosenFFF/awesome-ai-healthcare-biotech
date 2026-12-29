# 04. 医学影像分割、数字病理与放射科开源 AI 框架

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=medical-imaging-pathology) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理医学影像三维分割（MONAI、nnU-Net、MedSAM、TotalSegmentator）、计算病理全切片分析（QuPath、OpenSlide、UNI、Prov-GigaPath）与放射科临床阅片部署（3D Slicer、OHIF Viewer、Orthanc、DICOM MCP）三大开源生态栈，打通从算法预训练、主动学习标注到院内 PACS 合规落地的工程闭环。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **48,469** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、跨行业信息差：通用视觉转型医疗影像的三大盲区
1. **三维物理空间与各向异性**：CT/MRI 携带毫米级层间距（Spacing）、空间方向余弦与物理亨氏值（HU），套用普通 2D RGB 图像缩放或归一化会直接破坏病灶解剖几何尺度。
2. **十亿像素（Gigapixel）全切片病理壁垒**：单张数字病理全切片（WSI）高达 10 万×10 万像素，无法整图载入显存，必须依赖金字塔瓦片流式读取（OpenSlide）与弱监督多实例学习（MIL）。
3. **垂类自适应基线的统治力**：在精细器官与肿瘤勾画上，自配置流水线 `nnU-Net` 仍在多数临床盲测中击败未经微调的通用多模态大模型。

### 二、开源技术选型黄金矩阵
- **三维放射分割**：用 `nnU-Net` 锚定单任务精度上限，借 `TotalSegmentator` 零成本提取百余种全身解剖结构作为空间先验，配合 `MONAI` 与 `TorchIO` 构建工业级训练管线。
- **人机协同主动学习**：以 `MONAI Label` 挂载 `MedSAM` 或 `VISTA-3D`，无缝嵌入 `3D Slicer` 与 `QuPath`，将放射与病理专家勾画耗时压缩 70% 以上。
- **计算病理表征**：桌面端以 `QuPath` 为交互中枢，底层调用 `UNI`、`Prov-GigaPath` 与 `CLAM` 提取全切片生物标志物特征。
- **Web 阅片与院内交付**：采用 `Orthanc` 轻量级 PACS 搭配基于 `Cornerstone3D` 的 `OHIF Viewer` 构建零安装 Web 阅片工作站，并通过 `dicom-mcp` 连接临床智能体。

### 三、商业变现与合规避坑指南
1. **严查模型权重非商用红线**：代码开源不等于权重可商用（如 `UNI`、`Prov-GigaPath` 权重采用 CC-BY-NC-ND 许可），开发商业医疗器械（SaMD）须核查授权或基于 `NCI IDC` 合规公有云数据自训，同时隔离 GPL 组件传染风险。
2. **原生融入 PACS 拒绝信息孤岛**：脱离医院现有工作流的独立客户端极难回款，AI 推理结果必须封装为标准 **DICOM-SEG / DICOM-SR** 对象回写院内 PACS。
3. **注册与商业切入梯度**：避开高门槛“全自动独立诊断”，优先从放疗危及器官预勾画（OAR）、术前三维重建量化及药企临床试验病理伴随诊断（RUO 科研服务先行回笼现金流，再推进 NMPA/FDA 510(k) 审批）切入闭环。

## ⚡ 实操落地路线

1. 数据拉取与脱敏治理：通过 NCI IDC (idc-index) 获取合规多中心公开队列，院内私有数据利用 SimpleITK / Orthanc 完成 DICOM 匿名化脱敏（剥离 PHI 敏感标签）并保留精确物理体素间距（Spacing）与方向矩阵。
2. 人机协同冷启动标注：部署 MONAI Label 服务端挂载 MedSAM、VISTA-3D 或 TotalSegmentator 预分割模型，放射科医生在 3D Slicer / OHIF Viewer（病理科医生在 QuPath）中进行点击修正，通过主动学习快速积累数百例高质量金标准数据。
3. 高精基线与大模型训练：放射三维分割任务优先运行 nnU-Net v2 自动生成强监督基线，并在 MONAI + TorchIO 管线中结合物理伪影增强做领域优化；数字病理全切片任务通过 OpenSlide + CLAM 切分组织瓦片并调用商用合规自监督编码器提取多实例特征。
4. 临床工作流集成与标准封装：使用 Orthanc 搭建 DICOMweb 网关，将模型推理掩码与定量指标封装为符合医疗互操作规范的 DICOM-SEG（分割对象）与 DICOM-SR（结构化报告），推送至基于 Cornerstone3D 的 OHIF Viewer 供医生复核签字。
5. 多中心外部验证与医疗器械合规交付：在独立医院不同设备厂商（GE/Siemens/Philips 或不同病理扫描仪染色批次）数据上验证泛化性，固化模型版本与质量管理体系（ISO 13485），按辅助勾画/量化后处理路径推进 NMPA 二类/三类或 FDA 510(k) 注册申报。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph DataLayer["1. 临床影像源与合规数据云"]
        PACS["院内 DICOM / Orthanc PACS"]
        WSI["病理扫描仪 WSI (OpenSlide)"]
        IDC["公开标准数据云 (NCI IDC / TCIA)"]
    end
    subgraph CoreAI["2. 开源分割与病理基础模型"]
        MONAI["MONAI + TorchIO (三维训练基座)"]
        NNUNET["nnU-Net + TotalSegmentator (自动分割)"]
        PROMPTFM["MedSAM / VISTA-3D / BiomedParse"]
        PATHFM["UNI / Prov-GigaPath / CLAM (计算病理)"]
    end
    subgraph LoopLayer["3. 人机协同标注与智能体协议"]
        MLABEL["MONAI Label (主动学习标注服务)"]
        MCP["DICOM MCP Server (Agent 编排)"]
    end
    subgraph ClinicalApp["4. 临床阅片终端与合规回写"]
        OHIF["OHIF Viewer + Cornerstone3D (Web 阅片)"]
        SLICER["3D Slicer (三维放射与手术规划)"]
        QUPATH["QuPath (数字病理定量工作站)"]
    end
    IDC --> NNUNET
    PACS --> MONAI
    WSI --> PATHFM
    MONAI --> MLABEL
    PROMPTFM --> MLABEL
    NNUNET --> OHIF
    PATHFM --> QUPATH
    MLABEL <--> SLICER
    MLABEL <--> OHIF
    MLABEL <--> QUPATH
    PACS <--> MCP
    OHIF -->|"回写标准 DICOM-SEG / SR"| PACS
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**nnU-Net (v2)**](https://github.com/MIC-DKFZ/nnUNet) | 医学影像深度学习与三维分割基座 | `Framework` | 必看核心 | ⭐ 9.21k<br><sub>2026-12-28</sub> | 医学影像语义分割领域的“黄金基准”自配置框架，可根据输入数据集的指纹特征自动适配预处理、网络架构、训练超参数与后处理全链路。<br><sub>💡 无需人工调参即可根据数据集体素间距、图像尺寸与类别分布自动生成 2D/3D U-Net 拓扑与滑动窗口推理方案；在数十项国际生物医学分割竞赛中蝉联冠军基线。</sub> | `pip install nnunetv2 && nnUNetv2_plan_and_preprocess -d DATASET_ID --…` |
| 2 | [**MONAI (Medical Open Network for AI)**](https://github.com/Project-MONAI/MONAI) | 医学影像深度学习与三维分割基座 | `Framework` | 必看核心 | ⭐ 8.94k<br><sub>2026-12-20</sub> | 基于 PyTorch 的医疗影像深度学习工业级开源标准框架，提供覆盖三维体数据加载、物理空间变换、预训练模型库（Model Zoo）与分布式训练的端到端基础设施。<br><sub>💡 PyTorch 官方生态医疗影像旗舰基座；原生支持多维医疗图像空间元数据张量（MetaTensor）、SwinUNETR/UNETR 等主流网络、Model Zoo 标准模型包（MONAI…</sub> | `pip install monai[all]` |
| 3 | [**MedSAM (Medical Segment Anything)**](https://github.com/bowang-lab/MedSAM) | 医学影像深度学习与三维分割基座 | `GitHub Repo` | 必看核心 | ⭐ 4.47k<br><sub>2025-05-07</sub> | 发表于 Nature Communications 的通用可提示医学影像分割基础模型，支持通过边界框或交互点提示在 CT、MRI、内镜、超声等十余种模态上实现零样本高精度病灶与器官分割。<br><sub>💡 在逾百万对跨模态医学图像-掩码上大规模预训练，克服自然图像 SAM 在低对比度器官边界失效的问题；配套提供 3D Slicer 插件与轻量化推理分支，并已演进出支持三维体数据与超声视频的…</sub> | `git clone https://github.com/bowang-lab/MedSAM && pip install -e .` |
| 4 | [**OHIF Viewer**](https://github.com/OHIF/Viewers) | 放射科阅片终端、交互标注与临床部署架构 | `Platform` | 必看核心 | ⭐ 4.47k<br><sub>2026-12-25</sub> | 基于 React 与 Cornerstone3D 构建的企业级开源“零足迹（Zero-footprint）”Web 端 DICOM 放射科阅片平台，支持在现代浏览器中直接进行三维阅片、测量与 AI 标注交互。<br><sub>💡 原生对接 DICOMweb（WADO-RS / QIDO-RS / STOW-RS），支持多平面重建（MPR）、PET-CT 融合、RT-Struct 放疗靶区与 DICOM-SEG AI…</sub> | `git clone https://github.com/OHIF/Viewers && yarn install && yarn run…` |
| 5 | [**TotalSegmentator**](https://github.com/wasserth/TotalSegmentator) | 医学影像深度学习与三维分割基座 | `GitHub Repo` | 必看核心 | ⭐ 3.28k<br><sub>2026-12-22</sub> | 基于 nnU-Net 构建的全身解剖结构自动分割工具，支持在全身 CT 与 MRI 影像中稳健分割超过 100 种主要器官、骨骼、肌肉与大血管结构。<br><sub>💡 开箱即用的一行命令/Python API 全身多器官分割器，内置快速低分辨率模式（--fast）与器官体积、平均 HU 密度自动统计导出，广泛用于身体成分分析与放射科管线空间定位先验。</sub> | `pip install TotalSegmentator && TotalSegmentator -i ct.nii.gz -o segm…` |
| 6 | [**3D Slicer**](https://github.com/Slicer/Slicer) | 放射科阅片终端、交互标注与临床部署架构 | `Platform` | 必看核心 | ⭐ 2.81k<br><sub>2026-12-28</sub> | 国际顶级的跨平台开源医学影像三维可视化、多模态配准、手术导航规划与放射组学研究桌面平台，拥有极其丰富的临床 AI 插件生态。<br><sub>💡 完全宽松的 BSD 风格许可证（无 GPL 商业定制限制），内置 Python 交互环境与数百款扩展插件（涵盖放疗 SlicerRT、手术导航 SlicerIGT、TotalSegment…</sub> | `从 https://www.slicer.org 下载桌面端，在 Extension Manager 中一键安装 AI 分割插件` |
| 7 | [**QuPath**](https://github.com/qupath/qupath) | 数字病理分析与全切片基础模型 | `Platform` | 必看核心 | ⭐ 1.50k<br><sub>2026-12-17</sub> | 全球装机量最大的开源数字病理与全切片生物图像（WSI）定量分析桌面平台，集成了超大图像金字塔渲染、交互标注、细胞检测与机器学习工作流。<br><sub>💡 支持流畅浏览数十 GB 级全切片病理图（H&E、IHC、多重免疫荧光），内置细胞核分割、阳性率定量评分（如 Ki-67/PD-L1）、Groovy 批处理脚本引擎以及 StarDist/I…</sub> | `访问 https://qupath.github.io 下载跨平台安装包或从源码通过 Gradle 构建` |
| 8 | [**OpenSlide**](https://github.com/openslide/openslide) | 数字病理分析与全切片基础模型 | `GitHub Repo` | 必看核心 | ⭐ 529<br><sub>2026-12-03</sub> | 数字病理生态最底层的 C 语言标准读取库（含 Python/Java 绑定），为读取与切片访问各厂商私有格式的十亿像素级全切片病理图像（WSI）提供统一接口。<br><sub>💡 兼容 Aperio (.svs)、Hamamatsu (.ndpi)、3DHISTECH (.mrxs)、Leica (.scn) 等主流病理扫描仪私有金字塔格式，实现毫秒级随机坐标瓦片读…</sub> | `pip install openslide-python openslide-bin` |
| 9 | [**NCI Imaging Data Commons (IDC) & TCIA**](https://learn.canceridc.dev/) | 权威医学影像开放数据云与基准清单 | `Data/API` | 必看核心 | —<br><sub>官方长期运营权威数据云 (REST A…</sub> | 美国国家癌症研究所（NCI）建设的 PB 级云原生公开肿瘤放射与数字病理影像数据基础设施，整合 TCIA 海量多中心临床影像、DICOM-SEG 专家标注与基因组临床随访元数据。<br><sub>💡 完整整合了经典的癌症影像档案库（TCIA）及数字病理队列（TCGA/CPTAC），所有影像统一标准化为合规 DICOM 格式并免费托管于 AWS/GCP 公共存储桶，支持通过 BigQue…</sub> | `pip install idc-index && idc download <seriesInstanceUID> (无需申请 API K…` |
| 10 | [**TorchIO**](https://github.com/TorchIO-project/torchio) | 医学影像深度学习与三维分割基座 | `Framework` | 强烈推荐 | ⭐ 2.46k<br><sub>2026-12-22</sub> | 专为三维医学影像深度学习设计的 PyTorch 数据加载、空间预处理、医学物理伪影仿真增强与基于滑窗补丁（Patch-based）采样的核心库。<br><sub>💡 严格维护体素仿射变换矩阵一致性；内置 MRI 运动伪影、偏置场（Bias Field）、鬼影与各向异性重采样等逼真物理仿真增强算子，以及高效 Patch 队列采样器。</sub> | `pip install torchio` |
| 11 | [**CLAM (Weakly-Supervised Computational Pathology)**](https://github.com/mahmoodlab/CLAM) | 数字病理分析与全切片基础模型 | `Workflow` | 强烈推荐 | ⭐ 1.78k<br><sub>2025-04-14</sub> | 发表于 Nature Biomedical Engineering 的高通量弱监督计算病理标准工作流，涵盖 WSI 前景组织自动分割、瓦片切分、预训练特征提取与注意力多实例学习（MIL）。<br><sub>💡 无需像素级人工勾画，仅凭患者/切片级诊断标签即可训练高准确率分类模型并输出高注意力病灶热力图（Attention Heatmap），是计算病理入门与对比实验的工业级标准管线。</sub> | `git clone https://github.com/mahmoodlab/CLAM && conda env create -f e…` |
| 12 | [**Cornerstone3D**](https://github.com/cornerstonejs/cornerstone3D) | 放射科阅片终端、交互标注与临床部署架构 | `Framework` | 强烈推荐 | ⭐ 1.18k<br><sub>2026-12-28</sub> | 支撑 OHIF v3 等现代医疗影像 Web 应用的高性能 TypeScript/WebGL 渲染引擎库，提供浏览器端三维体渲染、多平面重建与像素级三维分割交互原语。<br><sub>💡 基于 WebGL 2 与 WebAssembly 实现硬件加速体绘制（Volume Rendering）、任意斜切面 MPR、三维画笔/阈值分割工具链及 DICOM-SEG/SR 解析，是…</sub> | `npm install @cornerstonejs/core @cornerstonejs/tools @cornerstonejs/d…` |
| 13 | [**SimpleITK**](https://github.com/SimpleITK/SimpleITK) | 医学影像深度学习与三维分割基座 | `Framework` | 强烈推荐 | ⭐ 1.11k<br><sub>2026-12-25</sub> | 构建于经典 C++ 医学图像工具包 ITK 之上的多语言简化编程接口，提供高性能多维医学图像 I/O、空间重采样、滤波与多模态图像配准能力。<br><sub>💡 支持 DICOM 序列读取、NIfTI/NRRD 转换、刚性与非刚性多模态图像配准（Registration）及经典水平集/分水岭滤波，是几乎所有医学影像 AI 预处理流水线的底层基石。</sub> | `pip install SimpleITK` |
| 14 | [**MONAI Label**](https://github.com/Project-MONAI/MONAILabel) | 放射科阅片终端、交互标注与临床部署架构 | `Workflow` | 强烈推荐 | ⭐ 929<br><sub>2026-12-29</sub> | 开源智能医学影像交互标注与主动学习（Active Learning）服务端-客户端协同系统，将基础分割模型实时桥接至放射与病理医生的日常阅片软件中。<br><sub>💡 采用客户端-服务器 REST 架构，无缝对接 3D Slicer、OHIF Viewer 与 QuPath；医生每修正一例分割掩码即可在后台触发增量微调与不确定性样本推荐，大幅降低高质量金…</sub> | `pip install monailabel && monailabel start_server --app apps/radiolog…` |
| 15 | [**UNI (Universal Pathology Foundation Model)**](https://github.com/mahmoodlab/UNI) | 数字病理分析与全切片基础模型 | `GitHub Repo` | 强烈推荐 | ⭐ 804<br><sub>2025-03-26</sub> | 哈佛医学院 Mahmood 实验室发表于 Nature Medicine 的通用计算病理视觉基础模型，专为十亿像素组织病理切片特征提取与下游泛癌种任务迁移设计。<br><sub>💡 在逾 10 万张临床诊断级 H&E 全切片（超 1 亿张组织瓦片）上基于自监督 DINOv2 训练，在癌症亚型分类、突变预测与罕见肿瘤少样本迁移等 34 项临床病理基准上刷新纪录；可配合同…</sub> | `通过 Hugging Face (MahmoodLab/UNI) 申请权重访问并使用 timm 加载推理 (注意权重为 CC-BY-NC-…` |
| 16 | [**Orthanc DICOM Server**](https://github.com/jodogne/OrthancMirror) | 放射科阅片终端、交互标注与临床部署架构 | `Platform` | 强烈推荐 | ⭐ 44<br><sub>2026-12-18</sub> | 轻量级、自带完整 RESTful API 的开源独立 DICOM 服务器与迷你 PACS 系统（GitHub 官方镜像），支持 DICOMweb、全切片病理 WSI 插件与自动化 Python AI 路由脚本。<br><sub>💡 将传统封闭复杂的医院 DICOM C-FIND/C-MOVE 通信转化为简洁的现代 REST API 与 DICOMweb 接口，支持 Python 插件钩子在收到新检查影像时自动触发 A…</sub> | `docker run -p 4242:4242 -p 8042:8042 jodogne/orthanc-plugins` |
| 17 | [**BiomedParse**](https://github.com/microsoft/BiomedParse) | 医学影像深度学习与三维分割基座 | `GitHub Repo` | 前沿追踪 | ⭐ 722<br><sub>2026-09-09</sub> | 微软研究院开源的生物医学图像解析联合基础模型，支持通过自然语言文本提示在放射、病理、显微镜等 9 大生物医学成像模态中联合完成目标分割、检测与识别。<br><sub>💡 打破传统固定边界框提示局限，直接用临床自然语言描述即可在不规则病灶与细胞级目标上输出像素级掩码及置信度判定，权重同步托管于 Hugging Face。</sub> | `git clone https://github.com/microsoft/BiomedParse && pip install -r…` |
| 18 | [**Prov-GigaPath**](https://github.com/prov-gigapath/prov-gigapath) | 数字病理分析与全切片基础模型 | `GitHub Repo` | 前沿追踪 | ⭐ 650<br><sub>2026-08-07</sub> | 发表于 Nature 的开放权重全切片数字病理基础模型，结合 DINOv2 瓦片编码器与 LongNet 超长上下文切片编码器，原生建模全切片级空间全局依赖。<br><sub>💡 在真实医疗系统的 17 万余张全切片（13 亿张病理瓦片）上训练；创新引入 LongNet 稀疏注意力机制，将成千上万个局部瓦片直接聚合为单张全切片级上下文表征，支持病理基因组突变预测与图…</sub> | `pip install timm && 通过 Hugging Face (prov-gigapath/prov-gigapath) 加载…` |
| 19 | [**MONAI VISTA (VISTA-3D & VISTA-2D)**](https://github.com/Project-MONAI/VISTA) | 医学影像深度学习与三维分割基座 | `GitHub Repo` | 前沿追踪 | ⭐ 306<br><sub>2026-10-06</sub> | Project MONAI 官方推出的多用途医学影像分割基础模型套件，涵盖面向三维 CT/MRI 体积交互与自动分割的 VISTA-3D 以及面向细胞显微成像的 VISTA-2D。<br><sub>💡 VISTA-3D 统一融合了 120+ 类别全自动分割与三维点提示零样本交互分割能力；以标准化 MONAI Bundle 交付，可直接挂载至 MONAI Label 用于临床辅助标注。</sub> | `克隆 Project-MONAI/VISTA 仓库或通过 MONAI Model Zoo 下载 vista3d bundle 运行推理` |
| 20 | [**DICOM MCP Server (dicom-mcp)**](https://github.com/ChristianHinge/dicom-mcp) | 放射科阅片终端、交互标注与临床部署架构 | `MCP Server` | 前沿追踪 | ⭐ 110<br><sub>2026-10-29</sub> | 面向医疗影像基础设施的开源 Model Context Protocol (MCP) 服务端，让大语言模型与临床 AI Agent 能够安全地查询 PACS 节点、解析 DICOM 元数据与提取结构化临床报告。<br><sub>💡 赋予 Claude、Cursor 等支持 MCP 协议的临床智能体直接与 Orthanc 或医院 PACS 对话的能力，可执行患者/检查/序列级元数据检索、读取封装的 DICOM PDF…</sub> | `uvx dicom-mcp config.yaml (配置目标 Orthanc / PACS 节点的 AE Title 与端口)` |
| 21 | [**Medical Imaging Datasets Awesome List**](https://github.com/sfikas/medical-imaging-datasets) | 权威医学影像开放数据云与基准清单 | `Awesome List` | 进阶扩展 | ⭐ 2.59k<br><sub>2024-09-12</sub> | GitHub 社区高星维护的公开医学影像数据集全景索引清单，系统汇总脑科学、胸腹部放射、眼科、超声与组织病理等数百个权威公开基准数据集与挑战赛入口。<br><sub>💡 按解剖部位（脑、肺、心脏、腹部、视网膜、组织病理）与成像模态（CT、MRI、X-Ray、超声、OCT、WSI）系统分类，清晰标注样本规模与任务类型，是冷启动寻找合规预训练语料的高效索引。</sub> | `在线查阅 Markdown 分类表格并按原始数据集许可协议下载` |
| 22 | [**TIAToolbox**](https://github.com/TissueImageAnalytics/tiatoolbox) | 数字病理分析与全切片基础模型 | `Framework` | 进阶扩展 | ⭐ 577<br><sub>2026-12-11</sub> | 英国华威大学开源的端到端 Python 计算病理学工具箱，提供染色标准化、瓦片流处理、细胞核分割分类（HoVer-Net）与全切片组织微环境量化分析模块。<br><sub>💡 内置经典的细胞核实例分割与分类模型 HoVer-Net、染色归一化（Stain Normalization）、病理图神经网络构建工具，并原生集成 Hugging Face / timm 病…</sub> | `pip install tiatoolbox` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 三维视觉-语言放射大模型（3D Radiology VLM，如 CT-CLIP、Merlin、MedGemma 多模态演进）实现从体数据分割向自动结构化征象报告生成跨越
- [ ] 十亿像素全切片数字病理基础模型（如 UNI v2、Prov-GigaPath、Virchow、CONCH）的开源商用权重松绑与伴随诊断（CDx）临床试验落地
- [ ] 基于视频记忆机制的三维与动态超声/内镜实时分割基座（如 MedSAM2 与医疗流式推理框架 NVIDIA Holoscan 融合）
- [ ] DICOM-WSI（病理 DICOM 标准）在主流扫描仪与 PACS 中的全面普及，推动放射科与病理科多模态影像在统一 OHIF/Orthanc 架构下融合阅片
- [ ] 医疗影像智能体协议（DICOMweb MCP Server 与 MONAI Deploy Agentic Workflows）在院内多学科会诊（MDT）中的受控编排与审计追踪
- [ ] 面向 FDA PCCP（预定变更控制计划）与欧盟 AI 法案的持续学习医疗影像模型可解释性、漂移监测与联邦学习平台（如 Kaapana / NVIDIA FLARE）

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
