# roman-ryzenadvanced/headroom-skill

⭐ 10 · Python · Apache-2.0 · 推送 2026-06-17 · [GitHub](https://github.com/roman-ryzenadvanced/headroom-skill) · [官网](https://github.com/roman-ryzenadvanced/headroom-skill) · 个人维护

**面向编码 Agent 的便携式 token 压缩技能规则与脚本集**

从 chopratejas/headroom 蒸馏出的可移植技能：将 Headroom 的六类压缩变换（JSON 精选、代码 AST 压缩、日志压缩、搜索结果 BM25 筛选、缓存对齐、滚动窗口）改写为可放入 agent 上下文的 markdown 规则，并附带纯 Python 标准库实现的辅助脚本。支持三种集成方式：作为 agent 规则文件（CLAUDE.md/AGENTS.md）、作为独立脚本调用、或注入系统提示词。适用于无法运行代理二进制的沙箱或受限网络环境；脚本为 stdlib-only，无需 pip 安装。上游另有 Rust+ML 实现，作者建议可安装时优先使用原版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类 Headroom 压缩变换的规则文件与 Python stdlib 脚本一一对应
- 免安装：git clone 后即用，脚本零第三方依赖、无代理
- 三种集成模式：agent 规则文件、独立脚本、系统提示词片段
- 压缩可逆：原始内容缓存于 .headroom-cache/ 供按需取回

## 适用场景

- 在无法运行长期代理的沙箱 agent 中压缩工具输出
- 压缩 50KB 级工具结果再粘贴进下一轮对话以省 token
- 为多种编码 agent 统一注入输出冗长度（verbosity L0–L4）控制规则

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A portable, framework-agnostic **skill** that teaches any coding agent (Claude Code, Codex, Cursor, Aider, Hermes,
> L11: **This repo is the *technique set* behind Headroom, distilled into a portable skill that any agent can apply *in-co

## 星数曲线

```mermaid
xychart-beta
    title "roman-ryzenadvanced/headroom-skill 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f4b53d6ca672` · [字段定义](../../DATASET.md)*
