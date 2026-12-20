# epoko77-ai/tokenhabit

⭐ 20 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/epoko77-ai/tokenhabit) · [官网](https://pypi.org/project/tokenhabit/) · 个人维护 · 中文 README

**扫描 Claude Code 日志、定位浪费 token 使用习惯的 CLI**

离线扫描本地 `~/.claude/projects/**/*.jsonl` 日志，量化 11 类可在日志中直接测量的 token 浪费习惯（如重复读文件、会话中切换模型、超限上下文拖行等），输出排名与可粘贴的修复建议；全部 31 个模式目录的深入辅导由配套 Claude Code 技能承担。不做任何 LLM 调用、零第三方依赖；数值为近似趋势而非精确账单，子代理转录默认排除，仅 opt-in 的 `--ccusage` 会联网调用 ccusage。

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

- 11 类可定量检测的习惯 + 31 模式目录，输出排序与即时修复项
- 零 LLM 调用、零依赖，仅读取本地 ~/.claude 日志，离线运行
- 浪费分四类区分：实测/换算/启发式/信号，并声明为近似值
- 价格与倍率全部回溯到供应商官方文档

## 适用场景

- 查看自己用 Claude Code 时哪些习惯在消耗 token
- 以趋势近似了解上下文超载、重复读取等行为占比
- 配合 ccusage 将总账单与成因习惯对照分析

## 场景标签

 · 领域:LLM 基础设施/成本监控

## 证据(README 行号)

> L12: **무엇이 당신의 Claude Code 토큰을 새게 하는가?** 로컬 로그를 스캔해 한 줄로 알려줍니다.
> L16: LLM 호출 0회. 의존성 0개. 내 `~/.claude` 로그 위에서 오프라인으로 작동합니다 — 네트워크를 쓰는 건
> L118: tokenhabit은 전체 31패턴 카탈로그 인터랙티브 코칭(세션 진단·프롬프트 재작성·런타임 가드 훅)을 위한 Claude Code **스킬**로도 제공됩니다. `skill/` 참고. CLI는 빠른 오프

## 星数曲线

```mermaid
xychart-beta
    title "epoko77-ai/tokenhabit 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `189dc71ee326` · [字段定义](../../DATASET.md)*
