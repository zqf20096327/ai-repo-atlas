# MARCCHERGGI/jarvis-home

⭐ 10 · TypeScript · MIT · 推送 2026-11-15 · [GitHub](https://github.com/MARCCHERGGI/jarvis-home) · [官网](https://jarvis-landing-theta.vercel.app) · 个人维护

**开源电影感 AI 桌面 UI 框架：地球缩放+语音简报+可插拔大脑**

基于 Electron/Three.js 的桌面界面套件，提供拍手唤醒、地球到城市缩放、HUD 展示与语音简报等组件，以 MIT 许可开源。核心机制是五个可替换插件契约：scene(3D)、voice(TTS)、brain(LLM)、script(markdown)、feeds(数据)，替换任一插件其余照常工作；简报脚本用 markdown 编写，FeedAdapter 面向流式数据源。npm 安装运行，支持 Windows/macOS/Linux 打包分发，宣称无遥测、不回传数据。托管版（记忆、语音克隆、智能路由）在候补名单中，本仓库框架永久免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五个插件契约（scene/voice/brain/script/feeds）均可替换
- markdown 编写语音简报脚本，改写即可定制助手人设
- 拍手唤醒（实时麦克风）与空格键触发
- 支持 Windows .exe / macOS .dmg / Linux .AppImage 打包

## 适用场景

- 搭建带语音简报与 3D 场景的桌面 AI 助手界面
- 接入自己的 LLM/声音适配器定制专属助手
- 通过 FeedAdapter 接入行情、新闻、HN 等数据流做监控面板

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: > **An open-source cinematic AI desktop UI framework.**
> L17:    scene      voice       brain       script       feeds
> L57: interface BrainAdapter   { ask(req): Promise<string>; stream?(req) }

## 星数曲线

```mermaid
xychart-beta
    title "MARCCHERGGI/jarvis-home 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `740626d51fe3` · [字段定义](../../DATASET.md)*
