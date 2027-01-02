# sclMAX/MaxFCAgent

⭐ 4 · Python · LGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/sclMAX/MaxFCAgent) · 个人维护 · 中文 README

**FreeCAD 内的 AI Agent 插件：对话生成可编辑参数化模型**

以 FreeCAD 插件形式在面板内运行 AI Agent，通过 380 余个类型化工具操作草图、拉伸、孔、圆角等原生特征，生成的模型保持参数化可编辑而非网格。支持零件建模、修改、FEM 仿真校核、工程图、装配、CAM/G-code 与 BIM 等任务。Agent 端可接入 Claude/Codex/Gemini 等 ACP 客户端或任意 OpenAI 兼容 API；同一套工具也可作为 MCP server 供终端 Agent 使用。含整请求撤销、目录权限与 Linux 沙箱等安全机制。状态为 beta，在 Linux + FreeCAD 26.3 上开发测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 380 余个类型化工具逐个调用，不执行模型生成的代码
- 一键撤销整个请求；文件夹权限控制与 Linux 沙箱
- 密钥存于系统 keyring，连接前列明发送的数据并征询
- 同一工具集可作为 MCP server 在 FreeCAD 外使用

## 适用场景

- 在 FreeCAD 中用一句话生成含孔位、圆角的参数化零件
- 选中面后用自然语言修改尺寸
- 让 Agent 搭建并求解 FEM 分析，查看薄弱位置
- 用终端里的 Agent 通过 MCP 桥操作同一套 CAD 工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Say what you need, and watch it get built.** MaxFCAgent puts an AI agent in a panel inside FreeCAD. It builds wit
> L26: Behind it are more than 380 typed tools. The agent calls them one by one; none of them runs code the model writes.
> L49: |**A model behind an API key**|DeepSeek, OpenRouter, Ollama on your computer, or any OpenAI-compatible server.|

## 星数曲线

```mermaid
xychart-beta
    title "sclMAX/MaxFCAgent 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bd1e30d2d3e8` · [字段定义](../../DATASET.md)*
