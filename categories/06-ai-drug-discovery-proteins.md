# 06. AI 药物发现、蛋白质结构预测与分子生成开源生态

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=ai-drug-discovery-proteins) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦诺奖级蛋白质三维结构预测、全原子生物分子复合物建模、蛋白质从头设计、化学信息学与小分子生成优化，以及 ChEMBL/PubChem 权威活性数据 API 与 MCP 科研智能体的全栈 AI 制药开源生态图谱。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **57,700** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、跨行业信息差：从单蛋白折叠到全原子商用平权
外界常将 AI 制药等同于 AlphaFold 2 单体蛋白预测，但产业分水岭已转向全原子复合物建模（蛋白-配体-核酸-修饰）与从头分子设计。核心信息差在于商用授权壁垒：AlphaFold 3 虽开源推理代码，但权重严禁商用；药企与 Biotech 真实管线中，Boltz-1/2（MIT 许可，支持复合物与亲和力预测）、Chai-1（Apache-2.0）、Protenix 与 OpenFold 等可商用模型才是私有化主力底座。

### 二、核心技术选型矩阵
1. 结构预测层：高通量蛋白筛查首选 ColabFold（MMseqs2 加速）或免 MSA 的 ESMFold；配体结合构象与亲和力商用评估优先选 Boltz-2、Chai-1，自研重训练选 OpenFold。
2. 蛋白质设计层：工业界标配 RFdiffusion（三维骨架生成）→ ProteinMPNN（逆折叠序列设计）→ ColabFold/Boltz（正折叠复核）流水线，显著提升湿实验命中率。
3. 小分子与智能体层：分子清洗与表征必用 RDKit，深度学习建模选 DeepChem 或 TorchDrug；先导化合物多目标优化首选阿斯利康 REINVENT 4，盲对接用 DiffDock；活性数据依托 ChEMBL 与 PubChem API，以 TDC 评测 ADMET，并可用 Biomni 与 ChEMBL-MCP-Server 构建科研 Agent。

### 三、商业变现与合规避坑
- 权重许可红线：商业 CRO 或新药管线须核查代码与权重的双重许可，规避 AlphaFold 3 及受限社区权重的侵权风险。
- 物理幻觉与可合成性：AI 对接与生成易产生空间位阻冲突或不可合成结构，生产管线须串联 RDKit 物理校验、PAINS 过滤与合成可及性评分。
- 生物安全审查：公网部署蛋白质或分子生成服务时，须内置毒素蛋白、受控病原体及危险前体拦截机制。

## ⚡ 实操落地路线

