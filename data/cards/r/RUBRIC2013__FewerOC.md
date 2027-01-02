# RUBRIC2013/FewerOC

⭐ 36 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/RUBRIC2013/FewerOC) · 个人维护

**OpenCode 插件：压缩旧工具输出以减少 token 消耗**

OpenCode 的单文件插件，在每次模型请求前由本地确定性路由器对旧的已完成工具输出提出更小的视图（折叠日志、声明骨架、JSON 压缩、去重），经整体重算的准入门确认变小后才提交；带句柄的省略视图可通过 feweroc_expand 恢复原文。零配置、无遥测、无辅助模型调用、自身不发起网络请求；不修改持久化历史。基准仅在 DeepInfra 单一供应商、Windows 11、OpenCode v2.5.1 上验证，无第三方独立安全审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地确定性路由器压缩旧工具输出，无辅助模型调用
- feweroc_expand 支持摘要校验的句柄恢复原文（单段 16,000 字符上限）
- 提供 /feweroc-status 与 /feweroc-reset 本地统计与重置命令
- 2240 集直播矩阵测得合并 39.3% token 节省（v1.5.1 构建）

## 适用场景

- 长会话编码任务中降低重复发送旧上下文的 token 开销
- 在按 token 计费的 API 用量下控制模型请求成本
- 查看插件对本地请求的节省估算

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **FewerOC trims redundant old tool output from each OpenCode request — logs,
> L24: opencode plugin add feweroc
> L66: On every model request, a deterministic local router proposes smaller views of

## 星数曲线

```mermaid
xychart-beta
    title "RUBRIC2013/FewerOC 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 38
    line [12, 22, 36, 36]
```

2026-12-25 12 → 2027-01-02 36（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `340526d9adea` · [字段定义](../../DATASET.md)*
