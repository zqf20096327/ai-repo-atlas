# CallSohail/openwebu-work

⭐ 40 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/CallSohail/openwebu-work) · [官网](https://openwebui.com/u/callsohail_) · 个人维护

**为 Open WebUI 提供的 15 个插件扩展集合**

面向 Open WebUI 平台的 15 个扩展（Tools/Filters/Actions/Event functions），源自一所大学的部署。每个扩展为单个 Python 文件，粘贴进 Open WebUI 的 Tools 或 Functions 即可启用，各文件夹附 README、CHANGELOG、测试与架构图。功能覆盖答案结构化与图标渲染、生成式 UI 卡片、邮件撰写、RAGFlow 检索接入、Zimbra 邮件/日历代理、引导式学习与测验、用户自定义 Mods（沙箱内生成并试运行）等。不同扩展对 Open WebUI 版本有不同最低要求（0.11.1–0.13.4）。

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

- 15 个单文件 Python 扩展，覆盖 Filter/Tool/Action/Event 四种插件位
- Mods：用户描述功能，模型生成代码，沙箱试运行后才可用
- Generative UI：模型输出 JSON spec，工具端校验并自渲染卡片，无 CDN 依赖
- Chat Inspector 估算并可视化上下文窗口占用与工具调用

## 适用场景

- 在自托管 Open WebUI 中添加邮件/日历代理与检索连接器
- 为聊天回答添加图表卡片、图标与导出面板
- 给大学或团队的部署配置引导式用户上手流程
- 让用户用自然语言为自己生成小型自定义功能

## 场景标签

`AI 助手` `RAG` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Fifteen extensions for Open WebUI, built for a university deployment and written so anyone can install them. Some ch
> L143: Open the extension's README for its steps. In short: copy its `.py` file into Open WebUI (Tools under **Workspace 
> L19: Open WebUI gives plugins four places to run, and this repository uses all of them.

## 星数曲线

```mermaid
xychart-beta
    title "CallSohail/openwebu-work 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 33 --> 41
    line [35, 34, 36, 37, 38, 39, 40, 40]
```

2026-11-08 35 → 2026-12-08 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a7fb4b0bdb61` · [字段定义](../../DATASET.md)*
