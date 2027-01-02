# niklasfrick/spark-dashboard

⭐ 151 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**Linux + NVIDIA GPU 主机的硬件与 LLM 推理监控面板**

一个 Rust 单二进制监控工具：每 500ms 采样 GPU、CPU、内存、磁盘与网络指标，自动发现主机上运行的推理引擎并采集吞吐、首 token 延迟、队列、KV 缓存等指标，在可自定义拖拽布局的网页面板上展示，支持历史图表、内置告警与只读公共面板。通过 cargo 安装为 systemd 服务或以 Docker 运行，需 Linux 主机配 NVIDIA 驱动，提供无 GPU 的演示模式。面板监听 0.0.0.0 且默认无登录，README 提示需绑定 127.0.0.1 保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 500ms 采样 GPU/CPU/RAM 等硬件指标与引擎推理指标
- 自动发现进程与容器中的推理引擎，无需配置
- 可拖拽自定义布局、页面稳定 URL、轮播墙面展示
- cargo 安装为 systemd 服务或 Docker 运行，含无 GPU 演示模式

## 适用场景

- 在一台 DGX 或工作站上集中查看 GPU 与推理引擎的实时状态
- 监控 vLLM/SGLang 等服务的吞吐、首 token 延迟与 KV 缓存
- 在墙面显示屏上轮播展示服务器运行情况

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: Spark Dashboard shows what the GPUs, the host and the inference engines on a machine are
> L14: doing right now, on one page that you arrange. One Rust binary samples the hardware, finds
> L44: |&nbsp;vLLM|Throughput, latency, requests, KV and prefix cache|Nothing|

## 星数曲线

```mermaid
xychart-beta
    title "niklasfrick/spark-dashboard 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22", "2027-01-02"]
    y-axis "stars" 143 --> 152
    line [144, 145, 146, 147, 149, 150, 151, 151]
```

2026-12-04 144 → 2027-01-02 151（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `08c201b71c19` · [字段定义](../../DATASET.md)*
