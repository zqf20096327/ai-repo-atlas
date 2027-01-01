# say8425/SimpleKorean

⭐ 13 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/say8425/SimpleKorean) · [官网](https://say8425.github.io/SimpleKorean/) · 个人维护

**让 LLM 用简明韩语写技术文档与聊天回复的 agent 技能**

以 Agent Skills 标准打包的写作规则集：将 ASD-STE100 受控英语规则经 SimpleEnglish 移植到韩语语法，附基于真实文档统计的外来语标记表，并配 Python linter 统计违规项。可作为插件安装到 Claude Code/Codex（含会话启动 hook、文件与回复检查 hook、输出样式），其他 agent 用 skills CLI 安装，也提供 PyPI 包（仅标准库）与系统提示词片段供不支持技能的工具使用。含基本/严格/检查三种模式与基准结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ASD-STE100 派生的韩语受控语言规则，分基本/严格/检查三种模式
- Claude Code 插件含 1 个技能、3 个 hook 与可选输出样式
- 配套 Python linter 输出 JSON 违规统计（em-dash、加粗、 slop 词汇等）
- 基于实际文档语料统计的 38 个外来语标记词表（data/terms.json）

## 适用场景

- 让 Claude Code/Codex 等 agent 用统一简明韩语风格写 README 与运维文档
- 用 linter 检查已有韩语文档与聊天回复的规则违规
- 在聊天机器人系统提示词中嵌入简明韩语回复规则

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L9: SimpleKorean은 LLM이 기술 문서와 채팅 답변을 쉬운 한국어로 쓰게 하는 에이전트 스킬입니다. 항공 정비 매뉴얼에 쓰는 통제 영어(controlled English, 쓸 단어와 문법을 정해 둔 영어
> L11: Agent Skills 표준을 읽는 에이전트에서 동작합니다. Claude Code, Cursor, Codex, Gemini CLI, OpenCode가 그 예입니다.

## 星数曲线

```mermaid
xychart-beta
    title "say8425/SimpleKorean 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-23 11 → 2027-01-01 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cf90314eb2d7` · [字段定义](../../DATASET.md)*
