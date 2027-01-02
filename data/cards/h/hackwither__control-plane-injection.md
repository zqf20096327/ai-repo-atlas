# hackwither/control-plane-injection

⭐ 4 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/hackwither/control-plane-injection) · [官网](https://labs.apisec.ai/research/control-plane-injection-multi-agent-systems) · 组织维护

**多智能体系统控制平面注入攻击的安全研究演示仓库**

由 APIsec Labs 发布的安全研究仓库，演示 Control-Plane Injection 攻击类：低权限参与者伪造控制平面字段（路由、终止、步数预算、共享状态写入），框架在未校验签发者时直接执行。附 4 个可插拔攻击通道的标准库玩具编排器、vuln/patched 对照差分测试，以及针对 Microsoft Agent Framework、Google ADK、AutoGen、LangGraph、toolhive 的真实案例 PoC 与披露记录。缓解方案为签发者-动作授权绑定。仓库本身不含 LLM 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个攻击通道（terminate/route/budget/shared_state）附 CONTROL/ATTACK 差分验证脚本
- 5 个真实框架案例含版本、伪造字段、披露状态与验证日期
- 缓解章节给出签发者-动作授权绑定的具体原则
- 纯标准库、内存内运行、无网络无 LLM

## 适用场景

- 研究多智能体框架中控制平面字段的信任边界问题
- 为自建 agent 编排系统设计签发者授权绑定检查
- 复现已披露框架实例的攻击路径与补丁行为

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: This repository demonstrates Control-Plane Injection, a class of attack in which a low-privilege peer forges a contr
> L54: Framework-agnostic toy orchestrator plus four pluggable channels. Standard library only, in-memory, no network, no 

## 星数曲线

```mermaid
xychart-beta
    title "hackwither/control-plane-injection 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d3f3fae063fa` · [字段定义](../../DATASET.md)*
