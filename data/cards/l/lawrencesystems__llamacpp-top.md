# lawrencesystems/llamacpp-top

⭐ 27 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lawrencesystems/llamacpp-top) · 组织维护

**llama.cpp 服务器的终端 top 式监控仪表盘**

单文件 Python 工具（仅标准库，3.8+），读取 llama-server 自身 HTTP API（/metrics、/slots、/v1/models 等）及主机 sysfs/hwmon，在终端绘制服务器监控面板：多驻留模型的 Slots/吞吐、投机解码各位置接受率、GPU/CPU 硬件遥测、日志尾部与提示。特别处理 router 模式多模型场景，也兼容 Gufo 引擎。硬件面板限 Linux/macOS；llama.cpp 服务器须以 --metrics 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件、零依赖、无 web server、不占额外端口
- router 模式逐模型采集 /metrics 与 /slots，每模型独立 Slots 面板
- 投机解码按 draft position 的接受率展示
- 支持 --once/--json/--raw 脚本化输出

## 适用场景

- 监控运行 --models-preset 的 llama-server 路由器上多个驻留模型
- 调参投机解码 draft 深度时查看各位置接受率
- 脚本/cron 定期抓取服务器指标快照

## 场景标签

 · 领域:LLM 基础设施/监控

## 证据(README 行号)

> L3: A `top`-style terminal dashboard for **llama.cpp** servers — single-model and
> L76: - A `llama-server` started with **`--metrics`** (see Troubleshooting) —

## 星数曲线

```mermaid
xychart-beta
    title "lawrencesystems/llamacpp-top 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 29
    line [3, 6, 13, 21, 26, 27, 27]
```

2026-12-25 3 → 2027-01-02 27（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `40726252701f` · [字段定义](../../DATASET.md)*
