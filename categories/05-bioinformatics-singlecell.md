# 05. 生物信息学、单细胞测序与多组学分析工作流

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=bioinformatics-singlecell) · [📥 待补充留空区](../BACKLOG.md)

> 覆盖现代生物信息学自动化工作流（Nextflow/nf-core、Snakemake）、单细胞与空间多组学双核心技术栈（Python scverse 生态与 R Seurat/Bioconductor 生态）、千万级单细胞图谱数据基础设施（CZ CELLxGENE Census）以及新一代 AI 科学生信智能体技能与 MCP 工具链。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **29,722** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、跨行业信息差：从脚本作坊到云原生与 AI 原生组学
外界常误以为生信分析仍是零散脚本拼接，实则现代单细胞与多组学已完成工程化统一：上游测序质控与定量由 **Nextflow / nf-core** 与 **Snakemake** 实现容器化确定性编排，无缝横跨本地 HPC 与云集群；下游数据容器已收敛至 `AnnData`、`MuData` 与 TileDB-SOMA（`CELLxGENE Census` 支持千万级细胞零拷贝云端切片），直接贯通 PyTorch 深度学习与 AI 智能体管线。

### 二、双栈选型：Python scverse 生态 vs. R Seurat/Bioconductor
- **R 统计组学栈（Seurat + Signac + Bioconductor）**：统计推断严谨、出版级可视化成熟，适合临床转化团队开展中小至百万级细胞精细注释、差异表达检验及转录组与表观组锚点整合。
- **Python 深度组学栈（Scanpy + scvi-tools + Muon + SpatialData）**：兼具低内存开销与 GPU 加速优势，适合千万级细胞图谱建模、高分辨率空间多组学、单细胞基础大模型（如 `scGPT`）微调，以及通过 `Scientific Agent Skills` 与 `BioMCP` 驱动自动化科研智能体。

### 三、商业变现与合规避坑指南
**商业化路径**集中于托管式生信流水线 SaaS、药企靶点发现与伴随诊断 CRO 服务、专病单细胞参考图谱订阅及虚拟细胞药物扰动预测。**核心避坑红线**：① **遗传资源与隐私合规**：原始测序文件（FASTQ/BAM）含可识别个体生殖系变异，跨境流转与上云须严守中国《人类遗传资源管理条例》、GDPR 与 HIPAA，跨机构协作应优先交付脱敏计数矩阵（`.h5ad`）或私有化部署；② **开源与商用许可审计**：构建商业平台须甄别 AGPL/GPL 传染性条款及 Cell Ranger 等专有软件许可限制，落实容器进程隔离；③ **防范去批次过拟合**：整合多中心队列时须参考 `OpenProblems` 基准评估，避免算法抹除真实稀有病理细胞亚群。

## ⚡ 实操落地路线

