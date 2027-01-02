# EndoHizumi/webTaleKit

⭐ 64 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/EndoHizumi/webTaleKit) · [官网](https://endohizumi.github.io/webTaleKit/) · 个人维护 · 中文 README

**用 HTML/CSS/JS 自定义 UI 的视觉小说游戏引擎**

TypeScript/JavaScript 编写的视觉小说游戏引擎，UI 可用普通 HTML/CSS/JS 编写并自动适配窗口尺寸。剧本用类 HTML 标记语言 WebTaleScript 编写，可从剧本调用 JS 方法与 REST API（含 POST），响应存入变量 res，可将 LLM 回复直接显示为角色台词。仓库附 OpenAI 兼容中转服务器示例，可对接 llama.cpp server、Ollama、LM Studio 等本地 LLM 及云端端点。当前为 alpha 版，暂不支持桌面与移动端构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- UI 用普通 HTML/CSS/JS 编写，自动缩放适配窗口尺寸
- 剧本可调用 REST API，LLM 回复直接作为角色台词显示
- 附带 OpenAI 兼容中转服务器示例，支持 llama.cpp/Ollama/LM Studio 等本地 LLM
- 自带 AI 编码代理配置文件（Claude Code/Copilot/Cline）

## 适用场景

- 用熟悉的 Web 技术开发自定义 UI 的视觉小说
- 制作能与本地 LLM 对话的角色互动游戏
- 替换图片与文本快速定制示例游戏

## 场景标签

 · 领域:游戏开发/视觉小说引擎

## 证据(README 行号)

> L13: TypeScript(JavaScript) ベースのビジュアルノベルゲームエンジンです。
> L175: このリポジトリには、OpenAI互換API(`/chat/completions`)に中継するサンプルサーバー server/chat.js が入っています。llama.cpp server・Ollama・LM Studio な
> L30: - 🤖 **LLM連携**: 全タグ共通のHTTP属性(`get` / `post` / `put` / `delete`)でLLMのAPIを呼び、応答をセリフとして表示

## 星数曲线

```mermaid
xychart-beta
    title "EndoHizumi/webTaleKit 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 59 --> 65
    line [60, 61, 62, 63, 64, 64]
```

2026-12-04 60 → 2027-01-02 64（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `97857fee6c59` · [字段定义](../../DATASET.md)*
