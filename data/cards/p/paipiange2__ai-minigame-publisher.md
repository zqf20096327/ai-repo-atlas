# paipiange2/ai-minigame-publisher

⭐ 123 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/paipiange2/ai-minigame-publisher) · [官网](https://paipiange2.github.io/ai-minigame-publisher/) · 个人维护 · 中文 README

**让 AI Agent 一键发布小游戏到 13 个平台的 Skill**

以 Agent Skill 形式提供的多平台小游戏发布编排工具：AI Agent（Claude Code、Codex 等）或内置 Node.js 编排器可自动识别 H5/Three.js/Godot/Cocos 等工程类型，补装各平台官方 CLI，批量打合规包并经二次确认后上传提审；无官方 CLI 的平台生成 launchpad.html 本地发布台。环境仅要求 Node.js 18+，无第三方 npm 依赖，不收集或硬编码凭证，登录走各平台官方 OAuth/扫码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖抖音、Bilibili Toy、TapTap、Roblox、Meta Horizon 等 13 个平台，按 CLI 直发/合规打包/交接包分三档
- 7 组一键预设（all/cn-h5/global/出海/变现等）与自然语言指令调用
- 预览上传 + 二次确认门禁，打包自动排除 .env、node_modules 等敏感文件
- 零依赖 Node.js 编排器，也可不经 Agent 直接命令行使用

## 适用场景

- 把 H5 小游戏批量发布到抖音、Bilibili Toy、TapTap 等国内平台
- 打包游戏并生成发布台页面上传 YouTube Playables、Roblox
- 为腾讯游点灵等云端工作台生成交接导入包
- 国内网络下借助镜像前缀加速安装脚本

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: 装完这个 Skill，就能让你的 AI Agent（Antigravity、Claude Code、Codex、Cursor 等）**一键发布**或**按需勾选发布** AI 小游戏到 **13 个主流国内外平台**——自动识别工
> L69: 除了让 AI Agent 调用，你也可以直接运行内置的零依赖 Node.js 编排器（先拿仓库自带的示例小游戏 `examples/demo-h5` 试跑）：

## 星数曲线

```mermaid
xychart-beta
    title "paipiange2/ai-minigame-publisher 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 134
    line [8, 123, 123]
```

2026-12-27 8 → 2026-12-29 123（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `de89a36c0868` · [字段定义](../../DATASET.md)*
