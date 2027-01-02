# KyokoTanaami/strata-relic

⭐ 117 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/KyokoTanaami/strata-relic) · 个人维护

**让 12GB RTX 3060 在 Windows 上运行大 MoE 模型的 CUDA 补丁**

基于 Strata v0.2.47 引擎的 38 文件 Windows CUDA 补丁，使 Qwen4-35B-A3B MoE 模型的权重分布在显存、系统内存与 SATA SSD 上运行。提供 v0.3.0 便携版 ZIP（捆绑 strata.exe、cuBLAS、内嵌 Python、WebUI 与 API 服务器），含 launch.cmd 交互菜单、预设保存、多 GPU 层切分与 LAN 模式。作者称在 12GB RTX 3060 上实测 160.8 tok/s 与 512K 上下文，未启用 fast-math。也提供从源码构建的 CMake/Ninja 流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 便携版 ZIP 免编译，捆绑 CUDA 13 运行时与内嵌 Python 3.12
- 权重跨 VRAM/RAM/SSD 分层加载，支持最高 1M 上下文菜单选项
- 精确 FP32 wide hyper-connections 内核与 Windows WDDM 显存预算保护
- /v1 OpenAI 兼容与 /v1/messages Anthropic 兼容端点

## 适用场景

- 在 12GB 显存的消费级显卡上本地运行 35B MoE 模型
- 需要 OpenAI 兼容 API 供本地客户端调用
- Windows 下从源码构建带严格浮点精度的推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: # strata-relic: Qwen4-35B-A3B on a 12 GB RTX 3060
> L5: Rebased onto **Strata v0.2.47** (engine `0.1.99`), `strata-relic` runs Qwen4-35B-A3B across GPU VRAM, system RAM, an
> L11: 1. Extract the ZIP to a writable folder. It bundles `strata.exe` (CUDA 13, SM 75 through SM 120 + PTX), cuBLAS, emb

## 星数曲线

```mermaid
xychart-beta
    title "KyokoTanaami/strata-relic 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 89 --> 109
    line [90, 97, 108, 108]
```

2026-12-30 90 → 2027-01-02 108（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5e0c51e7ca99` · [字段定义](../../DATASET.md)*
