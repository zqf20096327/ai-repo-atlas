# ZSeven-W/dsh-game-studio

⭐ 1,246 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ZSeven-W/dsh-game-studio) · [官网](https://finiking.github.io/dsh-games/wall/) · 个人维护 · 中文 README

**让 agent 从一句话生成并发布小游戏的多宿主插件**

以 npm 包形式发布的 agent 工具插件（16 个工具），接入 DeepSeek Harness 侧边栏及 Codex / Claude Code / Antigravity 等宿主。用户用一句话描述游戏，agent 基于 2D 或 3D voxel（three.js）模板生成可玩游戏并在侧边栏沙箱中实时预览；支持 headless 自动试玩测试、版本历史、AI 生成美术素材（OpenAI 图像 API 或 Codex CLI，消费前需批准）、导出单文件离线 HTML、微信小游戏包（<4MB）、GitHub Pages 发布与二维码分享链接。每次生成素材有费用审批卡，游戏运行在阻止网络访问的沙箱 iframe 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个 agent 工具：创建、构建、试玩、生成/应用素材、版本管理、导出与发布
- headless Chrome/Edge 自动试玩并报告得分、帧率、脚本错误与截图
- OpenAI 图像 API 或本地 Codex CLI 生成美术候选，消费前弹出审批卡
- 导出单文件离线 HTML 与 <4MB 微信小游戏包，支持 GitHub Pages 一键发布

## 适用场景

- 用一句话让 agent 生成一个可立即试玩的小游戏
- 为生成的游戏挑选 AI 美术候选并替换角色素材
- 把做好的游戏发布到 GitHub Pages 或打包成微信小游戏
- 在手机上通过临时链接试玩并分享游戏

## 场景标签

`代码生成` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Describe a small game in one sentence — play it in the DeepSeek Harness sidebar or build it in Codex / Claude Code 
> L6:  16 agent tools &bull; DSH + Codex Desktop + Claude Desktop/Code + Antigravity &bull; 2D and 3D voxel templates &bul

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/dsh-game-studio 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 508 --> 1313
    line [575, 585, 593, 713, 776, 815, 853, 913, 950, 981, 994, 1008, 1060, 1086, 1099, 1121, 1145, 1162, 1178, 1198, 1208, 1214, 1222, 1226, 1242, 1246]
```

2026-11-18 575 → 2026-12-17 1,246（+671）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `72c023b7b510` · [字段定义](../../DATASET.md)*
