# chroneus/vibetrack

⭐ 30 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/chroneus/vibetrack) · 个人维护

**轻量 Python 实验追踪器：跨机器/消息渠道/编码 agent 记录与查询训练**

vibetrack 是一个 Python 实验追踪库，用 TensorBoard 兼容的 SummaryWriter API 记录标量、图像和视频到 SQLite 与本地媒体文件，并提供网页仪表盘浏览运行。支持把笔记本与云端运行的记录同步到共享 S3 兼容桶后合并查看，可将进度摘要推送到 Slack 或 Telegram，附带单进程基准数据（每秒标量写入量对比）。通过 CLI 的 JSON 输出和 MCP 服务器供编码 agent 发现、检查和排序运行。Apache 2.0 许可，pip 安装，MCP 模式要求 Python 3.10+。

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

- TensorBoard 兼容 SummaryWriter API，现有 add_scalar 调用可直接迁移
- 本地与云端运行通过 S3 兼容桶同步合并到同一仪表盘
- Slack/Telegram 定时推送训练摘要与媒体上传
- MCP 服务器暴露 list_runs/compare_runs/run_overview 工具供 LLM 客户端查询

## 适用场景

- 在训练脚本中替换 TensorBoard 记录并在浏览器查看曲线
- 把多台机器的实验运行合并到一个视图做对比
- 让编码 agent 查询哪个运行达到最低损失及其配置
- 训练过程中接收 Slack/Telegram 进度通知

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: vibetrack is a lightweight Python experiment tracker. Log metrics, images, and videos with TensorBoard-compatible `S
> L84: For an LLM client that supports the Model Context Protocol (MCP), start a standalone server on Python 3.10+.
> L91: Connect the client to `http://127.0.0.1:6117/mcp`. Ask it “Which run reached the lowest training loss, at what step

## 星数曲线

```mermaid
xychart-beta
    title "chroneus/vibetrack 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-22"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-23 29 → 2026-12-22 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `50297164dc2a` · [字段定义](../../DATASET.md)*
