# AliceArchiveX/CausalElastic-750B

⭐ 73 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AliceArchiveX/CausalElastic-750B) · 个人维护

**在消费级 Windows 电脑上本地运行 DeepSeek-V4.1-Flash 748B 官方权重的推理引擎**

提供在 8 GB 显卡 + 32/64 GB 内存的 Windows 消费级 PC 上直接读取官方 475.26 GiB safetensors 权重的本地推理服务。核心机制为在线 RAM 内 3.50 bpw 转码、置信度门控稀疏路由、GPU Hot-Hub 缓存与按需 NVMe 升温读取，默认不写盘。提供三种模式（严格精确 / 动精度自适应 / 0-SSD 预览）、标准 OpenAI /v1 API、Web UI 模式切换、thinking-effort 控制、并行工具调用与分级 1M 上下文，并附可复现基准脚本与原始日志。官方学术基准尚未运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接只读挂载官方 475.26 GiB safetensors，默认 0 字节写盘、无需第三方 GGUF
- 置信度门控稀疏路由 + 在线 RAM 内 3.50 bpw 转码的 Adaptive 模式（4.4–7.2 tok/s）
- 标准 OpenAI /v1 API，兼容 OpenCode、Cline、DeepSeek Harness 等客户端
- 附独立离线 3D 路由可视化浏览器与可复现基准工具

## 适用场景

- 在消费级 Windows 电脑上本地运行 748B 大模型进行对话与编码
- 通过 OpenAI /v1 API 接入现有编码代理客户端
- 以 3D 可视化观察 40 层 × 15,360 专家的实时路由

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run the official `DeepSeek-V4.1-Flash-1214` (748B / `475.26 GiB`) checkpoint directly on Windows consumer PCs from
> L11: - **Full inference features & hardware scaling**: Full 40-layer routing, native thinking-effort control (`20 / 50 /

## 星数曲线

```mermaid
xychart-beta
    title "AliceArchiveX/CausalElastic-750B 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 79
    line [10, 42, 53, 59, 61, 62, 66, 67, 70, 73, 73]
```

2026-12-21 10 → 2027-01-01 73（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cceca39b937a` · [字段定义](../../DATASET.md)*
