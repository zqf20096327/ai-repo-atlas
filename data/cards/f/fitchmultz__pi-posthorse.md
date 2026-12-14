# fitchmultz/pi-posthorse

⭐ 297 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/fitchmultz/pi-posthorse) · 个人维护

**给 Pi 编码代理做无摘要上下文滚动续接的扩展**

Posthorse 是 Pi 编码代理的扩展包（npm 包形式），在长任务中将对话滚动到全新上下文窗口，且不使用模型自动生成的摘要替代压缩；改为依赖显式任务笔记（notes 工具）、完整会话转录与有界恢复记录，模型继续前需自行读取笔记并核对现场状态。自动滚动保留近期消息尾部并复用 Pi 的 compaction 配置，另提供 new_context、get_context_remaining、history 等工具与 /new-context 手动命令。README 明确支持官方 Pi 1.0+ 与 fitchmultz/pi 分支，Windows 为 best-effort 支持；不联网，笔记以明文存放于 .pi/notes/。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无摘要滚动：自动滚动不调用模型总结，依赖任务笔记与恢复记录
- 提供 new_context / get_context_remaining / notes / history 四个模型可调用工具
- history 搜索支持图片，可跨同项目其他会话与嵌套子代理运行
- 零网络请求，笔记为明文文件且 fork 拥有独立私有副本

## 适用场景

- 长编码任务中让 Pi 在新上下文窗口继续而不丢任务状态
- 希望保留完整原始转录而非摘要式压缩的工作流
- 在仓库 fork 与父仓库间分别维护各自的任务笔记

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Posthorse starts fresh context windows for long Pi tasks without an automatic model-generated summary of the work. O
> L16: pi install npm:pi-posthorse
> L48: These tools are available to the model:

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-posthorse 星数(近 9 点)"
    x-axis ["2026-11-15", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-14"]
    y-axis "stars" 287 --> 299
    line [288, 289, 288, 289, 295, 297, 298, 297, 297]
```

2026-11-15 288 → 2026-12-14 297（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c0d2343baf35` · [字段定义](../../DATASET.md)*
