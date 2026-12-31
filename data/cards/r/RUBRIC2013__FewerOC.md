# RUBRIC2013/FewerOC

⭐ 22 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/RUBRIC2013/FewerOC) · 个人维护

**OpenCode 上下文压缩插件：裁剪旧工具输出以减少 token 消耗**

面向 OpenCode v2 的单文件插件：在每次模型请求前，由本地确定性路由器对旧的已完成工具结果生成更小的视图（折叠日志、源码声明骨架、JSON 压缩、去重、折叠被取代的读取），经整请求准入门估算变小后提交，不修改持久化历史。带句柄的省略视图可通过 feweroc_expand 恢复原文。单文件零配置，无遥测、无辅助模型调用；性能基准仅在 DeepInfra/Windows 11/OpenCode v2.5.1 下验证，许可证为专有免费软件。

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

- 本地确定性路由压缩旧工具输出，无辅助模型调用
- feweroc_expand 可按 digest 校验句柄恢复原文（单范围 16,000 字符上限）
- /feweroc-status 与 /feweroc-reset 提供本地节省估算与计数重置
- 2,240 集实时基准：合并 39.3% token 节省（CI 30.0–45.4%）

## 适用场景

- 为 OpenCode 编码会话降低重复上下文的 token 开销
- 长时间编码任务中控制 API 成本
- 需要可恢复省略内容并保留错误/警告模式的日志裁剪

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **FewerOC trims redundant old tool output from each OpenCode request — logs,
> L66: On every model request, a deterministic local router proposes smaller views of
> L84: - **Two models, one provider (DeepInfra), one OS (Windows 11), OpenCode v2.5.1.** Other providers, operating system

## 星数曲线

```mermaid
xychart-beta
    title "RUBRIC2013/FewerOC 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 23
    line [12, 22, 22]
```

2026-12-25 12 → 2026-12-31 22（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `39438bb2a0bb` · [字段定义](../../DATASET.md)*
