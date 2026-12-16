# marcusquinn/aidevops

⭐ 488 · Shell · MIT · 推送 2026-12-15 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**为开发者和团队提供 AI 代理自动化 DevOps 的 OpenCode 插件框架**

aidevops.sh 是一个 OpenCode 插件与 AI DevOps 框架，提供 17 个主代理、2,250+ 子代理、2,218 个辅助脚本与 111 个 slash 命令，覆盖从意图到验证交付的完整流程。机制上按需加载上下文、做模型路由分级（simple/standard/thinking）、门控高风险操作、保留证据与经验。通过后台自动更新器每 10 分钟更新；支持 Apple container 沙箱（可选）与 Firecracker 探测。MIT 许可，经 npm 与 Homebrew 分发。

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

- 17 主代理 + 2,250+ 子代理 + 111 slash 命令的代理清单
- provider-neutral 的 simple/standard/thinking 工作负载路由分级
- Pulse 每 2 分钟调度无头 worker，处理 auto-dispatch 标签的 issue
- 秘密管理、提示注入防御、源访问审批与审计轨迹

## 适用场景

- 在 OpenCode 中用自然语言驱动从实现到 PR 的完整交付流程
- 无人值守地让 worker 自动处理仓库中标记的 issue
- 集中管理多个模型账号的凭据池并按速率限制轮换

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L6: plugin and AI DevOps framework for carrying work from intent to a verified
> L206: - **Routing:** provider-neutral `simple`, `standard`, and `thinking` workload tiers

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 453 --> 491
    line [456, 467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488]
```

2026-11-17 456 → 2026-12-16 488（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `4c01b252b96c` · [字段定义](../../DATASET.md)*
