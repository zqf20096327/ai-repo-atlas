# Phuket4189/dsh-plugin-pojia-pack

⭐ 6 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Phuket4189/dsh-plugin-pojia-pack) · [官网](https://ai.pukitcore.com) · 个人维护 · 中文 README

**为 DeepSeek Harness 装配 17 个安全技能与人设工具的插件包**

一个 DeepSeek Harness（DSH）插件，将来自两个来源的提示词、17 个方法论文档技能与 5 个工具（get_time 与记忆写/搜/列/删）装配为单一可安装 bundle。提供 4×4 种人设配置组合、JSONL 长期记忆与动态注入的记忆索引；host-only、零依赖，只用 node: 内置模块，离线可用。技能面向逆向工程、渗透测试与威胁分析等方法论，README 明确限定用于自有资产与授权测试，并附免责声明。支持软链、plugin_manager、界面三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个安全分析方法论技能与 5 个内置工具一次装配
- 长期记忆 JSONL 存储与 <memory-index> 动态注入
- 零依赖、无网络，离线安装可用
- 自带 node selftest.mjs 离线自检

## 适用场景

- 给 DeepSeek Harness 的 agent 补充逆向与安全分析技能
- 为 DSH 会话加上可搜索的长期记忆
- 按需替换或关闭人设，只保留技能与工具

## 场景标签

`Agent 记忆` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L35: 破甲 Agent Pack 是一个 **DeepSeek Harness（DSH）插件**，把散落在两个来源里的提示词、技能与工具装配成可直接安装的单一 bundle：
> L44: 插件是 **Host-only、零依赖**：不 import 任何 `@deepseek-ai/*` 包，只用 `node:` 内置模块加三个核心注册表（`ctx.tools` / `ctx.skills` / `ctx.syst

## 星数曲线

```mermaid
xychart-beta
    title "Phuket4189/dsh-plugin-pojia-pack 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-09 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `2b82966b32f8` · [字段定义](../../DATASET.md)*