1. 靶点情报与活性数据清洗：通过 ChEMBL Python Client、PubChem PUG REST 或 ChEMBL-MCP-Server 获取靶点已知活性配体（IC50/Ki），使用 RDKit 执行标准化脱盐、互变异构体归一化及 PAINS 警示子结构剔除。
2. 靶点与全原子结构建模：常规单蛋白或多聚体采用 ColabFold（MMseqs2 极速检索）获取三维构象；涉及小分子诱导契合、核酸或共价修饰的商业管线，调用 Boltz-2、Chai-1 或 Protenix 构建全原子复合物模型。
3. 大分子与小分子双轨生成：大分子结合剂走 RFdiffusion（功能骨架生成）→ ProteinMPNN（逆折叠序列设计）标准范式；小分子先导化合物优化采用 REINVENT 4，串联 DeepChem/TorchDrug QSAR 模型与 TDC ADMET 评分器。
4. 分子对接与亲和力联合重排：使用 DiffDock 进行未知口袋高通量盲对接采样，再通过 Boltz-2 联合复核三维结合姿态与结合亲和力，并强制经过 RDKit 空间位阻（Steric Clash）与合成可及性（SA Score）硬约束过滤。
5. 科研 Agent 编排与湿实验回流：借助 Biomni 协同文献证据核查、逆合成路线规划与生物安全审查，输出高优先级候选序列或分子清单交付湿实验（SPR/BLI/酶活测定），并将实测数据回流微调 OpenFold 或内部 QSAR 模型。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    subgraph DataLayer["生物活性与结构数据底座"]
        A1["ChEMBL API (靶点生物活性)"]
        A2["PubChem PUG REST (亿级化合物库)"]
        A3["TDC (ADMET 与标准评测集)"]
    end
    subgraph AgentLayer["AI 科研智能体与 MCP 协议层"]
        M1["Biomni (斯坦福生物医药科研 Agent)"]
        M2["ChEMBL-MCP-Server (MCP 工具网关)"]
        M1 --> M2 --> A1
        M1 --> A2
    end
    subgraph ProteinTrack["大分子管线：结构预测与从头设计"]
        P1["ESM3 / FAIR ESM (蛋白质语言表征)"]
        P2["RFdiffusion (3D 功能骨架生成)"]
        P3["ProteinMPNN (逆折叠序列设计)"]
        P4["ColabFold / OpenFold (高通量折叠复核)"]
        P1 --> P2 --> P3 --> P4
    end
    subgraph SmallMolTrack["小分子管线：表征、优化与盲对接"]
        S1["RDKit (分子清洗与化学描述符)"]
        S2["DeepChem / TorchDrug (性质与图学习建模)"]
        S3["REINVENT 4 (多目标强化学习分子生成)"]
        S4["DiffDock (扩散模型分子盲对接)"]
        A1 & A2 --> S1
        A3 --> S2
        S1 --> S2 --> S3 --> S4
    end
    subgraph AllAtomEval["全原子复合物与亲和力终审"]
        E1["Boltz-2 / Chai-1 / Protenix (可商用全原子复合物预测)"]
        E2["AlphaFold 3 (学术基准全原子参照)"]
        E3["物理位阻校验、可合成性过滤与湿实验交付"]
    end
    P4 --> E1 & E2
    S4 --> E1 & E2
    E1 & E2 --> E3
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**AlphaFold 3**](https://github.com/google-deepmind/alphafold3) | 全原子生物分子结构预测 | `GitHub Repo` | 必看核心 | ⭐ 8.93k<br><sub>2026-12-21</sub> | 诺奖团队 Google DeepMind 开源的第三代全原子生物分子结构与相互作用预测推理引擎，支持蛋白质、DNA、RNA、小分子配体及共价修饰的联合三维建模。<br><sub>💡 基于 Pairformer 与扩散架构（Diffusion Module）直接预测原始原子坐标，大幅提升蛋白-配体、蛋白-核酸及抗体-抗原复合物精度；需注意其模型权重仅限非商业学术研究申请…</sub> | `通过 git clone https://github.com/google-deepmind/alphafold3 获取推理管线，使用…` |
| 2 | [**Boltz (Boltz-1 & Boltz-2)**](https://github.com/jwohlwend/boltz) | 全原子结构与结合亲和力预测 | `GitHub Repo` | 必看核心 | ⭐ 4.40k<br><sub>2026-05-29</sub> | 首个在全原子生物分子结构预测精度上追平 AlphaFold 3 且完全开放商用许可的开源基础模型体系，Boltz-2 更进一步实现了结构与结合亲和力的联合预测。<br><sub>💡 代码与模型权重均采用极其宽松的 MIT 开源许可证，是工业界替代受限版 AlphaFold 3 的核心首选；Boltz-2 进一步支持蛋白-配体结合亲和力（Binding Affinity…</sub> | `执行 pip install boltz -U 安装，随后通过命令行 boltz predict input_path --use_msa…` |
| 3 | [**RDKit**](https://github.com/rdkit/rdkit) | 化学信息学底层引擎 | `Framework` | 必看核心 | ⭐ 3.77k<br><sub>2026-12-27</sub> | 全球化学信息学与 AI 小分子制药领域无可替代的开源基础设施，几乎所有分子机器学习框架、虚拟筛选管线与化学 Agent 均构建于 RDKit 之上。<br><sub>💡 C++ 高性能核心配合完善的 Python API，支持 SMILES/SMARTS/SDF/InChI 解析、Morgan 分子指纹、2D/3D 构象生成（ETKDG）、MMFF 力场优…</sub> | `生产环境直接执行 pip install rdkit 或 conda install -c conda-forge rdkit，通过 fr…` |
| 4 | [**RFdiffusion**](https://github.com/RosettaCommons/RFdiffusion) | 蛋白质骨架从头生成 | `GitHub Repo` | 必看核心 | ⭐ 3.17k<br><sub>2026-10-28</sub> | 华盛顿大学蛋白质设计研究所（Baker Lab）开源的蛋白质三维骨架生成扩散模型，彻底重塑了从头蛋白质设计（De Novo Protein Design）的工业级研发范式。<br><sub>💡 2024 诺贝尔化学奖得主 David Baker 实验室代表作，支持靶点结合蛋白（Binder）从头设计、功能基序脚手架搭建（Motif Scaffolding）及对称多聚体纳米结构生成…</sub> | `克隆仓库后配置 SE3-Transformer Conda 环境或使用官方 Docker，运行 ./scripts/run_inferen…` |
| 5 | [**ESM3 & ESMC (EvolutionaryScale)**](https://github.com/Biohub/esm) | 多模态蛋白质基础模型 | `GitHub Repo` | 必看核心 | ⭐ 3.06k<br><sub>2026-12-04</sub> | 由原 Meta FAIR 蛋白质团队创立的 EvolutionaryScale 推出的前沿生成式蛋白质语言模型体系，能够同时对蛋白质的序列、三维结构与功能进行联合推理与可编程生成。<br><sub>💡 ESM3 可跨越序列、三维结构与功能关键词进行多模态生成（曾成功生成与天然序列差异巨大的新型荧光蛋白 esmGFP）；ESMC 则专注于极高性价比的蛋白质表征提取。商用前需仔细核对具体模型…</sub> | `执行 pip install esm 安装新一代 SDK，通过 from esm.models.esm3 import ESM3 或 ES…` |
| 6 | [**ColabFold**](https://github.com/sokrypton/ColabFold) | 蛋白质高通量结构预测 | `Workflow` | 必看核心 | ⭐ 3.04k<br><sub>2026-12-27</sub> | 结合 MMseqs2 极速序列检索与 AlphaFold2/ESMFold 的开源高通量蛋白质结构预测工作流，是目前全球结构生物学实验室与制药团队使用率最高的折叠工具。<br><sub>💡 将多重序列比对（MSA）检索速度提升 40-60 倍，原生支持单体、同源/异源多聚体（AlphaFold2-multimer）、自定义模板及本地批量命令行（LocalColabFold）离…</sub> | `云端可直接运行官方 Google Colab Notebook；本地高通量部署可执行 pip install "colabfold[alp…` |
| 7 | [**ProteinMPNN**](https://github.com/dauparas/ProteinMPNN) | 蛋白质逆折叠与序列设计 | `GitHub Repo` | 必看核心 | ⭐ 1.95k<br><sub>2024-08-14</sub> | 基于消息传递图神经网络的蛋白质逆折叠（Inverse Folding）黄金标准工具，给定 RFdiffusion 等生成的三维骨架即可极速设计出能稳定折叠为该构象的氨基酸序列。<br><sub>💡 相比传统物理能量函数 Rosetta 设计速度快 200 倍以上，且大幅提高了设计蛋白在湿实验中的可溶性表达率与热稳定性，可锁定特定功能残基并对多链界面协同优化。</sub> | `无需复杂编译，仅需标准 PyTorch 环境即可运行 python protein_mpnn_run.py --pdb_path inpu…` |
| 8 | [**ChEMBL Web Services & Python Client**](https://github.com/chembl/chembl_webresource_client) | 药物生物活性数据库与 API | `Data/API` | 必看核心 | ⭐ 457<br><sub>2026-03-24</sub> | 欧洲生物信息研究所（EMBL-EBI）官方维护的 ChEMBL 药物生物活性数据库 Python 客户端与 REST API 接口，是构建靶点 SAR/QSAR 训练集最权威的真实实验数据源。<br><sub>💡 直连收录超 240 万种生物活性化合物与 2000 万条实验测定记录的 ChEMBL 数据库，内置本地缓存、惰性求值查询语法（类似 Django ORM）与并发批量拉取，无需编写底层 SQ…</sub> | `执行 pip install chembl_webresource_client，在 Python 中通过 new_client.acti…` |
| 9 | [**PubChem PUG REST API**](https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest) | 全球最大开放化学数据 API | `Data/API` | 必看核心 | —<br><sub>官方长期运营（公共领域免费开放）</sub> | 美国国立卫生研究院（NIH/NCBI）提供的 PubChem Power User Gateway（PUG）官方 RESTful 接口，为化学信息学管线与科研 Agent 提供全球最大规模的公共化合物属性与活性检索服务。<br><sub>💡 覆盖全球超 1.1 亿种化合物结构与数百万生物测定（BioAssay），通过语义化 URL 路径（/rest/pug/<input>/<operation>/<output>）支持名称/C…</sub> | `无需 API Key（需遵守每秒不超过 5 次请求的速率限制），直接发送 HTTPS 请求如 GET https://pubchem.nc…` |
| 10 | [**DeepChem**](https://github.com/deepchem/deepchem) | AI 分子机器学习框架 | `Framework` | 强烈推荐 | ⭐ 7.23k<br><sub>2026-08-20</sub> | 致力于普及生命科学与材料科学深度学习的开源 Python 平台，提供从分子特征工程、MoleculeNet 基准测试到图神经网络建模的一站式工具链。<br><sub>💡 内置 MoleculeNet 标准数据集加载器、数十种分子特征化器（Featurizers，涵盖图卷积、库仑矩阵、SMILES Tokenizer）及面向 ADMET、量子化学与蛋白质性质…</sub> | `执行 pip install deepchem（可选安装 PyTorch/JAX 扩展依赖），利用 dc.molnet.load_tox2…` |
| 11 | [**FAIR ESM (ESM-2 & ESMFold)**](https://github.com/Biohub/esm-archive) | 蛋白质语言模型 | `GitHub Repo` | 强烈推荐 | ⭐ 4.17k<br><sub>2024-02-07</sub> | Meta 基础人工智能研究院开源的经典蛋白质语言模型仓库，包含被广泛用作生物特征提取器的 ESM-2、免 MSA 快速折叠模型 ESMFold 及逆折叠模型 ESM-IF1。<br><sub>💡 ESMFold 完全抛弃耗时的多重序列比对（MSA），仅凭单条氨基酸序列即可在数秒内完成三维结构预测，比传统 MSA 管线快一个数量级以上，极其适合宏基因组暗物质筛查与突变扫描。</sub> | `通过 pip install fair-esm 安装经典包，在 PyTorch 中调用 esm.pretrained.esm2_t33_6…` |
| 12 | [**OpenFold**](https://github.com/aqlaboratory/openfold) | 可训练蛋白质结构预测底座 | `Framework` | 强烈推荐 | ⭐ 3.47k<br><sub>2025-12-16</sub> | 基于 PyTorch 完整复现并深度优化的可训练蛋白质结构预测框架，打破了原版 AlphaFold2 不可重训练的局限，是药企利用内部专有晶体数据微调模型的标准底座。<br><sub>💡 不仅提供推理管线，还完整开源了从零训练与微调代码，结合 DeepSpeed 与 FlashAttention 显著降低显存占用并支持超长序列；由多家跨国药企与科技巨头组成的 OpenFol…</sub> | `通过 Conda 环境与源码 scripts/install_third_party_dependencies.sh 部署，支持使用自有晶…` |
| 13 | [**Chai-1**](https://github.com/chaidiscovery/chai-lab) | 全原子生物分子结构预测 | `GitHub Repo` | 强烈推荐 | ⭐ 2.03k<br><sub>2026-11-19</sub> | Chai Discovery 推出的多模态生物分子结构预测基础模型，统一预测蛋白质、小分子、DNA、RNA 与共价修饰复合物，代码与权重均对商业应用开放。<br><sub>💡 支持免多重序列比对（Single-sequence / ESM 嵌入模式）下的高精度推理，同时支持输入实验约束（如交联质谱或已知表位接触约束）引导复合物折叠，Apache-2.0 许可允许…</sub> | `执行 pip install chai_lab 安装 Python 包，调用 chai_lab.chai1.run_inference 接…` |
| 14 | [**DiffDock**](https://github.com/gcorso/DiffDock) | 扩散模型分子盲对接 | `GitHub Repo` | 强烈推荐 | ⭐ 1.62k<br><sub>2025-05-02</sub> | MIT 团队提出的基于扩散生成模型的小分子-蛋白质盲对接（Molecular Docking）开创性开源工具，无需预先指定结合口袋即可快速采样高置信度配体结合姿态。<br><sub>💡 将分子对接重构为配体平移、旋转与扭转角流形上的生成扩散过程而非传统网格穷举搜索，在未知结合口袋的盲对接（Blind Docking）场景表现优异，并配备信心模型（Confidence Mo…</sub> | `配置包含 PyTorch Geometric 与 ESM 的 Conda 环境或使用官方 Docker，运行 python -m infe…` |
| 15 | [**Therapeutics Data Commons (TDC)**](https://github.com/mims-harvard/TDC) | AI 制药数据集与评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 1.31k<br><sub>2025-07-13</sub> | 哈佛医学院团队主导的贯穿新药研发全生命周期的 AI 就绪（AI-Ready）数据集、标准划分策略、分子生成 Oracle 与权威评测基准平台。<br><sub>💡 涵盖靶点识别、ADMET（吸收/分布/代谢/排泄/毒性）、药物-靶点相互作用（DTI）、药物协同作用与分子生成评分器（Oracles），强制提供符合制药真实泛化难度的分子骨架划分（Scaf…</sub> | `执行 pip install PyTDC，使用三行代码 from tdc.single_pred import ADME; data =…` |
| 16 | [**REINVENT 4**](https://github.com/MolecularAI/REINVENT4) | 小分子从头生成与多目标优化 | `GitHub Repo` | 强烈推荐 | ⭐ 943<br><sub>2026-12-17</sub> | 跨国药企阿斯利康（AstraZeneca）开源的生产级 AI 小分子生成设计框架，经过真实新药研发管线千锤百炼，是先导化合物多目标优化的标杆工程实现。<br><sub>💡 融合强化学习（RL）、迁移学习与课程学习，支持从头分子生成、骨架跃迁（Scaffold Hopping）、R 基团替换与 Linker 设计；采用声明式 TOML 配置灵活串联 QSAR、…</sub> | `克隆仓库创建 Python 3.10+ 环境并安装依赖后，通过 CLI 命令 reinvent -l run.log config.tom…` |
| 17 | [**Biomni**](https://github.com/snap-stanford/Biomni) | 生物医药通用科研 Agent | `Agent Skill` | 前沿追踪 | ⭐ 4.17k<br><sub>2026-12-28</sub> | 斯坦福大学 SNAP 实验室开源的通用生物医学 AI 智能体框架，能够自主规划并执行跨靶点组学分析、蛋白质结构探查与早期药物发现的复杂多步科研任务。<br><sub>💡 预集成超百种生物信息学、结构生物学、基因组学与化学信息学专业软件包与数据库查询能力，原生支持 MCP（Model Context Protocol）双向协议，既可调用外部科学工具也可自身作…</sub> | `克隆仓库配置 Conda 科学计算环境后，通过 from biomni.agent import A1 初始化通用生物医药智能体，支持多步…` |
| 18 | [**Protenix**](https://github.com/bytedance/Protenix) | 全原子生物分子结构预测 | `GitHub Repo` | 前沿追踪 | ⭐ 2.15k<br><sub>2026-09-21</sub> | 字节跳动 AI4Science 团队开源的 AlphaFold 3 级全原子生物分子结构预测与训练套件，提供完整的训练与推理框架及可商用开源权重。<br><sub>💡 不仅完整开放推理代码与全套训练管线，还围绕该底座构建了 PXDesign 等生物分子设计扩展能力，采用 Apache-2.0 许可证，适合需要自行在专有复合物数据上继续预训练的研发团队。</sub> | `支持 pip install protenix 快速安装，或拉取官方 Docker 镜像通过 protenix predict --inp…` |
| 19 | [**ChEMBL MCP Server**](https://github.com/Augmented-Nature/ChEMBL-MCP-Server) | 化学信息学 MCP 协议服务 | `MCP Server` | 前沿追踪 | ⭐ 89<br><sub>2025-12-21</sub> | 基于 Model Context Protocol 标准封装的 ChEMBL 药物生物活性数据库工具网关，让 AI 助手与科研智能体能够零幻觉地实时查询真实药化活性与靶点机制数据。<br><sub>💡 内置 20 余项结构化化学信息学工具，支持大模型通过自然语言精确查询靶点抑制剂、IC50/Ki 剂量反应曲线、药物作用机制（MoA）、ADMET 属性与 Tanimoto 结构相似度检索，…</sub> | `克隆仓库执行 npm install && npm run build，在 Claude Desktop、Cursor 或自定义 Agen…` |
| 20 | [**TorchDrug**](https://github.com/DeepGraphLearning/torchdrug) | 图神经网络与药物研发框架 | `Framework` | 进阶扩展 | ⭐ 1.59k<br><sub>2024-08-12</sub> | 由 Mila 研究院开源的 PyTorch 原生药物发现机器学习框架，专注于分子图神经网络（GNN）、蛋白质几何深度学习、逆合成分析与从头分子生成。<br><sub>💡 将分子与蛋白质统一抽象为原生 PyTorch 图数据结构，内置 GearNet（蛋白质几何图表示）、GCPN/GraphAF（分子生成）、逆合成反应预测及生物医学知识图谱推理模块。</sub> | `根据 PyTorch 与 CUDA 版本安装 torch-scatter 等依赖后执行 pip install torchdrug，使用模…` |
| 21 | [**Awesome-SBDD (Structure-Based Drug Design)**](https://github.com/zaixizhang/Awesome-SBDD) | 基于结构的药物设计精选集 | `Awesome List` | 进阶扩展 | ⭐ 153<br><sub>2025-09-01</sub> | 专注于基于靶点三维结构的 AI 药物设计（SBDD）高口碑开源文献与代码索引清单，全面覆盖三维口袋感知分子生成、分子对接与亲和力预测前沿工作。<br><sub>💡 系统梳理了三维口袋检测、分子对接（Docking）、基于靶点三维口袋的从头三维分子生成（Pocket-based 3D Generation，如 Pocket2Mol、TargetDiff…</sub> | `直接在线浏览 GitHub Markdown 索引，按子任务分类与年份快速检索对应顶会论文链接及官方开源代码仓库。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 全原子结构与结合亲和力一体化开源模型（如 Boltz-2 演进与 OpenFold3 正式权重）：突破静态构象预测，迈向接近自由能微扰（FEP）精度的工业级亲和力快速评估。
- [ ] 蛋白质动态构象系综（Conformational Ensembles）生成模型：从单一静态晶体结构走向变构调节、隐匿口袋（Cryptic Pockets）与热力学分布采样。
- [ ] 全原子协同从头设计（如 RFdiffusion All-Atom / PXDesign）：围绕小分子配体、金属离子或核酸靶点直接在原子精度上同步生成结合口袋骨架与侧链。
- [ ] 生命科学 MCP 协议生态与自主湿实验闭环（Self-Driving Labs）：以 Biomni 与 ChEMBL-MCP-Server 为代表的工具协议对接云端自动化合成与高通量筛选工作站。
- [ ] 跨尺度基因组-蛋白质组-化学扰动统一基础模型（如 ESM3 扩展生态）：打通序列进化、三维折叠结构与细胞级小分子药效响应表征。
- [ ] 合成可及性内生约束生成（Synthesizability-Constrained Generation）与生物安全护栏：将商业分子砌块与真实反应模板嵌入流匹配/扩散过程，从源头消除不可合成幻觉。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
