# N0b1e6/Ncode

⭐ 88 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/N0b1e6/Ncode) · 个人维护 · 中文 README

**授权渗透测试 agent：人机协同门控、证据闭环的单机安全工具**

单机运行的授权渗透测试 agent，构建在 pi 之上编进单个二进制。用户给出目标与授权边界，主代理登记资产台账、派发一次性 worker 执行并落库，巡检续派出洞即止；授权扩项与最终验收由渗透人员决定。门禁 fail-closed（gov.cn/edu.cn/.mil 永久拒绝），findings 带验证细节，toolcall 全量审计入库并可经 WebUI 按资产回放。知识库支持 rg 全文检索，report 从 db 确定性生成。仅限已获书面授权的渗透测试使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调度与执行分离：资产台账 + 一次性 worker 派发 + 巡检续派
- 门禁 fail-closed：硬底线与 blocked（含 CIDR）代码强制拒绝
- 证据闭环：findings 带验证细节，toolcall 全量审计可回溯
- 双后端 worker：默认 claude（Agent SDK），可切 pi 原生工具链省 token

## 适用场景

- 在书面授权范围内执行自动化渗透测试并留存审计证据
- 团队按 scope.json 管控进攻边界与越界尝试
- 从测试结果确定性生成资产概览与 findings 报告

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **授权渗透测试 agent —— 人机协同、强门禁、证据闭环。**
> L17: Ncode 是单机运行的授权渗透测试 agent：你给出目标与授权边界，主代理登记资产台账、按台账派发一次性 worker 执行并落库，巡检续派直到出洞即止。它不是无人全自动流水线——授权扩项、进攻节奏与最终验收始终由渗透人员决定
> L68: - **worker 后端**：`claude` 默认（Claude Code Agent SDK，能力强；凭据 env > 项目配置 > pi 派生）；`pi --mode rpc` 省 token、用原生工具链

## 星数曲线

```mermaid
xychart-beta
    title "N0b1e6/Ncode 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1 --> 89
    line [8, 9, 10, 11, 13, 15, 17, 82]
```

2026-12-02 8 → 2026-12-16 82（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `fd2d95c53509` · [字段定义](../../DATASET.md)*
