# PenglinChina/footgun-guard

⭐ 77 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/PenglinChina/footgun-guard) · 个人维护 · 中文 README

**给 AI 编码 agent 的 GuardList 守卫：覆盖 80 条跨语言 footgun**

四层结构的静态守卫工具：指令层（SKILL.md/AGENTS.md 提示词）、确定性检测层（61 条规则，零依赖、无 AST、无网络）、编辑后反馈层（hook 以 additionalContext 回灌 agent）、门禁层（退出码与 SARIF/GitHub CI 上传）。覆盖 C、C++、C#、Java、JS/TS、Python、Go、Rust。需求源为双语同构的两份 GuardList 文本，由测试强制一致性；19 条无法机械判定的条目显式保留为人工清单。README 明确说明检测输出的已知漏报与假阳性来源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层结构：指令、确定性检测、编辑后 hook 反馈、CI 门禁（SARIF/退出码）
- 覆盖 8 种语言的 80 条 footgun，其中 61 条可自动检测、19 条留人工清单
- 零依赖检测引擎，无 AST、无网络调用
- 一个安装器生成 20 个宿主目录（Claude Code/Cursor/Codex 等）

## 适用场景

- 给团队的 AI 编码 agent 接入编辑后 footgun 提醒
- 在 CI 中用 SARIF 上传检测结果做合并门禁
- 为英语/中文项目分别加载同构的双语规则清单

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: GuardList 守卫：让 AI 在**写代码、查代码、读代码、交付汇报**时避开 80 条已知 footgun（代码写法 + 交付物质量）。
> L17: |② 测量层|确定性检测器|`src/rules/*.js` + `src/engine/`：80 条里 61 条做成规则（19 条确定性 + 42 条启发式），19 条诚实留在人工清单（12 条共通 + 7 条语言特有）；零依赖
> L18: |③ 反馈层|编辑后回灌|`src/commands/hook.js` + `hooks/`：hook 把发现以 `additionalContext` 塞回 agent，永远非阻塞|

## 星数曲线

```mermaid
xychart-beta
    title "PenglinChina/footgun-guard 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-12-05 77 → 2026-12-06 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `dfd9645278bb` · [字段定义](../../DATASET.md)*
