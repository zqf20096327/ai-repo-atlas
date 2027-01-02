# ayyitong888/VRCForge

⭐ 26 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/ayyitong888/VRCForge) · [官网](https://ayyitong888.github.io/VRCForge/) · 个人维护 · 中文 README

**给 VRChat/Unity 创作者的自然语言改模工具（AI Agent + MCP）**

VRCForge 由 Windows 桌面 App 与 Unity 插件两部分组成，二者需配对安装使用。用户通过内置 Agent（在设置中填模型服务 API Key）或外部 MCP 客户端（如 Claude Code/Codex）以自然语言检查和修改 Unity 工程：搭建场景、编写 World 交互、调整 Avatar 的脸型、衣服、材质与动画。提供权限分级（逐项确认/自动/完全权限）、恢复检查点、可导入导出 .vsk 技能包的 Skills 复用机制。仅支持 Windows x64；换头、部件移植仍需手工处理网格、权重和 UV。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Agent 与外部 MCP 客户端双入口接入模型服务
- 权限分级与恢复检查点的修改确认机制
- 常用操作可保存为 Skills 并以 .vsk 包导入导出
- App 与 Unity 插件分离，通过工具契约连接

## 适用场景

- 用自然语言给 VRChat Avatar 改脸型、衣服、材质和动画
- 在 Unity 中搭建场景并编写 World 交互
- 把常用改模操作保存成技能包复用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: VRCForge — AI Agent + MCP for VRChat Avatar Editing
> L14: VRCForge 让你用自然语言检查并修改 Unity 工程。你可以搭建场景、编写 World 交互，也可以调整 Avatar 的脸型、衣服、材质和动画。
> L50: - **用已有的 MCP Agent：** 打开「设置 → 连接器」，开启「连接外部 Agent」，选择客户端并点击「安装 MCP 配置」；也可复制通用连接说明交给 Agent。保持 VRCForge 和 Unity 开着，重启或

## 星数曲线

```mermaid
xychart-beta
    title "ayyitong888/VRCForge 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-20", "2026-12-23", "2026-12-28", "2027-01-02"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-12-03 22 → 2027-01-02 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `4b1d5c4b1746` · [字段定义](../../DATASET.md)*
