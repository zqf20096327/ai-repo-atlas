# frodosik/vram-mux

⭐ 3 · Go · MIT · 推送 2026-11-19 · [GitHub](https://github.com/frodosik/vram-mux) · 个人维护

**单 GPU 上多路复用多 LLM 引擎并加速 KV 缓存切换的反向代理**

Go 编写的反向代理，在单卡上多路复用多个引擎进程（Strata 与 llama-server）：驻留排空调度避免模型乒乓切换，硬件空闲显存门控读取 AMD amdgpu sysfs 与 NVIDIA nvidia-smi，并按消息哈希链将 KV 会话保存至 NVMe（带前缀索引），把模型切换后的重新预填充从数十秒缩短到数百毫秒。客户端无需修改，将请求指向代理即可；未配置 --session-dir 时为纯透传代理。要求 Go 1.26+，各引擎需开启会话文件保存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前缀索引的 NVMe KV 会话保存/恢复，切换后恢复耗时 84–389 ms（README 实测数据）
- 驻留排空调度与硬件空闲显存门控（amdgpu sysfs + nvidia-smi）
- 多引擎多路复用：每条路由独立 base URL、api key 与 dialect（strata/llama）
- Prometheus 指标（/metrics、/requests、/health）与 systemd 示例单元

## 适用场景

- 单 24 GB GPU 上同时跑多 agent 编排的多个模型，减少切换时的重新预填充
- subagent fork 或回退到旧对话轮次时恢复引擎缓存
- 为本地 LLM 引擎集群做统一入口与显存仲裁

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **What vram-mux does.** A drop-in reverse proxy that multiplexes one GPU across engine processes: **resident-drain
> L54: Go 1.26 or newer. Each engine must have session files turned on (Strata: `"slot_save_path"` / `--slot-save-path DIR
> L59: go install github.com/frodosik/vram-mux/cmd/vram-mux@latest

## 星数曲线

```mermaid
xychart-beta
    title "frodosik/vram-mux 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `df9ca7ef1e98` · [字段定义](../../DATASET.md)*
