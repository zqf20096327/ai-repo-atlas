# starktitan009/L_Studio

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/starktitan009/L_Studio) · [官网](https://github.com/starktitan009/L_Studio/actions/runs/50027642813/artifacts/17104231028) · 个人维护

**Windows 本地 AI 工作台：通过 Ollama 聊本地模型并处理文档**

面向 Windows 10/11 用户的桌面 AI 工作台：通过 Ollama 运行本地模型进行对话，支持网页搜索并引用来源、拖入 PDF/Word/Excel/图片等附件、知识库检索、模型对比、Agent 模式，并可接入 OpenAI/Claude/Gemini 等云端模型（API key 用 Windows DPAPI 加密存于本机）。数据保存在 %LOCALAPPDATA%。以 Python 源码仓库提供，通过 bat 脚本启动；README 声明为 fun project，9.3.2 之后安全补丁可能停止。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama 运行本地模型，含 Models 页面统计已装模型与硬件适配推荐
- 拖入 PDF/Word/Excel/图片附件，聊天导出为 PDF，支持知识库检索
- 网页搜索读取页面并引用来源，多引擎带回退
- 云模型 API key 用 Windows DPAPI 本机加密

## 适用场景

- 在个人电脑上离线与本地模型对话
- 让模型读取并分析本地 PDF/文档
- 接入自己的云模型 API key 统一在一个窗口使用

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: A private AI workspace for Windows. Chat with models that run **on your own PC** through Ollama, search the web, att
> L15: - Knowledge base (search your own documents), model compare, agent mode

## 星数曲线

```mermaid
xychart-beta
    title "starktitan009/L_Studio 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `47ad21519e3a` · [字段定义](../../DATASET.md)*
