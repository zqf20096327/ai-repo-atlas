# Strategic-Automation/violin

⭐ 213 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Strategic-Automation/violin) · [官网](https://strategic-automation.github.io/violin/) · 组织维护

**Hermes Agent 的授权渗透测试 agent 配置档案**

作为 Hermes Agent 的 profile 存在：包含 48 个路由式 playbook、24 条参考与 13 个模板，目标命令须经 violin_guard 执行守卫检查范围、阶段、技能绑定、历史与并发，并写入 Ed25519 签名的执行回执。自身不存储凭据，provider 与工具后端来自 Hermes。要求 Hermes ≥0.21.5、Python 3.11+ 与 uv，CLI 安全工具依赖 Kali Linux 或 Parrot OS，且仅在拥有授权范围内使用；静态检查不能替代网络出口控制与人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个路由式 playbook 与必需的 violin_guard 执行守卫
- Ed25519 签名的执行回执与离线报告导出/核验
- 浏览器范围检查：调用前检查工具参数并隔离越界输出
- 基于 Docker 的基准测试与兼容性证据文档

## 适用场景

- 在书面授权范围内让 agent 执行渗透测试流程
- 需要带签名回执的执行审计与证据留存
- 在 Hermes Agent 中以插件化方式扩展安全测试工具集

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: Violin is a penetration-testing profile for Hermes Agent. It routes target commands through `violin_guard` to check
> L35: Run an authorized penetration test against example.com.
> L42: - Kali Linux or Parrot OS for CLI security tools

## 星数曲线

```mermaid
xychart-beta
    title "Strategic-Automation/violin 星数(近 14 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 166 --> 219
    line [170, 171, 173, 175, 176, 177, 180, 191, 208, 213, 214, 215, 213, 213]
```

2026-12-09 170 → 2027-01-01 213（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `946d0ceee02e` · [字段定义](../../DATASET.md)*
