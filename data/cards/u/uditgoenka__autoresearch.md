# uditgoenka/autoresearch

⭐ 7,020 · Shell · MIT · 推送 2026-12-29 · [GitHub](https://github.com/uditgoenka/autoresearch) · [官网](https://udit.co/projects/autoresearch) · 个人维护

**给 Claude Code 等编程代理加入自动迭代改进循环的技能包**

以 Claude Code Skill 形式分发的自动迭代工具：给定目标与可量化指标后，循环执行修改→验证→保留/回滚，git 历史与 TSV 日志作为记忆，失败变更自动还原。v2.2.0 提供编排器，可用自然语言目标自动分类并循环至完成；支持 fork 分支摆脱平台期、12 个自包含命令文件以降低 token 消耗。支持 Claude Code、OpenCode、OpenAI Codex、pi、Muse 五种代理；hook 防护仅在 Claude Code 与 pi 上提供，且声明为纵深防御而非安全沙箱。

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

- Modify→Verify→Keep/Discard 自动迭代循环，git 历史与 TSV 日志作为记忆
- 编排器接受自然语言目标，自动推导 Success 判定并循环执行
- 平台期时 fork 新上下文分支并保留最优提交（含随机/Advisor 引导两种模式）
- 提供 14 个子命令：debug/fix/security/ship/regression 等

## 适用场景

- 夜间无人值守提升测试覆盖率或压缩包体积等指标
- 用假设迭代循环猎捕代码库中的 bug
- 推送前对变更做稳定性回归门禁
- 对架构决策做多角色对抗式辩论

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Claude Code Skill
> L25: **Supports Claude Code, OpenCode, OpenAI Codex, pi, and Muse for the core skill, bundled runtime, installation, and
> L51: LOOP (N iterations or until done):

## 星数曲线

```mermaid
xychart-beta
    title "uditgoenka/autoresearch 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 6871 --> 7033
    line [6884, 6888, 6896, 6902, 6906, 6910, 6917, 6921, 6926, 6929, 6942, 6944, 6955, 6960, 6965, 6973, 6976, 6981, 6985, 6986, 6991, 6994, 6997, 7001, 7003, 7020]
```

2026-12-01 6,884 → 2026-12-30 7,020（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e6787d457bb9` · [字段定义](../../DATASET.md)*
