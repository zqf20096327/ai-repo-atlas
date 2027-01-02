# JeongSoonMin/herdr-plugin-llmon

⭐ 3 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/JeongSoonMin/herdr-plugin-llmon) · 个人维护

**Herdr 插件：监控本地 LLM 服务并卸载已加载模型**

为 Herdr 终端环境提供的 TUI 插件，从 Ollama、LM Studio、llama.cpp、MLX/vLLM 等 OpenAI 兼容服务器及自定义端点读取已加载模型列表，支持单个与批量卸载、3s/10s 定时刷新、多端点启停与连接测试。卸载方式按后端区分：API 调用、`lms unload`/`ollama stop`，或对确认为本地的进程发送 SIGTERM。需 Node.js 20+，可通过 `herdr plugin install` 安装并绑定快捷键，也可用 node 独立运行，支持交互 TUI、单次快照与 JSON 输出。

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

- 读取多后端已加载模型：Ollama、LM Studio、llama.cpp、MLX/vLLM/OpenAI 兼容端点
- 单个/全部模型卸载，本地进程停止前需 y/N 确认
- 端点配置可视化管理：启停、测试连接、增删改、恢复默认
- 支持 popup/split pane 两种展示及独立 node 运行模式（含 --once/--json/--unload-all）

## 适用场景

- 本地跑多个 LLM 服务时查看哪些模型占用了内存
- 一键卸载不再使用的模型释放资源
- 在 Herdr 终端里通过快捷键随时调出模型监控面板

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Local LLM model monitor & unload TUI plugin for Herdr.
> L5: Displays loaded models from **Ollama**, **LM Studio**, **LM Studio Bionic** (`127.0.0.1:1235`), **llama.cpp**, **MLX

## 星数曲线

```mermaid
xychart-beta
    title "JeongSoonMin/herdr-plugin-llmon 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c8654ad8dad2` · [字段定义](../../DATASET.md)*
