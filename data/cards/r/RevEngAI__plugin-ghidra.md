# RevEngAI/plugin-ghidra

⭐ 205 · Java · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/RevEngAI/plugin-ghidra) · [官网](https://reveng.ai) · 组织维护

**逆向工程师用的 Ghidra 插件：上传二进制做 AI 分析与函数改名**

由 RevEng.AI 开源的 Ghidra 扩展，通过其 API 在 Ghidra 内上传当前打开的二进制进行分析，基于二进制代码相似度在无符号（stripped）二进制中匹配并重命名函数，可单个或批量操作并提供匹配窗口逐个比对差异。还提供 AI 反编译及函数功能的自然语言解释、Agent 对话（可代为重命名和重定类型）、与 Portal 的名称/签名/类型双向同步。需 RevEng.AI API key，支持 Ghidra 11.4+，提供安装脚本、Release 下载与自动更新机制。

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

- 基于二进制代码相似度的函数匹配与批量重命名
- AI 反编译并生成函数功能的自然语言解释
- Agent Chat 可询问当前二进制并代为重命名/重定类型
- 提供安装脚本、Release 构建、SHA-256 校验的自动更新

## 适用场景

- 逆向无符号二进制时用相似度匹配恢复函数名
- 用 AI 反编译与解释辅助理解函数行为
- 通过 Agent 对话批量整理函数名与类型

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: The RevEng.AI Ghidra plugins allows you to interact with our API from within Ghidra.
> L22: * AI Decompilation, with a natural language explanation of what the function does
> L23: * Agent Chat: ask the RevEng.AI agent about the current binary and let it rename and re-type functions

## 星数曲线

```mermaid
xychart-beta
    title "RevEngAI/plugin-ghidra 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 200 --> 206
    line [202, 201, 202, 203, 205, 205]
```

2026-11-15 202 → 2026-12-14 205（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8884e2620b68` · [字段定义](../../DATASET.md)*
