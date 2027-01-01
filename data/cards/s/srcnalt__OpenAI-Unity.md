# srcnalt/OpenAI-Unity

⭐ 844 · C# · MIT · 推送 2026-11-30 · [GitHub](https://github.com/srcnalt/OpenAI-Unity) · [官网](https://neocortex.link) · 个人维护

**在 Unity 游戏引擎中直接调用 OpenAI API 的非官方包**

以 Unity Package 形式提供的非官方 OpenAI API 客户端：通过 Package Manager 的 git URL 导入，OpenAIApi 类提供全部异步方法，支持聊天补全与流式响应（onResponse 回调、Delta 字段）。API key 可存于本机 ~/.openai/auth.json 以避免进入项目代码。附带 ChatGPT 与 DALL.E 两个示例场景；文档列出 WebGL 构建在图片加载与流式响应上的已知问题，并给出 2019.4 至 2022.3 各 Unity 版本在 Windows/Linux/MacOS/WebGL/Android/iOS/Oculus 2 的支持矩阵。需自备 OpenAI 账户与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAIApi 类提供异步请求与流式响应（CreateChatCompletionAsync 等）
- API key 可保存在本机 .openai/auth.json，避免暴露在项目中
- 内置 ChatGPT 聊天与 DALL.E 文生图两个示例场景
- 提供各 Unity 版本多平台构建支持矩阵

## 适用场景

- 在 Unity 游戏内接入 ChatGPT 式对话功能
- 在 Unity 中通过 DALL.E 生成图像素材
- 为游戏项目集成流式 LLM 响应

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L6: An unofficial Unity package that allows you to use the OpenAI API directly in the Unity game engine.
> L59: You can use the `OpenAIApi` class to make async requests to the OpenAI API.

## 星数曲线

```mermaid
xychart-beta
    title "srcnalt/OpenAI-Unity 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 841 --> 846
    line [842, 843, 844, 845, 844, 845, 844, 844]
```

2026-12-02 842 → 2027-01-01 844（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `96b7462235c9` · [字段定义](../../DATASET.md)*
