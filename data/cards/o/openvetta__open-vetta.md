# openvetta/open-vetta

⭐ 905 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openvetta/open-vetta) · [官网](https://www.openvetta.com) · 组织维护 · 中文 README

**开源桌面 AI agent 工作区：本地运行编码与文档任务**

跨平台桌面 AI agent，将模型、项目文件、本地工具与可复用能力整合到一个工作区，用于编码、文档、数据、研究与自动化流程。带 BYOK 模型接入（支持 OpenAI-compatible 端点与本地推理）、工具调用权限边界与沙箱、可审查的执行轨迹。提供多 agent Swarm 协作、Git 面板与 AI commit 消息、SSH 远程开发、设计画布 Vetta Design、定时自动化与批量任务。桌面应用需下载安装，源码运行需 Bun 1.3+ 与 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入官方 provider、OpenAI-compatible 端点或本地推理
- Swarm 多 agent 协作：queen 分派任务，worker 并行执行并可合并回项目
- Git 面板：AI 生成 commit 消息、逐回合审查/回滚变更、GitHub Workbench 插件
- SSH 远程开发、定时自动化与跨目录批量任务

## 适用场景

- 在一个桌面工作区里完成编码、改文档、处理数据等任务
- 让多个 agent 并行拆解研究或多页面设计类工作
- 通过 SSH 在远程主机上跑 agent 命令而密钥留在本机
- 把可复用流程定时化或批量跑过数百个文件夹

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source desktop AI agent for real work — local-first, extensible, and under your control.
> L23: Open Vetta brings models, project files, local tools, and reusable capabilities into one desktop workspace. Use it 
> L34: |**Bring your own models**|Connect supported providers, OpenAI-compatible endpoints, or local inference through BYO

## 星数曲线

```mermaid
xychart-beta
    title "openvetta/open-vetta 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 242 --> 965
    line [302, 463, 492, 508, 515, 517, 523, 544, 564, 567, 599, 618, 661, 766, 800, 817, 829, 845, 864, 869, 874, 878, 879, 884, 895, 905]
```

2026-11-25 302 → 2026-12-24 905（+603）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9e9ed6562930` · [字段定义](../../DATASET.md)*
