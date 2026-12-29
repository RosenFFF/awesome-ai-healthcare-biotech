# 08. 医疗垂直大模型、门诊语音自动写病历 (AI Scribe) 与评测

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=medical-llms-ai-scribe) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦开源医疗垂直大模型（MedGemma、OpenBioLLM、BioMistral、HuatuoGPT）、真实临床多轮评测基准（HealthBench、ACI-Bench、MedQA、CMB）以及门诊语音自动生成结构化 SOAP 病历与病案质控（MedASR、WhisperX、LangExtract、MedCAT、FHIR MCP）的全栈开源架构与落地指南。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **76,780** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、 跨行业信息差：从“医考刷榜”转向“环境临床智能 (ACI)”
跨界者常误以为医疗大模型的壁垒在于刷高执业医考（`MedQA`）选择题分数，实则临床最快变现的刚需是**环境临床智能（ACI）与病历内涵质控（CDI）**。医生近 40% 工时耗费在电子病历（EHR）录入与医保编码上。评测标准也已完成代际切换：`HealthBench` 与 `ACI-Bench` 不再迷信静态题库，而是考核多轮问诊追问、临床安全红线，以及口语医患对话转结构化 **SOAP 病历**（主诉、客观检查、评估、计划）的零幻觉还原度。

### 二、 生产级开源技术选型四层栈
生产级 AI Scribe 严禁“通用语音转写 + 裸大模型”直接上线，主流架构采用四层解耦：
1. **医疗 ASR 与角色分离**：通用 Whisper 易听错生僻药名与剂量，需结合 `MedASR` 增强医学术语识别，并用 `WhisperX` 完成词级时间戳与医患说话人分离。
2. **垂直基座与慢思考校验**：院内与端侧部署首选 `MedGemma`，中文复杂鉴别推理优选引入验证器强化学习的 `HuatuoGPT-o1`，兼顾低显存与循证准确性。
3. **溯源抽取与标准编码**：通过 `LangExtract` 将病历字段锚定回原对话字符区间，配合 `MedCAT` 映射至 `SNOMED-CT` / `ICD-10` 术语，根除虚构阳性体征。
4. **FHIR 互操作入库**：通过 `FHIR MCP Server` 连接 `Medplum` 或院内 HIS，经医生复核后写回。

### 三、 商业变现与合规避坑指南
- **变现路径**：海外诊所通行高客单价 SaaS 席位订阅；国内医疗机构则对**院内私有化一体机 + DRG/DIP 病案首页控费质控**付费最爽快，直接挂钩医保结算收益。
- **合规红线**：① **规避 SaMD 医疗器械注册泥潭**——产品严格定位为“临床文书起草与质控助手”，不越界下达自动处方，强制医生终审签字（Human-in-the-Loop）；② **数据不出域**——严守 HIPAA 或医院内网隔离要求，采用本地推理与原始录音阅后即焚机制。

## ⚡ 实操落地路线

