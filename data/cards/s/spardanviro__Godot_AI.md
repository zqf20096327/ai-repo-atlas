# spardanviro/Godot_AI

⭐ 66 · C++ · Apache-2.0 · 推送 2026-11-22 · [GitHub](https://github.com/spardanviro/Godot_AI) · 个人维护 · 中文 README

**Godot 编辑器原生 C++ AI 助手模块：多模型对话与代码执行**

以原生 C++ 模块形式嵌入 Godot 4.7+ 编辑器源码树编译，在编辑器右侧提供停靠式 AI 对话面板。支持 Anthropic、OpenAI、Gemini、DeepSeek、GLM 五类接口，OpenAI 兼容端点可自定义地址接入中转或本地服务。按消息意图自动决定回答/执行/规划，提供节点与文件 mention 上下文、按需注入 API 文档与 395 条 Godot 坑点知识、GDScript 代码生成与 EditorScript 执行，并带静态安全策略检查、权限控制与工具调用系统。非 GDExtension，需编译进编辑器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种 LLM 接入与 OpenAI 兼容端点自定义
- @ 提及场景节点与文件并展开为上下文
- 按需注入 API 文档（50+ 类）与 395 条 gotchas（3000 字符预算）
- EditorScript 代码执行带静态安全策略与权限检查

## 适用场景

- 在 Godot 编辑器内直接对话生成并执行 GDScript
- 让模型读取当前场景树与文件后修改项目
- 按领域（UI/物理/导航/shader）获得专项提示辅助

## 场景标签

`AI 助手` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: AI assistant support inside the Godot editor as a native `ai_assistant` module, compatible with **Godot 4.7+** (godo
> L11: `ai_assistant` is a native C++ Godot module. It is not a GDExtension and not a regular addon distributed as project

## 星数曲线

```mermaid
xychart-beta
    title "spardanviro/Godot_AI 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-29"]
    y-axis "stars" 54 --> 67
    line [55, 58, 59, 61, 63, 55, 65, 66, 66]
```

2026-10-27 55 → 2026-11-29 66（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `157834208ff2` · [字段定义](../../DATASET.md)*
