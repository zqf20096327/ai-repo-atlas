# himovo/movo

⭐ 917 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/himovo/movo) · [官网](https://www.himovo.com) · 组织维护 · 中文 README

**企业自托管 Agent 平台：知识、深度研究、内容生成与治理**

基于 DeepSeek Harness (DSH) 构建的自托管企业 Agent 平台社区版，将 DSH Runtime、Skills、Tools 与 MCP 生态与用户工作区、三引擎企业知识（RAG/LLM Wiki/知识图谱）、身份权限、管理与治理、文件交付组合为可部署产品。通过 Docker Compose 一起启动 12 个服务，含 Web 工作区、管理控制台、FastAPI 服务与 Electron 桌面客户端（提供 Browser Agent 与 Code Agent）。设置需至少一个兼容模型 API 的凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三引擎企业知识：RAG、LLM Wiki 与知识图谱组合，保留引用与证据
- 解析 PDF/DOCX/XLSX/PPTX 等多模态文档并生成报告、PPT、表格等交付物
- 细粒度的组织/角色/用户权限、配额与审计治理，敏感工具操作可要求审批
- 官方预构建镜像 5 分钟启动，支持中国大陆 ACR 镜像与源码构建

## 适用场景

- 企业知识问答与制度/项目资料检索
- 多来源深度研究与竞品分析
- 报告与演示文稿的生成与定时任务交付
- 通过 Skills/MCP 将 Agent 接入企业业务系统

## 场景标签

`RAG` `知识图谱` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A self-hosted enterprise Agent platform built on DeepSeek Harness (DSH).
> L44: |**01 · End-to-End Task Delivery**|Hand over deep research, editable PPT/document generation and scheduled tasks in
> L110: The repository includes the Web user workspace, administration console, desktop application (`apps/desktop-electro

## 星数曲线

```mermaid
xychart-beta
    title "himovo/movo 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 782 --> 929
    line [794, 797, 804, 813, 815, 818, 819, 826, 836, 838, 843, 846, 848, 852, 863, 868, 869, 870, 873, 884, 897, 911, 914, 917, 917]
```

2026-11-29 794 → 2026-12-28 917（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `94e4edc721b3` · [字段定义](../../DATASET.md)*
