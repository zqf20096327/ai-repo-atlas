# yyexee/prompt-injection

⭐ 257 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/yyexee/prompt-injection) · [官网](https://yyexee.github.io/prompt-injection/) · 个人维护 · 中文 README

**扫描 AI agent 技能与提示词文件中注入风险的 CLI 工具**

面向 AI agent 安全的扫描工具：读取 SKILL.md 与提示词文件，匹配注入模式，为每条发现给出风险评分并生成可读报告，支持 CLI 与 JSON 输出，可作用于任意仓库或提示词目录。快速开始通过 git clone 源码后以 python 模块方式运行，FAQ 说明全部本地运行，无需上传；提供 Telegram 群的免费内测，许可证为 MIT。README 未给出扫描规则库规模或准确率数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描 SKILL.md 与 prompt 文件中的注入模式
- 每条发现附带风险评分 + 纯文本报告
- 提供 CLI 与 JSON 两种输出
- 可作用于任意仓库或提示词文件夹，全部本地运行

## 适用场景

- 上线前检查自己的 agent 技能文件是否含注入风险
- 扫描团队提示词库并导出 JSON 结果做归档
- 审计第三方技能包的可信度

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **Scan AI agent skills and prompts for prompt-injection holes**
> L18: Scan AI agent skills and prompts for prompt-injection holes — 提示词注入 工具。Scans SKILL.md and prompt files for injectio

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/prompt-injection 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 256 --> 258
    line [257, 257]
```

2026-12-30 257 → 2026-12-31 257（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4420be68a4ab` · [字段定义](../../DATASET.md)*
