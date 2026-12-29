# 07. 开源电子病历 (EMR/HIS)、HL7 FHIR 标准与医疗互操作

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-healthcare-biotech/#cat=fhir-ehr-opensource) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖现代开源无头医疗开发平台（Medplum）、企业级 HL7 FHIR 服务器（HAPI FHIR、Microsoft FHIR、LinuxForHealth）、主流开源电子病历与医院信息系统（OpenEMR、OpenMRS、Bahmni、GNU Health、Frappe Health）、轻量级 DICOM 影像生态（Orthanc + OHIF）以及 SMART on FHIR、Mirth 互操作引擎与临床 AI MCP 工具链。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **22,632** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、跨行业核心信息差：从“封闭单体 HIS”到“无头临床数据底座（Headless CDR）”
跨界团队切入数字医疗时，最常见的误区是试图自研一套“包罗万象的传统关系表医院管理系统”，却低估了临床数据高度异构与院内信息孤岛的阻力：全球超 90% 的存量医院核心数据仍锁定在老旧的 HL7 v2 管道分隔消息、C-CDA 文档与独立 PACS 影像库中。当前全球医疗软件架构的最大结构性红利，是由强监管互操作法案（如美国《21世纪治愈法案》强制认证的 USCDI/FHIR API、欧盟 EHDS 欧洲健康数据空间）驱动的**“前后台解耦”**——以 **HL7 FHIR** 作为标准 RESTful 临床资源总线，配合 **SMART on FHIR**（基于 OAuth2/OIDC 的上下文启动规范）构建“电子病历内的 App Store”。掌握这一架构范式，第三方医疗 AI、数字疗法（DTx）与专科 SaaS 无需推翻院内既有 Epic、Cerner 或传统 HIS，即可合规嵌入医生诊疗工作台。

### 二、技术选型矩阵：按业务形态精准落子
1. **现代医疗 SaaS、远程医疗与临床 AI 创业**：首选 **Medplum**（TypeScript/React 无头 FHIR 原生平台，内置 SMART 鉴权、临床 UI 组件库与服务端 Bots 自动化），研发周期较从零自建缩短 70% 以上；重度 Java 企业生态或微软云客户则分别选用 **HAPI FHIR JPA Server** 与 **Microsoft FHIR Server**。
2. **实体诊所、民营医院与公卫网络落地**：门诊及需要美国医保合规计费场景首选通过 ONC 认证的 **OpenEMR**；追求现代低代码二开与业财药房 ERP 一体化的民营连锁医疗优选 **Frappe Health**；国家级公卫慢病管理或中低收入地区全院级部署则采用 **OpenMRS + Bahmni** 组合或融合社会健康决定因素（SDoH）的 **GNU Health**。
3. **遗留系统破壁与医学影像融合**：院内落地必须在前端架设 **NextGen Connect (Mirth)** 将 HL7 v2（ADT/ORU）实时清洗转换为 FHIR 资源；影像侧采用 **Orthanc + OHIF Viewer** 通过 DICOMweb 构建轻量云 PACS，并以 FHIR `ImagingStudy` 资源实现图文病历联动。

### 三、商业变现与致命合规避坑指南
- **警惕 GPL/AGPL 开源传染雷区**：`OpenEMR`、`GNU Health`、`Orthanc`、`Frappe Health` 均采用 **GPL-3.0**，`Bahmni` 部分模块涉及 **AGPL-3.0**。商业闭源 SaaS 或医疗器械软件（SaMD）严禁直接修改其源码并耦合分发；商业底座应优先基于 **Apache-2.0 / MIT** 项目（如 `Medplum`、`HAPI FHIR`、`Microsoft FHIR`、`OHIF`），或通过标准 FHIR REST / DICOMweb 网络协议对 GPL 组件实施严格的独立进程隔离。
- **零 PHI 研发铁律与临床大模型防幻觉**：开发与压测期严禁使用脱敏不彻底的真实患者数据，必须采用 **Synthea** 生成零隐私风险合成病历；在引入 **FHIR MCP Server** 让大模型读写临床数据时，必须叠加 SMART Scopes 最小权限控制、`fhir.resources`（Pydantic）与 FSH Profile 强校验，并全程落盘 FHIR `AuditEvent` 审计日志，以满足 HIPAA、GDPR 及医疗器械临床合规审查。

