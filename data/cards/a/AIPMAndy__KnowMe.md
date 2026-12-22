# AIPMAndy/KnowMe

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/AIPMAndy/KnowMe) · 个人维护 · 中文 README

**从 AI 聊天记录与飞书对话本地分析 MBTI 行为倾向**

KnowMe 是开源的对话行为分析工具：读取用户与 ChatGPT、Claude、OpenClaw 的导出对话，或通过已授权 lark-cli 读取飞书群聊/私聊，也支持导入 JSON 和复制文本。分析器只依赖 Python 3.8+ 标准库、本地运行、不调用外部 AI API，输出 E/I、S/N、T/F、J/P 四维度倾向、样本置信度和只来自目标发言人消息的原话证据，并附沟通建议与样本限制说明。每次只分析一位发言人，样本少于 20 条标记为低置信度。许可文件同时出现 MIT 与 Apache 2.0 表述。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分析器仅依赖 Python 3.8+ 标准库，本地运行，不调用外部 AI API
- 输出四维度 MBTI 倾向、置信度与可核对的原话证据片段
- 飞书对话按发言人逐一分析，不混合双方语料
- 支持 lark-cli 直读、JSON 导入、复制文本及 ChatGPT/Claude/OpenClaw 导出

## 适用场景

- 导入一整年 AI 对话，检视自己的提问与决策习惯
- 分析飞书群聊中某位同事或老板的沟通风格
- 向上沟通碰壁后核对自己的归因是否成立
- 作为 Agent Skill 用自然语言发起分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L55: |担心敏感对话被上传|分析器开源且本地运行，不调用外部 AI API|原始数据默认留在本机|
> L101: KnowMe 的分析器只依赖 Python 3.8+ 标准库。只有“直接读取飞书”需要额外安装 `lark-cli`；如果使用导出的 JSON 或复制文本，则不需要飞书 CLI。

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/KnowMe 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `fb98ac6be098` · [字段定义](../../DATASET.md)*