1. 诊室音频采集与声学预处理：获取诊室双麦克风或阵列音频流，通过本地 VAD 静音裁剪与患者知情同意核验后送入院内推理节点
2. 医疗专用语音转写与角色分离：结合 MedASR（医学专有药名/术语增强）与 WhisperX（词级强制对齐 + 医患说话人分离），生成带毫秒时间戳的医患结构化对话流
3. SOAP 病历生成与原文溯源锚定：调用本地私有化部署的 MedGemma 或 HuatuoGPT-o1 生成分章节 SOAP 病历初稿，并由 LangExtract 将每项体征、用药剂量反向锚定至原对话字符偏移区间
4. 医学本体标准化与病案内涵质控（CDI）：利用 MedCAT 识别阴性排除、既往史与家族史修饰，自动映射 SNOMED-CT / ICD-10 标准编码并校验 DRG/DIP 必填要素与药物配伍禁忌
5. 医生在环复核与 FHIR 标准回写：在临床工作台呈现“病历草稿 + 原文高亮溯源证据”，经执业医师核对签字后，通过 FHIR MCP Server 写入 Medplum 或医院 HIS/EMR 系统并销毁临时音频

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["门诊医患问诊音频 (Audio Stream)"] --> B["医疗语音识别与角色分离 (MedASR + WhisperX)"]
    B --> C["带毫秒时间戳医患对话稿"]
    C --> D["医疗垂直大模型推理 (MedGemma / HuatuoGPT-o1)"]
    D --> E["结构化 SOAP 病历草稿"]
    C --> F["字符级原文溯源抽取 (LangExtract)"]
    E --> F
    F --> G["医学本体编码与阴阳性修饰质控 (MedCAT: SNOMED-CT / ICD-10)"]
    G --> H{"临床医生审阅与电子签章 (Human-in-the-Loop)"}
    H -->|"确认签发"| I["标准互操作落库 (FHIR MCP Server -> Medplum / HIS)"]
    H -->|"批注退回"| D
    E -.-> J["多维安全性与病历还原度评测 (HealthBench / ACI-Bench)"]
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**LangExtract (Google 溯源级临床文本结构化抽取库)**](https://github.com/google/langextract) | 病历结构化质控、FHIR 集成与生态目录 | `Framework` | 必看核心 | ⭐ 40.1k<br><sub>2026-12-23</sub> | Google 开源的带精确原文字符级溯源定位（Source Grounding）的结构化信息抽取 Python 库，广泛应用于门诊转写稿与非结构化病历中的用药、剂量、不良反应及体征防幻觉提取。<br><sub>💡 核心杀手锏为“精确源文本字符偏移锚定（Exact Character-Offset Source Grounding）”与交互式高亮校验可视化；原生优化超长住院病历分块并行抽取与严格 JS…</sub> | `pip install langextract，定义临床 SOAP 或用药抽取 Schema 与 Few-shot 示例，输出携带原文起止…` |
| 2 | [**WhisperX (词级时间戳与医患说话人分离引擎)**](https://github.com/m-bain/whisperX) | 门诊语音识别与自动写病历工作流 | `Framework` | 必看核心 | ⭐ 27.3k<br><sub>2026-12-24</sub> | 生产级开源门诊 AI Scribe 标配语音底座，在 faster-whisper 基础上融合音素强制对齐（Wav2Vec2）与 Pyannote 说话人分离，精准区分“医生提问”与“患者主诉”。<br><sub>💡 利用语音活动检测（VAD）预切分与批量推理实现 70 倍实时率高速转写，消除 Whisper 长音频幻觉与时间漂移，并通过声纹聚类精准区分诊室内的多方说话人角色。</sub> | `pip install whisperx，配置 Hugging Face pyannote 令牌后执行 whisperx audio.wa…` |
| 3 | [**MedGemma**](https://github.com/Google-Health/medgemma) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 必看核心 | ⭐ 1.76k<br><sub>2026-12-10</sub> | Google 推出的开放权重医疗多模态与临床文本基座大模型家族，针对电子病历（EHR）摘要、临床问答、影像报告解读及智能体工具调用深度优化。<br><sub>💡 依托 HAI-DEF 生态开源；支持复杂电子病历理解与 MedSigLIP 多模态医学影像解析；最新 MedGemma 2 引入原生工具调用、临床指南引用溯源及 26B MoE / E4B…</sub> | `通过 Hugging Face 加载 google/medgemma 系列权重，配合官方仓库 Jupyter Cookbook 使用 tr…` |
| 4 | [**HuatuoGPT-o1 (华佗慢思考医疗大模型)**](https://github.com/FreedomIntelligence/HuatuoGPT-o1) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 必看核心 | ⭐ 1.38k<br><sub>2025-01-20</sub> | 面向复杂临床鉴别诊断的开源医疗慢思考（o1 范式）推理大模型，通过医学验证器引导的长思维链显著降低临床幻觉并提升多步诊断准确率。<br><sub>💡 构建可验证的医学复杂临床问题与专用医学验证器（Medical Verifier），利用两阶段思维链搜索与强化学习（PPO）实现推理自纠错；提供基于 LLaMA-3.1 (8B/70B) 与…</sub> | `git clone https://github.com/FreedomIntelligence/HuatuoGPT-o1 后使用 vLL…` |
| 5 | [**MedQA (USMLE 多语种执业医师资格考试基准)**](https://github.com/jind11/MedQA) | 临床问答与自动病历评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 415<br><sub>2022-12-01</sub> | 源自美国（USMLE）与中国大陆/台湾地区国家执业医师资格考试真题的跨语种临床医学知识与病例推理经典基准。<br><sub>💡 涵盖英文（USMLE）、简体中文（MCMLE）与繁体中文共数万道多选题及配套医学教材检索语料库，要求模型结合患者症状描述、体征与化验指标做多跳病理推导。</sub> | `从 jind11/MedQA 或 lm-evaluation-harness 中的 medqa_4options 任务直接调用，评估基座模…` |
| 6 | [**MedASR (Google 医疗垂直自动语音识别模型)**](https://github.com/Google-Health/medasr) | 门诊语音识别与自动写病历工作流 | `GitHub Repo` | 必看核心 | ⭐ 149<br><sub>2026-06-11</sub> | Google Health 专为临床口述听写、放射科报告语音录入与门诊医患对话转写而微调的医疗领域专用自动语音识别（ASR）开放模型。<br><sub>💡 针对生僻化学药名、解剖学术语、计量单位（mg/mL/mcg）与临床缩写进行深度声学与词表优化，在医疗听写与医患自由对话上的词错率（WER）显著低于通用 Whisper 模型。</sub> | `参考 Google-Health/medasr 仓库中的快速入门 Notebook 加载 HAI-DEF 开放权重，作为门诊 AI Scr…` |
| 7 | [**ACI-Bench (门诊环境临床智能病历生成基准)**](https://github.com/wyim/aci-bench) | 临床问答与自动病历评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 91<br><sub>2026-01-28</sub> | 专为评测“门诊医患口语对话自动转写为结构化临床病历（SOAP Note）”而构建的环境临床智能（Ambient Clinical Intelligence）权威开源基准。<br><sub>💡 覆盖虚拟助医、诊室无感录音等多种问诊交互模式，直接对齐商业级 Nuance DAX 场景；配套被广泛用于 MEDIQA-Chat 与 MEDIQA-OE（医嘱提取）国际权威评测竞赛。</sub> | `克隆 wyim/aci-bench 获取完整医患对话转写稿、分章节 SOAP 参考病历及 ROUGE/BERTScore/MedCON 医…` |
| 8 | [**HealthBench (OpenAI 真实临床对话评测集)**](https://huggingface.co/datasets/openai/healthbench) | 临床问答与自动病历评测基准 | `Paper/Benchmark` | 必看核心 | —<br><sub>2025 发布 / 行业新黄金标准</sub> | OpenAI 联合全球 60 个国家 262 名执业医师打造的下一代开放式医疗多轮对话、临床安全性与信息追问完整性评测基准。<br><sub>💡 包含 5,000 组真实临床风格多轮对话与 48,000+ 条由专科医生逐案撰写的细粒度评分标准（Rubrics）；涵盖急诊分诊、信息追问（Context-seeking）、沟通共情及 H…</sub> | `从 Hugging Face 下载 openai/healthbench 数据集；官方参考评测脚本集成于 github.com/opena…` |
| 9 | [**OpenBioLLM (Llama-3-8B / 70B)**](https://huggingface.co/aaditya/OpenBioLLM-Llama3-70B) | 医疗垂直基座与推理大模型 | `Data/API` | 必看核心 | —<br><sub>2024 开源发布 / 经典生产基线</sub> | 基于 Meta Llama 3 深度领域自适应与 DPO 对齐的顶尖开源生物医学大模型，在 MedQA、MedMCQA 与临床文档摘要任务中表现优异。<br><sub>💡 采用高质量生物医学指令微调与 DPO 直接偏好对齐；在临床病历摘要、医学实体推理及 9 大生物医学评测基准平均分上长期位居同尺寸开源模型前列，提供 8B 与 70B 双版本。</sub> | `通过 transformers 或 vLLM 直接加载 Hugging Face 模型 ID：aaditya/OpenBioLLM-Lla…` |
| 10 | [**Meditron (7B / 70B)**](https://github.com/epfLLM/meditron) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 强烈推荐 | ⭐ 2.23k<br><sub>2024-04-10</sub> | 由 EPFL 团队研发、基于权威临床实践指南（Clinical Practice Guidelines）与 PubMed 全文持续预训练的开源医学基座大模型。<br><sub>💡 开放完整的临床实践指南数据集（Clinical Guidelines Corpus，涵盖 WHO、ICRC 等权威指南）与 Megatron-LLM 分布式训练管线，提供 7B 与 70B…</sub> | `克隆 epfLLM/meditron 获取预处理与微调脚本，通过 Hugging Face epfl-llm/meditron-70b 加…` |
| 11 | [**MedCAT (医疗概念标注与 SNOMED-CT/ICD 编码质控引擎)**](https://github.com/CogStack/MedCAT) | 病历结构化质控、FHIR 集成与生态目录 | `GitHub Repo` | 强烈推荐 | ⭐ 527<br><sub>2025-07-25</sub> | 源自英国 NHS 临床实践的旗舰级电子病历命名实体识别与链接（NER+L）工具，可将自由病历文本精准对齐至 SNOMED-CT、UMLS 与 ICD-10 标准医学本体。<br><sub>💡 支持无监督自学习医学同义词消歧与上下文状态修饰识别（Negation 阴性排除、Experiencer 家族史区分、Temporality 既往史判定），是病案首页编码质控（CDI）与防漏…</sub> | `pip install medcat，加载 UMLS 或 SNOMED-CT 模型包对 AI 生成的 SOAP 病历执行实体链接与阴阳性修…` |
| 12 | [**HuatuoGPT-II (华佗二代中文医疗大模型)**](https://github.com/FreedomIntelligence/HuatuoGPT-II) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 强烈推荐 | ⭐ 418<br><sub>2024-08-30</sub> | 采用创新“一阶段领域自适应协议”训练的高性能中文医疗对话与执业医考大模型，在中文临床问诊与中医/西医规范表述上极具优势。<br><sub>💡 突破传统“继续预训练+微调”两阶段割裂痛点，将海量中文医学百科、指南与医患真实问诊语料统一为单阶段领域自适应指令学习，提供 7B/13B/34B 多尺寸权重。</sub> | `通过仓库提供的 CLI / Web Demo 脚本或 vLLM 部署 FreedomIntelligence/HuatuoGPT2-13B…` |
| 13 | [**CMB (中文综合医疗大模型评测基准)**](https://github.com/FreedomIntelligence/CMB) | 临床问答与自动病历评测基准 | `Paper/Benchmark` | 强烈推荐 | ⭐ 259<br><sub>2025-03-27</sub> | 全面覆盖中国执业医护药技全科资格考试（CMB-Exam）与真实复杂临床病历多轮循证问诊（CMB-Clin）的中文医疗权威评测体系。<br><sub>💡 由 CMB-Exam（覆盖医师、护理、药学、医技及中医 28 万+ 考题）与 CMB-Clin（基于真实复杂住院病历的多轮临床诊疗问答与专家评价）双轨组成，精准契合中国医院规范。</sub> | `git clone https://github.com/FreedomIntelligence/CMB，按官方评测流水线执行零样本/少样…` |
| 14 | [**OpenScribe (本地优先开源门诊 AI Scribe)**](https://github.com/sammargolis/OpenScribe) | 门诊语音识别与自动写病历工作流 | `Workflow` | 强烈推荐 | ⭐ 247<br><sub>2026-10-29</sub> | 采用 MIT 许可证的轻量级开源临床 AI Scribe 完整工作流，结合 Whisper 语音转写与大模型提示工程，支持浏览器本地存储与结构化 SOAP 病历一键生成。<br><sub>💡 MIT 宽松开源协议；采用 Local-First 隐私设计，支持诊室实时录音、暂停续录、自定义科室病历模板（全科/专科 SOAP、H&P、出院小结）以及云端/本地推理后端灵活切换。</sub> | `克隆仓库后配置环境变量与本地/合规签名 BAA 模型接口，通过 npm install && npm run dev 快速启动门诊病历采集…` |
| 15 | [**PriMock57 (初级保健门诊音频与 SOAP 病历配对集)**](https://github.com/babylonhealth/primock57) | 临床问答与自动病历评测基准 | `Data/API` | 强烈推荐 | ⭐ 129<br><sub>2022-11-16</sub> | 包含 57 场模拟全科门诊问诊原始录音音频、逐句人工精确转写稿及医生撰写的对应临床 SOAP 病历的端到端多模态评测数据集。<br><sub>💡 极为稀缺地同时开源“双声道医患语音 .wav + 词级时间对齐人工转写 + 接诊医生亲笔撰写的临床评估病历 + 患者症状核对表”，可直接测试 ASR 识别误差向 SOAP 病历传导的真实影…</sub> | `克隆仓库并通过音频下载脚本拉取双声道录音与 TextGrid 时间戳标注，用于端到端测试 Whisper/MedASR + LLM 写病历…` |
| 16 | [**BioMistral**](https://github.com/BioMistral/BioMistral) | 医疗垂直基座与推理大模型 | `GitHub Repo` | 强烈推荐 | ⭐ 82<br><sub>2024-06-20</sub> | 基于 Mistral-7B 并在大规模 PubMed Central 医学文献上继续预训练与模型融合（Model Merging）的轻量级Apache-2.0开源医疗大模型。<br><sub>💡 在 PubMed Central 开放语料上持续预训练；首创在生物医学领域系统验证量化（AWQ/GGUF）与模型融合（DARE/TIES/SLERP）策略，支持 8 种多语言医学评测。</sub> | `支持通过 Hugging Face 加载 BioMistral/BioMistral-7B，或使用 llama.cpp / Ollama…` |
| 17 | [**Open Medical-LLM Leaderboard**](https://huggingface.co/spaces/openlifescienceai/open_medical_llm_leaderboard) | 临床问答与自动病历评测基准 | `Platform` | 强烈推荐 | —<br><sub>持续动态更新</sub> | 由 Open Life Science AI 联合 Hugging Face 运营的开源医疗大模型标准化横向对比排行榜，追踪全球开源医疗权重真实能力演进。<br><sub>💡 统一汇总 MedQA、MedMCQA、PubMedQA 及 MMLU 临床医学/解剖学/药理学等九大子集得分，支持按模型参数量、量化精度、开源许可证筛选对比，有效防止各厂商自选指标刷榜。</sub> | `访问 Hugging Face Space 在线筛选医疗基座选型，或提交自定义微调权重触发自动化标准化后台评测。` |
| 18 | [**ScribeAId OSS (流式自托管临床语音写病历系统)**](https://github.com/ReportAId/scribeaid-oss) | 门诊语音识别与自动写病历工作流 | `GitHub Repo` | 前沿追踪 | ⭐ 16<br><sub>2026-12-10</sub> | 面向诊所与医院私有化自托管设计的模块化开源临床 AI Scribe 平台，支持 WebSocket 实时录音流转写与可插拔医疗语音/大模型后端。<br><sub>💡 基于 WebSocket 实现诊室近实时流式音频传输与转写；解耦 STT 层（兼容 Whisper / MedWhisper）与 LLM 摘要层（兼容 Ollama / vLLM 本地医疗…</sub> | `使用仓库提供的 Docker Compose 编排文件一键拉起前后端与本地兼容 OpenAI 接口的语音/大模型服务，实现数据不出院的私有…` |
| 19 | [**PyHealth (医疗电子病历纵向建模与数据质控工具箱)**](https://github.com/sunlabuiuc/PyHealth) | 病历结构化质控、FHIR 集成与生态目录 | `Framework` | 进阶扩展 | ⭐ 1.74k<br><sub>2026-12-28</sub> | 专为临床 AI 打造的端到端 Python 深度学习与数据验证工具包，原生支持 MIMIC-III/IV、eICU 与 OMOP-CDM 等主流电子病历标准模型。<br><sub>💡 内置统一的患者纵向就诊事件数据结构，支持 ICD/NDC/ATC 跨医疗编码体系自动映射转换、药物相互作用（DDI）预警核查及再入院/死亡风险预测建模。</sub> | `pip install pyhealth，加载结构化后的门诊/住院电子病历流，执行跨编码字典标准化校验与药物不良配伍安全质控。` |
| 20 | [**Awesome Medical LLMs and Agents**](https://github.com/ZJU4HealthCare/Awesome-Medical-LLMs-and-Agents) | 病历结构化质控、FHIR 集成与生态目录 | `Awesome List` | 进阶扩展 | ⭐ 2<br><sub>2026-09-19</sub> | 由浙江大学智慧医疗团队持续维护的医疗垂直大模型、多智能体协同会诊（Multi-Agent Clinical Workflows）及电子病历质控全景开源资源目录。<br><sub>💡 按基座大模型、多智能体医院模拟（Agent Hospital）、临床工作流自动化、EHR 决策支持、多模态影像报告与伦理安全评测结构化编排，更新极快。</sub> | `作为医疗 AI 架构调研与论文追踪索引库查阅，结合业务场景筛选专科预训练语料与评测集。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 端侧离线多模态 AI Scribe：基于 MedGemma 2 E4B（LiteRT-LM）与本地量化 MedASR 的全离线诊室平板/工牌方案，彻底消除医院云端传输隐私顾虑
- [ ] 医嘱自动提取与预下单 Agent（Order Extraction）：从门诊医患对话中自动提取检验、检查、处方草稿并通过 FHIR MCP Server 推送至 HIS 待签队列（参考 MEDIQA-OE 竞赛演进）
- [ ] 实时病历内涵质控（Real-time CDI）与医保 DRG/DIP 协同：在写病历同时实时校验诊断依据完整性与 ICD-10 编码合规性，辅助减少医保拒付与漏编
- [ ] 基于评分细则（Rubric-based）的临床智能体动态评测：效仿 OpenAI HealthBench，将多轮追问主动性、临床危险红旗征象拦截纳入院内上线准入测试
- [ ] 多语种与方言门诊声学鲁棒性：针对老年患者口音、中英夹杂药名缩写的端到端语音-病历联合微调（Speech-to-SOAP Audio LLM）
- [ ] 计算机操作智能体（Clinical CUA）与传统封闭 HIS 兼容：针对无开放 FHIR 接口的老旧院内系统，结合受控 UI 自动化与审计日志完成病历回填

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
