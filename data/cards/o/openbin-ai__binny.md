# openbin-ai/binny

⭐ 353 · Go · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/openbin-ai/binny) · [官网](https://openbin.ai/#binny) · 组织维护

**逆向工程的多智能体 harness：接入任意模型分析二进制并产出报告**

面向逆向工程与恶意软件分析的 agent harness：本体不包含模型，而是提供工具链（本地 Ghidra/JADX 反编译、字符串/导入/数据读取、无网络 Docker 沙箱、QEMU/Renode/Frida 动态分析）、8 个分工角色的 agent 编队、可保存的任务流水线（missions）与报告格式。每个发现必须附带证据引用，Parity 角色复核后进入草稿报告。模型由用户自备 API key 或本地模型，提供终端 TUI 与浏览器/Electron 桌面两种界面，支持 Linux/macOS/Windows，AGPL-3.0-or-later 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个具名专家 agent 组成编队，共享笔记本与发现清单，支持任务交接
- 任何发现必须指向证据否则被拒绝，Parity 逐条复核
- 本地 Ghidra/JADX 反编译与沙箱执行，样本不上传
- 9 个预配置 provider 加任意 OpenAI 兼容端点，本地模型免 key

## 适用场景

- 用本地模型离线分析二进制或 APK，样本不出本机
- 按 STIX 2.1 词表分类样本并生成恶意软件分析报告
- 在受控沙箱中验证 agent 的推断（配置解密、调用路径）
- 保存并复用自定义调查流水线（missions）

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open source agent harness for reverse engineering.
> L26: BINNY is the harness, not the model. It brings the tools (decompiled functions, strings, imports, data, a sealed sa
> L35: - **A crew, not one agent.** Eight named specialists with their own tools, arranged into missions you can save, edi

## 星数曲线

```mermaid
xychart-beta
    title "openbin-ai/binny 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 253 --> 349
    line [261, 264, 265, 266, 265, 266, 267, 268, 280, 341, 341]
```

2026-12-03 261 → 2027-01-02 341（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3e1ea2c4c2f0` · [字段定义](../../DATASET.md)*
