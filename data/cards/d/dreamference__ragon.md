# dreamference/ragon

⭐ 42 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/dreamference/ragon) · 组织维护

**在自有硬件上本地运行、兼容 Claude/Codex 的 AI 编码引擎**

一个开源的 Codex 分支（AGPL-3.0+），作为本地 AI 引擎在用户自有硬件上运行模型：支持 NVIDIA DGX Spark、Apple silicon Mac（M5 Max/Pro）与 AMD Ryzen AI Max（Linux/Windows 11）四类节点平台，64 GB 统一内存跑入口节点、128 GB 跑完整节点。提供终端 Agent、Web UI、桌面应用、手机信使与局域网内其他电脑客户端五种使用方式，附带代码索引、Night Shift 定时任务、Web 搜索与气隙模式。通过 egress 审计展示零外联；32 GB 物理内存的机器启动时被拒绝，AMD/Apple 节点不支持图像输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 DGX Spark、Apple silicon Mac 与 AMD Ryzen AI Max 上完全本地运行，无云账户
- 终端 Agent 读取代码、运行命令与测试并修改仓库，风险操作前请求确认
- agon-admin audit egress 审计出站连接，气隙模式关闭 Web 搜索等外联工具
- 提供 VS Code 与 JetBrains 扩展、Web UI、桌面应用与手机信使接入

## 适用场景

- 在没有云账户和网络外联的环境下运行 AI 编码助手
- 让 Agent 在本地仓库中排查 bug、跑测试并生成 diff
- 在局域网内让多台电脑共用一台本地模型节点

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L1: An open-source Codex fork that runs entirely on your DGX Spark, Apple silicon Mac or AMD Ryzen AI Max PC.
> L10: **Ragon runs AI on your own machine, with no cloud account.**
> L133: ragon reads your code, runs commands and tests, and makes changes in your repository, asking before anything risky

## 星数曲线

```mermaid
xychart-beta
    title "dreamference/ragon 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-25"]
    y-axis "stars" 0 --> 45
    line [3, 4, 41, 42, 42]
```

2026-11-26 3 → 2026-12-25 42（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `88f785bd10ae` · [字段定义](../../DATASET.md)*
