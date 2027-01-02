# kennss/SiliconScope

⭐ 1,073 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kennss/SiliconScope) · [官网](https://siliconscope.calidalab.ai/) · 个人维护

**无 sudo 的 Apple Silicon 系统监控器，含 ANE 与本地 LLM 负载追踪**

面向 Apple Silicon Mac 的原生 SwiftUI 仪表盘与菜单栏工具，无 sudo 读取 CPU（E/P 核）、GPU、内存带宽、功耗与温度；独有显示 Neural Engine 与 Media Engine 占用。AI Workload 卡片判定本地模型推理受限于带宽/算力/热量/内存压力，AI Runtime 卡片显示已加载模型与可容纳的最大模型，并可测量 tokens/s 与 tokens/Wh。通过 agent 将其他 Mac、Linux GPU 主机（含 Ollama 模型与 ComfyUI 队列）纳入同一窗口，Android 应用可远程查看。基于私有 IOReport 接口，无法上架 Mac App Store。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Neural Engine / Media Engine 占用与内存带宽追踪（Activity Monitor 不提供）
- AI Workload 卡片判定本地模型瓶颈，Measure tok/s 输出 tokens/s 与 tokens/Wh
- Fleet 跨机监控：Mac、Linux GPU 主机、服务器/NAS 经加密连接汇总，Android 应用远程查看
- Record/Replay 将全部指标存盘并回放；SiliconScopeCore 可作为 Swift 库链接

## 适用场景

- 观察本地 LLM 推理跑在哪个引擎、瓶颈在带宽还是算力
- 在菜单栏常驻 CPU/GPU/ANE 等单项指标
- 集中监控多台 Mac 与 Linux GPU 主机的负载
- 录制性能毛刺并事后回放分析

## 场景标签

 · 领域:系统工具/硬件监控

## 证据(README 行号)

> L20: **See what your Apple Silicon Mac is really doing, without `sudo`.** SiliconScope is a native
> L80: The **AI Workload** card says which engine is working and what holds it back: memory bandwidth,
> L22: what Activity Monitor and terminal monitors don't: the **Neural Engine**, the **Media Engine** and

## 星数曲线

```mermaid
xychart-beta
    title "kennss/SiliconScope 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 1044 --> 1074
    line [1046, 1051, 1053, 1052, 1054, 1055, 1056, 1059, 1058, 1059, 1061, 1062, 1066, 1069, 1072, 1072]
```

2026-12-04 1,046 → 2027-01-02 1,072（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9bd33e2bfed6` · [字段定义](../../DATASET.md)*
