# shokribardiya/Angra-Desktop-V1-

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/shokribardiya/Angra-Desktop-V1-) · [官网](https://shokribardiya.github.io/Angra_AI/) · 个人维护

**本地优先的桌面 AI agent 工作台，受控编排模型完成编码/安全/研究任务**

ANGRA 是 Oblivion 开发的 Windows 桌面 AI 工作台，将语言模型接入受监督的工具运行时（harness）：harness 代理工具访问、权限、资源预算、审批与任务状态，模型不直接拥有机器或工作区。内置 General/Researcher/Software Engineer/Security Analyst 等专员 agent，提供 Code Lab 沙箱执行（21 种语言）、Security Studio 安全扫描、CAD/BIM 等技术工作台、DUO 双模型协作与语音输入。依赖 LM Studio 本地服务器（默认 127.0.0.1:1234）提供模型，通过 PowerShell 启动器安装与维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- harness 中介工具访问、权限、预算与审批，工作区修改须按 diff 审批
- Code Lab 沙箱支持 21 种语言的运行/测试/检查
- Security Studio 产出 findings、修复补丁与 SARIF/Markdown 等格式报告
- DUO 模式支持主/助双模型协作，语音可接 faster-whisper/whisper.cpp

## 适用场景

- 本地模型驱动的多步编码与调试任务
- 对自有项目做授权安全审计并导出报告
- 接入 CAD/BIM、分子等专项技术工作流

## 场景标签

`网络安全` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4: ANGRA is a desktop AI workbench by **Oblivion**. It connects language
> L9: the project workspace**. ANGRA's harness mediates tool access,
> L14: - Chat with models served by LM Studio.

## 星数曲线

```mermaid
xychart-beta
    title "shokribardiya/Angra-Desktop-V1- 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-08"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-05 6 → 2026-12-08 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ad635dab334c` · [字段定义](../../DATASET.md)*