1. 阶段一：上游标准化定量与质控——使用 Nextflow 执行 nf-core/scrnaseq（或定制 Snakemake 管线），在隔离容器中完成原始 FASTQ 质控、STARsolo/Alevin-fry 比对计数、空液滴过滤，并由 MultiQC 生成全队列聚合质控报告。
2. 阶段二：单细胞清洗与多模态容器化——将表达矩阵导入 AnnData/MuData（Python）或 Seurat/SingleCellExperiment（R），按照 Single-Cell Best Practices 滤除低质量细胞、线粒体高占比死细胞、游离背景 RNA 与双细胞（Doublets）。
3. 阶段三：跨批次整合与参考图谱映射——通过 scvi-tools（scVI/totalVI/MultiVI）或 Seurat v5 桥接整合消除多中心实验批次效应，并调用 CZ CELLxGENE Census 云端 API 进行千万级标准参考图谱比对与自动化细胞类型注释。
4. 阶段四：空间微环境解构与多组学机制挖掘——结合 Squidpy / SpatialData（空间邻域与配体-受体共定位）、Signac / Muon（染色质可及性与转录因子调控）以及 Bioconductor 伪批量（Pseudobulk）统计模型，锁定疾病特异性细胞亚群与差异通路。
5. 阶段五：AI 智能体协同验证与合规交付——利用 scGPT 预测关键靶点扰动效应，借助 Scientific Agent Skills 与 BioMCP 联动 ClinVar、OncoKB 及临床试验库完成靶点生物学证据交叉核验，最终输出脱敏合规的可交互图谱（Galaxy / CELLxGENE）与临床转化报告。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
  A["原始测序与空间图像 (FASTQ / BCL / OME-TIFF)"] --> B["可复现工作流编排 (Nextflow / nf-core / Snakemake)"]
  B --> C["比对定量与质控聚合 (STARsolo / Alevin-fry / MultiQC)"]
  C --> D["统一多组学数据容器 (AnnData / MuData / SpatialData)"]
  D --> E["Python 深度组学栈 (Scanpy / scvi-tools / Muon / Squidpy)"]
  D --> F["R 统计组学栈 (Seurat v5 / Signac / Bioconductor)"]
  G["云端千万级细胞图谱 (CZ CELLxGENE Census API)"] --> E
  G --> F
  E --> H["AI 大模型与科研智能体 (scGPT / Scientific Agent Skills / BioMCP)"]
  F --> H
  I["客观算法基准评测 (OpenProblems & Best Practices)"] -.-> E
  I -.-> F
  H --> J["靶点发现、伴随诊断标志物与合规临床转化交付"]
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Biopython**](https://github.com/biopython/biopython) | 基础工具库、可视化平台与单细胞图谱 API | `GitHub Repo` | 必看核心 | ⭐ 5.31k<br><sub>2026-12-28</sub> | 计算分子生物学与生物信息学领域最基础的 Python 标准工具库，提供序列读写、结构生物学解析与公共生物数据库 API 访问能力。<br><sub>💡 内置成熟的序列格式解析器（FASTA/FASTQ/GenBank）、BLAST 输出解析、序列比对（Bio.Align）、系统发育树构建（Bio.Phylo）、蛋白质三维结构 PDB/mm…</sub> | `pip install biopython` |
| 2 | [**Nextflow**](https://github.com/nextflow-io/nextflow) | 生信工作流引擎与标准化流水线 | `Workflow` | 必看核心 | ⭐ 3.56k<br><sub>2026-12-28</sub> | 工业界与大型基因组计划首选的云原生数据流工作流编排引擎，为大规模高通量测序提供高并发、可移植且严格可复现的计算调度底座。<br><sub>💡 采用响应式数据流（Dataflow）编程模型与 DSL2 模块化语法，实现业务逻辑与底层基础设施解耦；同一套脚本可零修改运行于本地、Slurm/PBS 超算集群、AWS Batch、Goo…</sub> | `curl -s https://get.nextflow.io \| bash` |
| 3 | [**Snakemake**](https://github.com/snakemake/snakemake) | 生信工作流引擎与标准化流水线 | `Workflow` | 必看核心 | ⭐ 2.93k<br><sub>2026-12-29</sub> | 基于 Python 声明式规则引擎的经典生物信息学工作流管理系统，以极高的可读性与灵活性深受计算生物学实验室与定制化多组学研发青睐。<br><sub>💡 类 GNU Make 的目标驱动规则语法与原生 Python 代码无缝混编，自动推导有向无环图（DAG）执行拓扑，支持规则级独立 Conda/Mamba 环境与 Apptainer 容器绑…</sub> | `conda install -c conda-forge -c bioconda snakemake` |
| 4 | [**Seurat**](https://github.com/satijalab/seurat) | 单细胞与统计基因组学（R / Bioconductor 栈） | `Framework` | 必看核心 | ⭐ 2.83k<br><sub>2026-12-11</sub> | R 语言生态使用最广泛的单细胞基因组学、空间转录组与多模态数据质控、整合及探索性分析旗舰工具包。<br><sub>💡 Seurat v5 引入基于 BPCells 的磁盘外（Out-of-core）分层矩阵架构以突破 R 内存瓶颈，支持百万级细胞分析、RPCA/CCA/Harmony 一键跨批次桥接整合、…</sub> | `在 R 环境中执行 install.packages('Seurat')` |
| 5 | [**Scanpy**](https://github.com/scverse/scanpy) | 单细胞与空间多组学（Python / scverse 栈） | `Framework` | 必看核心 | ⭐ 2.65k<br><sub>2026-12-24</sub> | Python 生态最核心的可扩展单细胞基因表达分析框架，构建于 AnnData 数据结构之上，连接预处理、聚类注释与下游深度学习工具链。<br><sub>💡 基于 AnnData (.h5ad) 统一数据矩阵，原生支持百万级以上单细胞的高效预处理、批次校正、降维（PCA/UMAP）、Leiden 图聚类、拟时序轨迹推断与差异表达分析，是 Pyt…</sub> | `pip install 'scanpy[leiden]' 或 conda install -c conda-forge scanpy` |
| 6 | [**scvi-tools**](https://github.com/scverse/scvi-tools) | 单细胞与空间多组学（Python / scverse 栈） | `Framework` | 必看核心 | ⭐ 1.75k<br><sub>2026-12-28</sub> | 基于 PyTorch 构建的单细胞、多组学与空间组学深度概率生成模型库，在跨批次整合与多模态联合表征任务中长期稳居基准评测前列。<br><sub>💡 集成 scVI（去批次整合）、scANVI（半监督细胞注释）、totalVI（CITE-seq 转录组+表面蛋白联合建模）、MultiVI（scRNA+scATAC 多模态整合）及 Des…</sub> | `pip install scvi-tools（需配合 PyTorch GPU/CPU 环境）` |
| 7 | [**Single-Cell Best Practices**](https://github.com/theislab/single-cell-best-practices) | AI 生信智能体、单细胞大模型与权威基准 | `Guide` | 必看核心 | ⭐ 1.32k<br><sub>2026-11-15</sub> | 单细胞与空间多组学计算分析领域的百科全书式社区最佳实践指南，与 scverse 生态深度协同并同步前沿算法选型共识。<br><sub>💡 由全球数十位一线单细胞算法作者联合撰写并持续更新（官网 sc-best-practices.org），系统覆盖从原始计数质控、环境游离 RNA 去除（SoupX/CellBender）、双…</sub> | `访问 https://www.sc-best-practices.org 在线研读或克隆仓库运行配套 Notebook` |
| 8 | [**nf-core/scrnaseq**](https://github.com/nf-core/scrnaseq) | 生信工作流引擎与标准化流水线 | `Workflow` | 必看核心 | ⭐ 368<br><sub>2026-12-28</sub> | nf-core 社区官方维护的单细胞转录组测序标准化生产流水线，开箱即用完成从原始 FASTQ 质控、比对定量到空液滴过滤的全自动化处理。<br><sub>💡 支持 10x Genomics、Drop-seq、Smart-seq 等主流单细胞建库协议，统一封装 STARsolo、Kallisto/BUStools、Simpleaf (Alevin…</sub> | `nextflow run nf-core/scrnaseq -profile docker --input samplesheet.csv…` |
| 9 | [**CZ CELLxGENE Discover Census**](https://github.com/chanzuckerberg/cellxgene-census) | 基础工具库、可视化平台与单细胞图谱 API | `Data/API` | 必看核心 | ⭐ 133<br><sub>2026-08-04</sub> | 由 CZI 构建的云端千万级标准化单细胞图谱查询平台与高性能 Python/R API，为单细胞参考映射与基础大模型预训练提供核心数据底座。<br><sub>💡 底层基于 TileDB-SOMA 列式稀疏矩阵存储引擎，汇集并统一标准化了超过数千万个人类与小鼠多器官、多疾病单细胞转录组数据；支持按组织、细胞类型本体（Cell Ontology）、疾病…</sub> | `pip install cellxgene-census（Python）或安装 R 包 cellxgene.census` |
| 10 | [**Bioconductor**](https://www.bioconductor.org/) | 单细胞与统计基因组学（R / Bioconductor 栈） | `Platform` | 必看核心 | —<br><sub>持续活跃发布 (半年周期 Releas…</sub> | 全球最大的开源统计生物信息学与高通量基因组学 R 软件生态平台，定义了差异表达、变异注释与临床组学统计推断的行业金标准。<br><sub>💡 汇聚超 2,300 个经过严格同行评审与每日跨平台构建测试的 R 生信包，包含 DESeq2、edgeR、limma、SingleCellExperiment、scran、scater、G…</sub> | `在 R 中执行 install.packages('BiocManager'); BiocManager::install('Single…` |
| 11 | [**Galaxy Project**](https://github.com/galaxyproject/galaxy) | 基础工具库、可视化平台与单细胞图谱 API | `Platform` | 强烈推荐 | ⭐ 1.92k<br><sub>2026-12-29</sub> | 开源 Web 交互式生物医学计算与工作流平台，赋予无编程背景的湿实验与临床医学研究者透明、可复现、可共享的生信分析能力。<br><sub>💡 通过浏览器图形化拖拽构建复杂的多组学分析 DAG，完整记录每一步参数与软件版本谱系（Provenance），拥有 Galaxy ToolShed 海量生信工具生态与全球免费公共算力节点（U…</sub> | `可直接使用 https://usegalaxy.org 公共云平台，或通过 Ansible / Helm 私有化部署 Galaxy Ser…` |
| 12 | [**MultiQC**](https://github.com/MultiQC/MultiQC) | 生信工作流引擎与标准化流水线 | `GitHub Repo` | 强烈推荐 | ⭐ 1.52k<br><sub>2026-12-22</sub> | 跨工具、多样本生信质控日志自动聚合与交互式报告生成引擎，是几乎所有现代测序自动化流水线（如 nf-core）的标配收尾环节。<br><sub>💡 支持解析超过 150 种主流生信软件（FastQC、STAR、Cell Ranger、Salmon、GATK、Picard 等）的运行日志，将成百上千个样本的测序质量与比对指标一键汇总为单…</sub> | `pip install multiqc && multiqc ./results_dir` |
| 13 | [**nf-core/rnaseq**](https://github.com/nf-core/rnaseq) | 生信工作流引擎与标准化流水线 | `Workflow` | 强烈推荐 | ⭐ 1.42k<br><sub>2026-12-15</sub> | nf-core 生信标准自动化流水线生态中应用最广的转录组定量黄金管线，代表社区模块化 CI 测试与临床转化级可复现工程规范。<br><sub>💡 作为 nf-core 生态标杆流水线（超百条社区同行评审生信管线的核心代表，与全外显子/肿瘤变异流水线 nf-core/sarek 同属一套模块化标准），内置 FastQC、UMI 去重、…</sub> | `nextflow run nf-core/rnaseq -profile singularity --input samplesheet.…` |
| 14 | [**Squidpy**](https://github.com/scverse/squidpy) | 单细胞与空间多组学（Python / scverse 栈） | `GitHub Repo` | 强烈推荐 | ⭐ 624<br><sub>2026-12-26</sub> | 构建于 Scanpy 与 AnnData 之上的空间分子组学分析与可视化工具包，支持空间邻域图统计与病理组织图像特征联合挖掘。<br><sub>💡 高效构建空间邻域图（Spatial Graph），提供邻域富集度分析、配体-受体空间共定位检验（Ligand-Receptor Interaction）、Moran's I 空间自相关统计…</sub> | `pip install squidpy` |
| 15 | [**Signac**](https://github.com/stuart-lab/signac) | 单细胞与统计基因组学（R / Bioconductor 栈） | `GitHub Repo` | 强烈推荐 | ⭐ 433<br><sub>2026-12-08</sub> | 与 Seurat 无缝衔接的 R 语言单细胞染色质组学（scATAC-seq、单细胞表观多组学）端到端分析框架。<br><sub>💡 与 Seurat 对象架构深度集成，支持 Peak 质量控制（TSS 富集度、核小体信号）、TF-IDF + LSI 降维、基因活性矩阵计算、转录因子 Motif 富集分析与基因组轨迹可视…</sub> | `在 R 环境中执行 install.packages('Signac')` |
| 16 | [**Muon**](https://github.com/scverse/muon) | 单细胞与空间多组学（Python / scverse 栈） | `Framework` | 强烈推荐 | ⭐ 281<br><sub>2026-12-28</sub> | 面向单细胞多模态组学联合分析的 Python 框架及 MuData 容器实现，打通转录组、染色质可及性与蛋白质组跨模态协同建模。<br><sub>💡 引入分层共享多模态数据格式 MuData (.h5mu)，无缝兼容 Scanpy 单模态算子，并原生内置加权最近邻（WNN）与多组学因子分析（MOFA+）算法，专为 CITE-seq 与…</sub> | `pip install muon` |
| 17 | [**Orchestrating Single-Cell Analysis with Bioconductor (OSCA)**](https://bioconductor.org/books/release/OSCA/) ([GitHub](https://github.com/OSCA-source/OSCA)) | 单细胞与统计基因组学（R / Bioconductor 栈） | `Guide` | 强烈推荐 | ⭐ 112<br><sub>2026-05-08</sub> | 基于 Bioconductor 生态编撰的单细胞测序分析权威开源专著与实战教程，深度阐明单细胞统计建模与多样本实验设计避坑法则。<br><sub>💡 围绕 SingleCellExperiment 数据容器系统拆解空液滴过滤、双细胞剔除、去卷积归一化、批次效应诊断、伪批量（Pseudobulk）多样本差异表达统计等核心方法论，兼具严谨数…</sub> | `在线阅读官方电子书或通过 Bioconductor 安装 OSCA 相关工作流包` |
| 18 | [**scGPT**](https://github.com/bowang-lab/scGPT) | AI 生信智能体、单细胞大模型与权威基准 | `GitHub Repo` | 前沿追踪 | ⭐ 1.69k<br><sub>2026-04-29</sub> | 面向单细胞生物学与多组学表征学习的生成式预训练 Transformer 基础大模型，将细胞视为“句子”、基因视为“词元”解码细胞状态与调控网络。<br><sub>💡 基于超过 3,300 万个人类正常与疾病单细胞转录组预训练（发表于 Nature Methods），采用专门针对非序列化基因表达矩阵设计的注意力掩码机制，支持迁移微调实现高精度细胞类型注释…</sub> | `pip install scgpt（建议搭配 GPU、FlashAttention 与 scverse 环境使用）` |
| 19 | [**SpatialData**](https://github.com/scverse/spatialdata) | 单细胞与空间多组学（Python / scverse 栈） | `Framework` | 前沿追踪 | ⭐ 415<br><sub>2026-12-23</sub> | 新一代开放式多模态空间组学统一数据框架与 OME-Zarr 存储标准，适配 10x Xenium、Visium HD、MERSCOPE 等亚细胞级空间技术。<br><sub>💡 基于 OME-NGFF / Zarr 云原生分块存储标准，统一表达光栅图像（Images）、分割掩膜（Labels）、单分子点云（Points）、多边形区域（Shapes）与表达表（Tab…</sub> | `pip install spatialdata spatialdata-io spatialdata-plot` |
| 20 | [**Open Problems in Single-Cell Analysis**](https://github.com/openproblems-bio/openproblems) | AI 生信智能体、单细胞大模型与权威基准 | `Paper/Benchmark` | 进阶扩展 | ⭐ 450<br><sub>2026-12-17</sub> | 单细胞计算生物学最权威的社区持续集成基准评测平台（Living Benchmark），用于客观量化和横向对比各类单细胞与多组学算法在真实数据集上的表现。<br><sub>💡 基于 Viash 模块化容器与 Nextflow 自动化调度，对批次整合（Batch Integration）、跨模态预测、空间去卷积、细胞标签迁移与扰动预测等十余项核心任务维持动态更新的…</sub> | `访问 https://openproblems.bio 查阅实时算法排行榜，或通过 Viash + Nextflow 提交容器化新算法评测` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 虚拟细胞与单细胞基础大模型（Virtual Cell & Single-Cell Foundation Models，如 scGPT、TranscriptFormer、STATE）在零样本药物扰动与基因敲除预测中的工业化落地
- [ ] 亚细胞级高分辨率空间多组学（10x Visium HD、Xenium、Stereo-seq）与病理全切片图像（WSI）基于 SpatialData + OME-Zarr 的统一多模态融合分析
- [ ] 基于 TileDB-SOMA 与云原生流式加载架构的亿级单细胞全景图谱（Population-scale Single-Cell Atlases）免下载在线训练管线
- [ ] AI 生信科研智能体标准化协议演进：Agent Skills（SKILL.md）与生物医学 MCP Server（BioMCP / BioContext）对湿实验设计到干实验报告的端到端闭环自动化
- [ ] 长读长单细胞测序（Oxford Nanopore / PacBio 单细胞全长转录本与异构体分析）在肿瘤新抗原发现与罕见病剪接变异诊断中的标准化 nf-core 流水线
- [ ] 隐私增强计算与联邦单细胞学习（Federated Single-Cell Integration）在跨国多中心临床队列合规联合建模中的应用

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
