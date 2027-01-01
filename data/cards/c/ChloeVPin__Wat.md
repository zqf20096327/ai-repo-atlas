# ChloeVPin/Wat

⭐ 14 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ChloeVPin/Wat) · [官网](https://ohwat.vercel.app) · 个人维护

**终端开发者的报错解释与一键修复面板工具**

一个桌面终端应用（Electron/React/TypeScript）：当命令执行失败时，输入 `wat`，旁边面板会给出失败原因和修复按钮，点击前不做任何更改。示例场景如端口占用时提供停止进程、换端口或查看占用者的操作按钮。模型接入需用户自己的 API key 或已登录的编码 agent（如 Claude Code 或 Codex）；部分功能（`wat run this`、`wat what changed`）无需模型即可使用。支持 macOS 13+ 和 Linux，通过下载安装包安装，未做 macOS 公证需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令失败后输入 `wat` 打开解释面板，含可点击的修复按钮
- 修复需经用户点击确认，点击前不做更改
- 支持自有 API key 或已登录的编码 agent（Claude Code/Codex）作为模型来源
- 提供浏览器版 demo 可先行试用

## 适用场景

- npm run dev 等开发命令报错时查看原因并选择修复动作
- 排查端口占用等常见本地开发环境问题
- 在安装前通过浏览器 demo 体验功能

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5: A terminal that explains what just failed, with buttons that fix it.
> L9: **You need a model for that**: your own API key, or a coding agent you are already signed into, such as Claude Code 

## 星数曲线

```mermaid
xychart-beta
    title "ChloeVPin/Wat 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 15
    line [4, 5, 8, 10, 12, 13, 14, 14]
```

2026-12-14 4 → 2027-01-01 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `06200aa35446` · [字段定义](../../DATASET.md)*
