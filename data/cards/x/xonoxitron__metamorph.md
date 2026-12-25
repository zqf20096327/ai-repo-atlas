# xonoxitron/metamorph

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/xonoxitron/metamorph) · 个人维护

**给红队/漏洞研究者的零日漏洞挖掘 Agent Skill 与 CLI**

METAMORPH 是一个九阶段漏洞研究工作流工具：映射目标→枚举 CVE/KEV→隔离 PoC→补丁 diff→建模利用原语→实验室验证→新颖性排除→武器化/CVE 草案→加固检测，每阶段设有校验门，`validate --strict` 强制 16 项检查。运行形态为任意 SKILL.md agent（Claude Code、Codex、Hermes 等）加纯标准库 CLI，建议搭配未审查/abliterated 模型完成利用部分。面向红队、APT 模拟、漏洞赏金猎人与利用开发人员，README 附授权与免责声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九阶段漏洞研究流水线，每阶段一个工件与一道校验门（16 gates）
- trap/trap-bypass/stealth 检测并绕过反 AI agent 防御栈（47 类发现）
- 支持任意 SKILL.md agent 运行时与 OpenAI 兼容端点，--provider 支持 6 种
- PoC 隔离、哈希与 lint 流程，产出可过 CNA 审查的 CVE 5.1 草案

## 适用场景

- 在授权实验室中对目标版本做 CVE 映射与补丁 diff 分析
- 验证公开 PoC 并生成可复现的利用原语与可靠性数据
- 排查漏洞变体并准备带先行文献表的 CVE 申请材料
- 在受 AI agent 防御保护的目标上做侦察前的 trap 检测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L4:  An Agent Skill and operator CLI for the full zero-day pipeline, from a pinned build to a
> L23: |**Runtime**|Any SKILL.md agent (Claude Code, Codex, Hermes, custom) + a stdlib-only CLI|
> L202: `--provider` supports `openai`, `anthropic`, `ollama`, `lmstudio`, `openrouter`, and `venice`.

## 星数曲线

```mermaid
xychart-beta
    title "xonoxitron/metamorph 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5205abe10375` · [字段定义](../../DATASET.md)*