## ⚡ 实操落地路线

1. 步骤 1：临床数据契约与 Profile 建模 — 依据目标区域医疗互操作标准（如 US Core 或 IPS 国际患者摘要），使用 FHIR Shorthand 编译器（FHIR/sushi）编写自定义 Profile、Extension 与术语值集（ValueSet），锁定统一临床数据标准。
2. 步骤 2：零 PHI 合成数据沙箱初始化 — 使用 Synthea 批量生成目标病种全生命周期合成患者 FHIR R4 数据集，导入容器化部署的 Medplum 或 HAPI FHIR JPA Server，确保研发与压测阶段完全隔离真实患者隐私数据。
3. 步骤 3：院内异构系统清洗与影像多模态集成 — 部署 NextGen Connect（Mirth）接管遗留 HIS/LIS 的 HL7 v2 消息流并实时映射为 FHIR 资源；同时部署 Orthanc + OHIF Viewer 构建 DICOMweb 影像服务，通过 FHIR ImagingStudy 关联临床记录。
4. 步骤 4：SMART on FHIR 上下文嵌入与业务交付 — 借助 smart-on-fhir/client-js 与 smart-launcher-v2 联调 OAuth2/OIDC 临床工作站内嵌启动流程，或基于 OpenEMR / Frappe Health 快速定制面向医护与患者的业务终端。
5. 步骤 5：受控临床 AI 接入与合规审计加固 — 通过受限 Scope 的 FHIR MCP Server 与 Python fhir.resources（Pydantic 强类型校验）桥接临床辅助决策智能体，核查 GPL/Apache 许可证隔离边界并开启全链路 FHIR AuditEvent 审计日志。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Legacy["院内遗留系统与设备层"]
        HIS["传统 EMR/HIS (HL7 v2 / CDA)"]
        LIS["开源检验系统 (OpenELIS Global 2)"]
        Modalities["影像设备 CT/MR (DICOM)"]
    end
    subgraph Interop["互操作清洗与影像网关"]
        Mirth["NextGen Connect (Mirth ESB)"]
        Orthanc["Orthanc Server (轻量 PACS / DICOMweb)"]
        Synthea["Synthea (零PHI合成人群生成)"]
    end
    subgraph Core["现代开源 FHIR CDR 与 EMR 核心底座"]
        CDR["无头 FHIR 平台 (Medplum / HAPI / MS FHIR)"]
        OpenHIS["一体化开源 HIS (OpenEMR / OpenMRS / Bahmni / Frappe)"]
        SUSHI["FHIR SUSHI (FSH Profile 规范编译)"]
    end
    subgraph Apps["SMART 应用与临床 AI 智能体层"]
        SMART["SMART on FHIR 临床插件 (client-js)"]
        OHIF["OHIF Viewer (零客户端 Web 阅片)"]
        MCP["临床 AI Agent (WSO2 FHIR MCP + Pydantic 校验)"]
    end
    HIS --> Mirth
    LIS --> Mirth
    Mirth --> CDR
    Synthea --> CDR
    SUSHI --> CDR
    CDR <--> OpenHIS
    Modalities --> Orthanc
    Orthanc --> OHIF
    Orthanc -.->|"FHIR ImagingStudy 关联"| CDR
    CDR -->|"OAuth2 / SMART Launch"| SMART
    CDR -->|"受控 CapabilityStatement"| MCP
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**OpenEMR**](https://github.com/openemr/openemr) | 开源电子病历与医院信息系统 (EMR/HIS) | `Platform` | 必看核心 | ⭐ 5.74k<br><sub>2026-12-29</sub> | 全球装机量最大的全功能开源电子健康档案（EHR）与诊所运营管理系统之一，广泛服务于全球中小型医疗机构、专科诊所与医学教学培训。<br><sub>💡 极少数获得美国 ONC Health IT 完整认证的开源 EHR 系统；内置门诊排班、电子处方、美国及多国医保账单结算、多语言患者门户，并原生集成标准 FHIR R4 与 SMART o…</sub> | `提供官方 openemr/openemr Docker 镜像与 AWS CloudFormation 模板，支持 LAMP/LEMP 环境…` |
| 2 | [**Medplum**](https://github.com/medplum/medplum) | FHIR 服务器与无头临床数据底座 | `Platform` | 必看核心 | ⭐ 2.90k<br><sub>2026-12-29</sub> | 现代开源无头（Headless）医疗开发平台与 FHIR 原生临床数据仓库（CDR），专为快速构建定制化电子病历、远程医疗、AI 辅助诊断及实验室互操作应用而设计。<br><sub>💡 TypeScript/React 全栈 FHIR 原生无头医疗底座；内置 SMART-on-FHIR/OAuth2 身份服务、开箱即用临床 UI 组件库与服务端事件驱动自动化脚本（Bots…</sub> | `支持 Docker Compose 一键自托管部署，或通过 npm 安装 @medplum/core、@medplum/react 快速构…` |
| 3 | [**HAPI FHIR**](https://github.com/hapifhir/hapi-fhir) | FHIR 服务器与无头临床数据底座 | `Framework` | 必看核心 | ⭐ 2.47k<br><sub>2026-12-22</sub> | Java 生态事实标准的开源 HL7 FHIR 核心开发框架与 API 实现库，由 Smile Digital Health 主导维护，支撑全球众多国家级健康信息交换平台与商业 EHR 底层。<br><sub>💡 全球医疗软件工业界应用最广泛的 Java FHIR 参考实现；完整覆盖 DSTU2、STU3、R4、R4B、R5 数据模型、Profile 验证器、术语服务与拦截器扩展机制。</sub> | `通过 Maven/Gradle 引入 ca.uhn.hapi.fhir 核心依赖，在 Java/Kotlin 微服务中实现强类型 FHIR…` |
| 4 | [**OpenMRS Core**](https://github.com/openmrs/openmrs-core) | 开源电子病历与医院信息系统 (EMR/HIS) | `Platform` | 必看核心 | ⭐ 2.04k<br><sub>2026-12-28</sub> | 全球公共卫生与数字医疗领域最具影响力的模块化开源电子病历平台核心引擎，在数十个国家的国家级初级卫生保健、HIV/结核病及慢病纵向追踪网络中大规模运行。<br><sub>💡 独创基于临床概念字典（CIEL Concept Dictionary）驱动的可扩展数据模型，无需频繁修改数据库表结构即可适配新病种；新一代 OpenMRS 3 采用现代微前端（Microf…</sub> | `通过 OpenMRS SDK 或官方 Docker Compose 启动 openmrs-core 后端与 O3 微前端发行版，按需挂载临…` |
| 5 | [**NextGen Connect (Mirth Connect)**](https://github.com/nextgenhealthcare/connect) | SMART on FHIR 与医疗集成互操作引擎 | `Platform` | 必看核心 | ⭐ 1.23k<br><sub>2026-09-17</sub> | 医疗行业应用最广泛的开源跨协议临床消息集成引擎（医疗 ESB），是打通医院封闭遗留 HIS/LIS 系统与现代云端 FHIR 数据底座的核心桥梁。<br><sub>💡 被全球医院信息科誉为“医疗互操作瑞士军刀”；内置可视化通道编排与 JavaScript/Java 转换脚本引擎，支持 MLLP、TCP、HTTP、数据库连接器，可将传统院内 HL7 v2（…</sub> | `通过官方安装包或 nextgenhealthcare/connect Docker 镜像部署服务端，利用 Administrator 客户…` |
| 6 | [**SMART on FHIR JavaScript Client (fhirclient)**](https://github.com/smart-on-fhir/client-js) | SMART on FHIR 与医疗集成互操作引擎 | `Framework` | 必看核心 | ⭐ 358<br><sub>2026-11-17</sub> | SMART Health IT 官方维护的 JavaScript/TypeScript 核心客户端 SDK，是开发跨厂商可插拔临床决策支持（CDS）与医生工作站嵌入式微应用的必备库。<br><sub>💡 完整实现 SMART App Launch（EHR 院内上下文启动与 Standalone 独立启动）OAuth2/OIDC 协议握手；屏蔽不同商业 EHR（Epic、Oracle Cer…</sub> | `通过 npm install fhirclient 安装，在前端或服务端调用 FHIR.oauth2.authorize() 与 FHIR…` |
| 7 | [**Synthea Patient Population Simulator**](https://github.com/synthetichealth/synthea) | 开发建模、合成数据与移动端工具链 | `Data/API` | 强烈推荐 | ⭐ 3.54k<br><sub>2026-12-28</sub> | MITRE 机构开源的高保真合成患者人群与全生命周期电子病历生成器，是全球医疗互操作测试、FHIR 服务器性能压测与医疗 AI 算法预验证的标准数据引擎。<br><sub>💡 基于真实医学统计发病率、临床诊疗指南状态机与人口普查数据模拟患者从出生到死亡的完整就诊轨迹；可直接批量输出符合 US Core 等规范的 FHIR R4、C-CDA 与 CSV 数据，彻底…</sub> | `使用 Java 命令行运行 ./run_synthea -p 1000 即可在本地按州县人口分布一键生成上千名虚拟患者的全生命周期 FHI…` |
| 8 | [**Microsoft FHIR Server**](https://github.com/microsoft/fhir-server) | FHIR 服务器与无头临床数据底座 | `GitHub Repo` | 强烈推荐 | ⭐ 1.41k<br><sub>2026-12-29</sub> | 微软开源的 .NET / C# 企业级 HL7 FHIR 服务器实现，针对大规模云原生临床数据持久化、高并发检索与医疗安全合规场景深度优化。<br><sub>💡 Azure Health Data Services 的开源核心引擎；采用分层可插拔架构，支持 SQL Server 与 Cosmos DB 双存储后端、企业级 RBAC 权限管控、SMA…</sub> | `支持通过 Docker 容器本地运行，或利用官方提供的 ARM/Bicep 模板一键部署至 Microsoft Azure 云环境并集成…` |
| 9 | [**Frappe Health (Marley)**](https://github.com/earthians/marley) | 开源电子病历与医院信息系统 (EMR/HIS) | `GitHub Repo` | 强烈推荐 | ⭐ 570<br><sub>2026-12-29</sub> | 基于 Python/JS Frappe 框架与 ERPNext 生态打造的现代开源医院与连锁诊所运营系统（HIS/EMR），兼具清爽现代 Web 交互与强大的业财一体化能力。<br><sub>💡 原生构建于 Frappe 低代码元数据框架与 ERPNext 之上；开箱涵盖门诊/住院床位管理、临床路径与护理记录、检验影像开单、耗材供应链及集团化多院区财务核算，自定义表单与二开效率极高。</sub> | `在 Frappe Bench 环境中执行 bench get-app health 与 bench --site [sitename] i…` |
| 10 | [**HAPI FHIR JPA Server Starter**](https://github.com/hapifhir/hapi-fhir-jpaserver-starter) | FHIR 服务器与无头临床数据底座 | `GitHub Repo` | 强烈推荐 | ⭐ 553<br><sub>2026-12-28</sub> | HAPI FHIR 官方提供的开箱即用企业级 FHIR JPA 服务器启动工程，无需从零编写持久层即可快速部署符合 HL7 规范的临床数据中心。<br><sub>💡 基于 Spring Boot 与 JPA 的生产级 FHIR Server 工程样板；原生支持 PostgreSQL/MySQL 等关系数据库持久化、复杂链式搜索、CQL 临床质量语言评估…</sub> | `使用官方 Docker 镜像 hapiproject/hapi:latest 或通过 Maven Spring Boot 配置 appli…` |
| 11 | [**Bahmni HIS (Docker Distribution)**](https://github.com/Bahmni/bahmni-docker) | 开源电子病历与医院信息系统 (EMR/HIS) | `Platform` | 强烈推荐 | ⭐ 49<br><sub>2026-12-24</sub> | 由 Thoughtworks 发起并由社区联盟维护的开源一体化医院信息系统（HIS）发行版，专为中小型医院与资源受限地区提供覆盖“挂号-诊疗-检验-影像-收费”全闭环的数字底座。<br><sub>💡 避免重复造轮子的经典集成范式：将 OpenMRS（临床病历）、OpenELIS（医学检验 LIS）、Odoo（医院收费、药房库存与财务 ERP）和 dcm4chee/Orthanc（影像…</sub> | `克隆 Bahmni/bahmni-docker 仓库，选择 bahmni-lite（诊所轻量版）或 bahmni-standard（医院标…` |
| 12 | [**SMART App Launcher v2**](https://github.com/smart-on-fhir/smart-launcher-v2) | SMART on FHIR 与医疗集成互操作引擎 | `Workflow` | 强烈推荐 | ⭐ 37<br><sub>2025-05-19</sub> | SMART on FHIR 官方提供的 EHR 应用启动仿真沙箱与测试工作流引擎，用于在研发阶段全真模拟电子病历内嵌应用的上下文授权与安全启动流程。<br><sub>💡 无需对接真实医院繁琐的开发者沙箱审批，即可在本地或云端完整仿真医生角色（Practitioner）、患者角色（Patient）、选定就诊记录（Encounter）及各类 SMART v1/…</sub> | `可使用官方在线沙箱 launch.smarthealthit.org，或通过 Docker 本地启动 smart-launcher-v2…` |
| 13 | [**GNU Health**](https://www.gnuhealth.org/) | 开源电子病历与医院信息系统 (EMR/HIS) | `Platform` | 强烈推荐 | —<br><sub>Active (GPL-3.0)</sub> | 屡获联合国与世界卫生组织认可的自由软件医院信息系统与公共卫生管理平台，适用于公立医院网络、区域流行病学监测及精准医学档案管理。<br><sub>💡 基于 Python 与 Tryton 企业级框架构建；突破传统院内诊疗局限，将医院管理（HIS）、个人电子病历、实验室管理与人类基因组学（精准医学）及健康社会决定因素（SDoH）深度统一在…</sub> | `从 gnuhealth.org 或 Codeberg 官方源获取安装包，支持基于 PostgreSQL 与 Tryton 服务端/客户端架…` |
| 14 | [**WSO2 FHIR MCP Server**](https://github.com/wso2/fhir-mcp-server) | 医疗 AI 智能体互操作与生态索引 | `MCP Server` | 前沿追踪 | ⭐ 145<br><sub>2026-11-06</sub> | 企业级集成厂商 WSO2 开源的 HL7 FHIR Model Context Protocol（MCP）服务器，为临床 AI 智能体提供安全连接底层 FHIR 电子病历 API 的标准化上下文工具桥接层。<br><sub>💡 遵循 Anthropic 发起的 Model Context Protocol（MCP）开放标准，动态解析目标 FHIR 服务器的 CapabilityStatement 与资源端点，使大…</sub> | `配置目标 FHIR Server 基础 URL 与 OAuth2/Bearer 访问令牌后，挂载至支持 MCP 协议的 AI 客户端或企业…` |
| 15 | [**fhir.resources (Python Pydantic Models)**](https://github.com/nazrulworld/fhir.resources) | 开发建模、合成数据与移动端工具链 | `GitHub Repo` | 进阶扩展 | ⭐ 549<br><sub>2026-12-15</sub> | Python 医疗数据工程与临床 AI 生态最主流的 HL7 FHIR 强类型数据模型库，借助 Pydantic 实现对全量 FHIR 资源的高性能序列化与结构合规性校验。<br><sub>💡 基于 Pydantic 构建完整强类型 Python 数据类，同时覆盖 FHIR R5、R4B、R4 与 STU3；支持必填项、基数、正则与嵌套编码结构的毫秒级自动校验，非常适合作为医疗大…</sub> | `执行 pip install fhir.resources 安装，在 Python 代码中按需导入 from fhir.resources…` |
| 16 | [**LinuxForHealth FHIR Server**](https://github.com/LinuxForHealth/FHIR) | FHIR 服务器与无头临床数据底座 | `GitHub Repo` | 进阶扩展 | ⭐ 378<br><sub>2024-04-18</sub> | LinuxForHealth 基金会托管的企业级高性能 Java HL7 FHIR 服务器（前身为 IBM FHIR Server），专注于大规模健康数据交换与严格规范校验。<br><sub>💡 源自 IBM Watson Health 团队打磨的高性能模块化 Java FHIR 服务器；具备极高标准的 FHIR R4/R4B 规范一致性、自定义 SearchParameter 动…</sub> | `拉取官方容器镜像并通过 Kubernetes Helm Charts 部署，支持 PostgreSQL 持久化后端与细粒度多租户配置。` |
| 17 | [**OpenELIS Global 2**](https://github.com/DIGI-UW/OpenELIS-Global-2) | 开源电子病历与医院信息系统 (EMR/HIS) | `GitHub Repo` | 进阶扩展 | ⭐ 328<br><sub>2026-12-29</sub> | 由华盛顿大学数字健康团队主导维护的企业级开源临床实验室信息管理系统（LIS/LIMS），广泛用于国家级参比实验室与医院检验科互操作网络。<br><sub>💡 采用 Java Spring 与 React 重构的现代化临床检验系统；内置检验标本条码追踪、自动化仪器双向通信接口、质控规则校验，并原生支持基于 HL7 FHIR R4 的远程医嘱接收与…</sub> | `通过仓库内置的 docker-compose 配置一键拉起后端、React 前端、PostgreSQL 数据库与 FHIR 交换组件。` |
| 18 | [**FHIR Shorthand SUSHI Compiler**](https://github.com/FHIR/sushi) | 开发建模、合成数据与移动端工具链 | `Framework` | 进阶扩展 | ⭐ 194<br><sub>2026-12-21</sub> | HL7 官方认证的 FHIR Shorthand（FSH）领域特定语言编译器，大幅降低编写国家级、区域级或专科级 FHIR 实施指南（Implementation Guides）与临床数据约束模型的门槛。<br><sub>💡 将原本需要数千行复杂嵌套 JSON/XML 描述的 FHIR StructureDefinition、Extension、ValueSet 简化为极易进行 Git 版本控制与同行评审的声明…</sub> | `通过 npm install -g fsh-sushi 全局安装，在项目目录执行 sushi init 与 sushi build 即可编…` |
| 19 | [**Awesome FHIR**](https://github.com/fhir-fuel/awesome-FHIR) | 医疗 AI 智能体互操作与生态索引 | `Awesome List` | 进阶扩展 | ⭐ 146<br><sub>2024-04-20</sub> | GitHub 社区维护的高质量 HL7 FHIR 开源生态全景导航清单，汇集了全球主流开源 FHIR 服务端、开发工具包、公开测试端点与学习指南。<br><sub>💡 按开源 FHIR 服务器、多语言客户端 SDK（Java/.NET/JS/Python/Go/Rust）、SMART on FHIR 工具、验证器、公共测试沙箱及云厂商托管服务分类整理，适…</sub> | `在线浏览 GitHub Markdown 索引目录，结合项目活跃度与开源协议筛选所需技术栈组件。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] FHIR R5 与 R6 规范演进及跨版本平滑迁移：追踪 HL7 FHIR R6 核心资源成熟度固化与存量 R4 系统向 R5 SubscriptionTopic 事件驱动架构的无损迁移工具链。
- [ ] FHIR 原生 MCP Server 与受控临床 Agent 编排：关注遵循 SMART Backend Services 鉴权与 FHIR AuditEvent 可追溯规范的医疗级 MCP 协议实现，防范大模型越权读写与结构化幻觉。
- [ ] SQL-on-FHIR v2 与真实世界数据（RWD）湖仓一体：追踪 HL7 官方 ViewDefinition 扁平化投影标准与 Bulk Data $export 在临床科研队列筛选、药物警戒与医保精算中的规模化普及。
- [ ] openEHR 与 HL7 FHIR 双核互补架构：关注以 openEHR 承担院内高复杂度纵向临床原型持久化、以 HL7 FHIR 承担跨机构 REST API 交换的新一代大型医院核心系统重构范式。
- [ ] DICOMweb + FHIR ImagingStudy 多模态 AI 闭环：追踪 Orthanc、OHIF 与医学影像推理流水线通过 DICOM SR（结构化报告）自动回写电子病历临床工作流的标准实践。
- [ ] 全球强制医疗互操作法规催生的接口商业红利：持续监测欧盟健康数据空间（EHDS）、美国 CMS 先期授权 FHIR API 强制令及新兴市场国家级数字卫生底座（OpenMRS 3 / OpenHIE）带来的合规中间件需求。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
