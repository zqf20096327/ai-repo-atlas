# sametkabay/agent-arena

⭐ 20 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/sametkabay/agent-arena) · [官网](https://sametkabay.github.io/agent-arena/) · 个人维护

**浏览器内多智能体 3D 沙盒：投放 LLM 人设并与之对话**

纯前端单页应用（Vite + React 19 + Three.js），无需后端：在 3D 地图上放置带 persona、模型与技能的智能体，支持点击对话、多智能体轮换聊天（带发言间隔与轮次预算控制）、地图编辑器与自定义 glTF/GLB 模型导入。API key 存于 localStorage，浏览器直连模型端点；对话轮换、提示词与配置均为 YAML/JSON 可改。GitHub Pages 提供在线 demo，本地需 Node.js 20+ 与 WebGL2 浏览器；本地 dev 模式含 Ollama 等本地服务代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 浏览器运行，无后端、无注册，key 留在 localStorage
- 多智能体共享聊天：5 秒间隔、6 轮上限的对话预算机制
- 地图编辑器支持导入 .glb/.gltf 自定义模型与分区、灯光编辑
- UI 与内置内容支持 10 种语言，可安装为 PWA

## 适用场景

- 直观观察多个 LLM 智能体在共享场景中的轮流对话
- 用自己的 API key 在浏览器里试验不同模型的人设表现
- 编辑 3D 地图并导入自己的模型搭建智能体场景

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L6: An open-source, browser-only playground for multi-agent chat. Bring your own model: no backend, no sign-up.
> L101: Agent Arena is a single-page Vite + React 19 app. The 3D scene is Three.js through React Three Fiber, state lives 
> L116: - **One provider entry point.** `chatCompletion()` sends Gemini and Claude to their own adapters; OpenAI, Ollama a

## 星数曲线

```mermaid
xychart-beta
    title "sametkabay/agent-arena 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-20"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-21 17 → 2026-12-20 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `194d0bd43d23` · [字段定义](../../DATASET.md)*
