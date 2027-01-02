# yan-stone-computer/Nexcode

⭐ 17 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yan-stone-computer/Nexcode) · [官网](https://yan-stone-computer.github.io/nexcorework-site/) · 个人维护 · 中文 README

**本地优先的智能体工作台：整合模型路由、记忆、工具审批**

NexCode 是本地优先的智能体工作台，将模型路由、文件与知识库、长期记忆、工作流、桌面控制及逐步审批整合在一起。仓库合并了智能体框架（NexcoreAgent）、电脑控制（NexcoreCtrlComputer）、本地文档解析（NexcoreFileRead）、持久记忆与检索（NexcoreMemory）、工具审批与预算熔断（NexcoreToolGuard）、OCR 与视觉证据（NexcoreVision）及上下文压缩（nexcore-context-governor）等独立工具。可从源码运行，Windows 安装包经 GitHub Releases 发布，Android 安装版本见官网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先的智能体工作台，整合模型路由、记忆、桌面控制与审批
- 包含电脑控制独立包，支持滚动和控件观察能力
- NexcoreToolGuard 提供工具审批、预算与失败熔断
- 支持连接本地模型或配置远程模型 API 密钥

## 适用场景

- 在本地环境运行多模态智能体并逐步审批工具调用
- 对桌面应用进行智能体控制并生成可验证回执
- 读取本地文档并维护长期记忆与上下文预算

## 场景标签

`Agent 框架` `Agent 记忆` `模型网关` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L5: NexCode 是本地优先的智能体工作台。它把模型路由、文件和知识库、长期记忆、工作流、桌面控制与逐步审批放在一起。
> L19: 桌面壳入口是 `npm run desktop`。首次使用时可在设置中连接本地模型，或为支持的远程模型配置自己的 API 密钥。前端构建、类型检查和集成测试使用 `npm run check`。

## 星数曲线

```mermaid
xychart-beta
    title "yan-stone-computer/Nexcode 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-28 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e903fe765770` · [字段定义](../../DATASET.md)*
