# johannhartmann/cubase-mcp

⭐ 26 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/johannhartmann/cubase-mcp) · [官网](https://johannhartmann.github.io/cubase-mcp/) · 个人维护

**在 Cubase 16 内运行 MCP 服务器，让 AI 助手直接编辑打开的工程**

以 VST3 Project Plug-in 形式运行在 Cubase 16 内部的 MCP 服务器，通过本地连接（127.0.0.1:7720）把 Claude、ChatGPT、Gemini 等桌面助手接入打开的工程：读写 MIDI 音符、编辑轨道与混音、渲染选段试听、撤销更改。附带 33 个制作人技能指令、权限分级（只读/协作/完全访问）、变更清单与恢复机制，提供 Windows/macOS 安装器与手动连接文档。依赖未公开 Cubase 接口，版本升级可能破坏兼容性；作者声明 Cubase 原生支持 MCP 后将停止该项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cubase 内置扩展形式，AI 对打开的工程实时读写与渲染
- 33 个内置技能指导助手按制作人工作方式操作
- 权限分级（Read only/Edit together/full access）与变更恢复清单
- 基于公开 VST3 SDK 与逆向研究的 Cubase 接口

## 适用场景

- 用自然语言让 AI 写贝斯线、对位旋律或编排段落
- 让 AI 帮忙排查混音问题，如静音通道与 EQ 设置
- 对比多个版本选段，按响度匹配做盲听决策
- 导出混音、分轨与发布文件并做响度检查

## 场景标签

 · 领域:音乐制作/AI 助手接入

## 证据(README 行号)

> L11: MCP for Cubase is an extension that runs inside Cubase 16. It works with the assistants you already use on your com
> L171:     A["Your assistant"] -- "MCP, 127.0.0.1:7720" --> E
> L178: MCP for Cubase is an independently developed VST3 Project Plug-in. It uses the

## 星数曲线

```mermaid
xychart-beta
    title "johannhartmann/cubase-mcp 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 26
    line [4, 5, 6, 8, 9, 12, 13, 20, 23, 24, 24]
```

2026-12-17 4 → 2027-01-02 24（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8973dc0c205f` · [字段定义](../../DATASET.md)*
