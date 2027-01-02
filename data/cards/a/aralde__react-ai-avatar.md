# aralde/react-ai-avatar

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/aralde/react-ai-avatar) · [官网](https://react-ai-avatar.aralde.dev/) · 个人维护

**给 LLM 聊天与语音界面的 React 头像组件库**

单文件 React 组件库，无后端、核心 17 kB gzip、零依赖：传入应用已跟踪的 state（listening/thinking/working/speaking），头像据此呈现倾听、思考、调用工具与说话状态；口型可由音频 AnalyserNode 或文本 token 流驱动，无输入时回退合成口型。提供七类脸型（视频、球体、SVG 预设、角色、DiceBear、VRM/glTF 3D、自定义 SVG），全部可选依赖按需懒加载。面向为 LLM 应用构建语音/聊天界面的前端开发者，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种状态驱动一个 API，七类脸型（含 VRM/glTF 3D 与视频头像）
- 口型三驱动源：speechActivity、streamingText、音频 AnalyserNode
- 核心 17 kB gzip、零依赖、SSR 安全并支持 prefers-reduced-motion
- 提供 useGeminiLive 钩子映射 Gemini Live 会话到状态并播放 PCM 音频

## 适用场景

- 为语音助手界面加一个随状态变化的头像
- 给纯文本流式 LLM 聊天加口型动画
- 用自绘 SVG 接入五状态动画钩子

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  A face for your AI. The avatar for LLM chat and voice UIs.
> L8:  One React component, no backend. Pass the <code>state</code> you already track,
> L126: One thing, done well, embeddable in a few lines, no backend, Apache 2.0. The library handles exactly one step of y

## 星数曲线

```mermaid
xychart-beta
    title "aralde/react-ai-avatar 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `853b1309945f` · [字段定义](../../DATASET.md)*
