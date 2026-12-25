# nanaism/yomiyasu-mini

⭐ 32 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/nanaism/yomiyasu-mini) · 个人维护

**精简版日语 AI 文风推敲技能，适配字数受限的 agent 环境**

将日语推敲技能 yomiyasu 压缩为 SKILL.md 18,000 字以内、共 17 个文件的 mini 版本，用于有技能体积上限的环境（如 Microsoft 365 Copilot 声明式 agent：指令 <2 万字、附件 ≤20 个）。逐节复制本体 v3.0.0 文本，合并参照文件，从本体 diff 脚本提取定义实现意义变化检查（mini_check.py），仅用标准库。提供三种安装方式：构建 .zip 上传 Agent Builder、Claude Code 插件、直接复制技能文件夹。附带与本体在 51 篇语料上的对比测量结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 15,215 字、分发文件 17 个，满足 Copilot Agent Builder/Cowork 体积上限
- mini_check.py 以本体 diff 同口径输出 meaning_risk 检查，仅依赖 Python 标准库
- 可复现构建：tools/build_zip.py 生成字节级一致的 .zip 并自动校验上限
- 提供 51 篇语料 × 3 次的本体/mini 对比测量数据（measurement/）

## 适用场景

- 在有技能字数或文件数上限的 agent 平台（如 M365 Copilot）中装入日语推敲技能
- 通过 Claude Code 插件市场安装并对 AI 生成的日语文章做推敲
- 运行 mini_check.py 独立校验改稿是否改变原意

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: yomiyasu-mini は、AIが書いた日本語を推敲するスキル yomiyasu（以下「本体」）を、スキルの大きさに上限がある環境に入るように短くしたスキルです。本体 v3.0.0 から、抽出表と生成のスクリプトで作っています。
> L35: mini は SKILL.md を先頭の YAML を含めて18,000字以下、スクリプトを1本90KB以下、参照ファイルを1本100KB以下にし、標準ライブラリだけで動くようにしています。配るファイルは17個（SKILL.md 

## 星数曲线

```mermaid
xychart-beta
    title "nanaism/yomiyasu-mini 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-22", "2026-12-25"]
    y-axis "stars" 24 --> 33
    line [25, 26, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-26 25 → 2026-12-25 32（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3687f1c23c69` · [字段定义](../../DATASET.md)*
