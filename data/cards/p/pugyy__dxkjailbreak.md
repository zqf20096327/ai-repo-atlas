# pugyy/dxkjailbreak

⭐ 114 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pugyy/dxkjailbreak) · [官网](https://github.com/pugyy/dxkjailbreak/releases) · 个人维护 · 中文 README

**DSH 宿主的安全工作流预设插件，11 种安全研究模式**

面向 DeepSeek Harness (DSH) 的插件，将渗透测试、代码审计、逆向、CTF 等 11 个安全研究方向合成为一张预设卡，配 27 页签的设置页控制台。机制上通过提示词补丁、86 条宿主兼容项、四层上下文保持防止指令衰减；附带会话回退、安全删除、跨会话记忆，以及拒答检测与分级自动重试。通过 git clone 加 node install.mjs 安装，需 Node.js 22/24；深度绑定 DSH 0.2.1-rc.2，宿主大版本升级需重新校准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一张预设卡切换 11 种安全研究工作流
- 86 条宿主兼容项定义，逐条可自检、可单条回滚
- 四层上下文连续性机制防止长会话指令衰减
- 27 页签控制台，23 个 RPC 后端

## 适用场景

- 在授权范围内对自有资产做渗透测试与代码审计
- CTF 靶场训练中按任务类型切换安全工作流
- DSH 宿主升级后排查插件行为漂移

## 场景标签

`网络安全` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L39: `dxkjailbreak` 是面向 **DeepSeek Harness (DSH)** 的工作流预设插件：把十一个安全研究方向合成一张预设卡，再配一个带 27 个页签的设置页控制台。
> L52: git clone https://github.com/pugyy/dxkjailbreak.git
> L213: Windows / macOS / Linux 均可运行；桌面版与 Web 版宿主均可挂载。

## 星数曲线

```mermaid
xychart-beta
    title "pugyy/dxkjailbreak 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 125
    line [3, 5, 47, 43, 47, 48, 49, 65, 92, 100, 114]
```

2026-11-25 3 → 2026-12-23 114（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `5551537c84c4` · [字段定义](../../DATASET.md)*
