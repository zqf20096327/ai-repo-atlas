# 0xwi11iam/Suijin

⭐ 85 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/0xwi11iam/Suijin) · 个人维护

**给漏洞赏金猎人与 CTF 选手的自主 Web 渗透测试 agent 框架**

基于 LangGraph 的自主红队/Web 渗透测试框架：对指定目标执行侦察、利用、后渗透与报告生成，发现需运行 POC 并匹配目标派生标记后才计为确认，证据做内容寻址防篡改。支持多 agent 蜂群协作、会话发现、一次性沙箱容器运行、跨任务记忆与死账本去重；带操作员控制台可暂停、转向、接管任意 agent。面向漏洞赏金猎人、渗透团队、CTF 选手与安全研究者，内置含 22 个 flag 的本地靶场实验室。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确认发现须运行 POC 并匹配唯一目标标记，证据内容寻址防篡改
- 多 agent 蜂群：协调器分派、会话网格共享死路、跨目标隔离
- 确定性观察引擎从累积证据检测 IDOR 与访问控制缺陷
- suijin box 一键构建密封 Linux 容器运行环境

## 适用场景

- 加载赏金计划规则后对 in-scope 目标自动化挖掘并获取已验证发现
- 授权渗透测试中用多 agent 并行分工覆盖目标面
- CTF 练习中切换 flag 导向模式刷内置靶场
- 研究者用链验证测试与基准评分评估 agent 改动效果

## 场景标签

`Agent 框架` `多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Your team of fully autonomous web app pentesters and red teamers for any situation.
> L35: You tell it what to test. It maps the product landscape, spawns the right
> L39: post-exploitation, report — like a pentester who never gets tired,

## 星数曲线

```mermaid
xychart-beta
    title "0xwi11iam/Suijin 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 18 --> 91
    line [24, 25, 33, 43, 44, 49, 51, 53, 54, 55, 78, 85, 85]
```

2026-11-13 24 → 2026-12-12 85（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `288917552fa3` · [字段定义](../../DATASET.md)*
