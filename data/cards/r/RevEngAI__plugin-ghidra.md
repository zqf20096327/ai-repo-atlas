# RevEngAI/plugin-ghidra

⭐ 206 · Java · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/RevEngAI/plugin-ghidra) · [官网](https://reveng.ai) · 组织维护

**逆向工程师在 Ghidra 中调用 RevEng.AI 分析二进制**

Ghidra 扩展插件，将 Ghidra 接入 RevEng.AI 云端 API：上传当前打开的二进制创建分析，基于二进制代码相似度匹配函数并批量重命名，提供跟随光标 diff 的相似函数窗口、带自然语言解释的 AI 反编译，以及可代为重命名和改类型的 Agent Chat。通过 install.sh/PowerShell 脚本或 Release ZIP 安装，需 Ghidra 11.4+（分别依赖 Java 21/25）并配置 API Key；自定义 Ghidra 版本需用 Gradle 自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 RevEng.AI 数据集的函数相似度匹配与单个/批量重命名
- AI 反编译并附自然语言功能解释
- Agent Chat 可询问当前二进制并自动重命名、改类型
- Ghidra 启动时自动检查更新并校验 SHA-256

## 适用场景

- 逆向无符号二进制时借助相似度匹配恢复函数名
- 用 AI 反编译辅助理解未知函数功能
- 批量整理 Ghidra 项目中多个程序的分析

## 场景标签

`网络安全` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: The RevEng.AI Ghidra plugins allows you to interact with our API from within Ghidra.
> L22: * AI Decompilation, with a natural language explanation of what the function does
> L23: * Agent Chat: ask the RevEng.AI agent about the current binary and let it rename and re-type functions

## 星数曲线

```mermaid
xychart-beta
    title "RevEngAI/plugin-ghidra 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-30", "2026-12-31"]
    y-axis "stars" 200 --> 207
    line [201, 202, 203, 205, 206, 206]
```

2026-12-02 201 → 2026-12-31 206（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `05615a5f519a` · [字段定义](../../DATASET.md)*
