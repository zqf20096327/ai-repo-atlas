# hayowei/aisandboxgame

⭐ 83 · JavaScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/hayowei/aisandboxgame) · [官网](https://aisandboxgame.com) · 个人维护

**本地优先、BYOK 的 LLM 驱动文字 RPG 框架**

浏览器端运行的 LLM 驱动角色扮演与世界模拟框架，将世界卡创作、叙事编排、游戏机制、模型通信与持久化存档分层。提供 PZWC 世界卡引擎（自然语言简报经澄清、规划、校验生成结构化世界卡）与 PZGM 游戏主持引擎（流式叙述、骰子判定、NPC 反应、状态结算）。游戏系统含 NPC 状态关系、六边形地图、物品栏、游戏内短信与存档槽。以静态网页分发，BYOK 配置模型密钥与端点，无专用后端；预编译模块未附原始构建脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PZWC 引擎从自然语言简报生成并校验结构化世界卡，P3 编辑器支持 RFC 6902 JSON Patch
- PZGM 引擎编排完整游戏回合：流式叙述、骰子判定、NPC 反应、状态结算
- 模型适配器支持多种 API 协议族与自定义端点，BYOK 模式
- IndexedDB/localStorage 本地持久化与 PWA 离线缓存基础设施

## 适用场景

- 在浏览器中运行由 LLM 主持的文字角色扮演游戏
- 创建、校验并复用自定义世界卡
- 无后端部署的本地优先交互叙事体验

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L24: AI Sandbox Game is a browser-based framework for LLM-driven role-playing and world simulation. It separates structu
> L83: API keys, model IDs, and custom endpoints are configured by the user. Tool-calling, streaming, and browser CORS com

## 星数曲线

```mermaid
xychart-beta
    title "hayowei/aisandboxgame 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-06", "2026-12-07"]
    y-axis "stars" 80 --> 84
    line [81, 82, 83, 83]
```

2026-11-07 81 → 2026-12-07 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d9cbfe072f7e` · [字段定义](../../DATASET.md)*
