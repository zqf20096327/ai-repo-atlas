# liuda1999/ryzen-ddr5-moe-deploy

⭐ 16 · C++ · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/liuda1999/ryzen-ddr5-moe-deploy) · 个人维护 · 中文 README

**Windows 双击即用的 Qwen4 MoE 本地推理部署套件**

把 llama.cpp 封装成面向 Windows 消费级硬件的本地推理套件：自动检测并下载 Qwen4-35B-A3B 社区 GGUF 量化模型（qwen4exp 架构，256 选 8 MoE），内置线程标定、MTP 投机解码、GPU prefill/纯 CPU 解码分路与显存门槛自动切换，提供密钥鉴权、局域网放行、OpenAI 兼容 API 与网页控制台。基准配置为 Ryzen 9 9950X + 64 GB DDR5-6000，32K 档实测约 20 t/s；要求 64 GB 内存（Q3_K_M 48 GB 起），仅限个人非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双击 bat 即完成环境检查、模型下载与启动，免装运行库
- 按显存自动分路：≥8GB 走混合卸载，否则纯 CPU 解码 + GPU prefill
- 内置 qwen4exp 定制内核与 hcq8 重定量化模型，MTP 投机加速自动启用
- OpenAI 兼容 API 与网页控制台，首次启动自动生成密钥

## 适用场景

- 在消费级 Ryzen + DDR5 台式机上跑 35B MoE 本地大模型
- 给局域网内设备提供带密钥鉴权的本地 LLM API
- 按上下文长度在 7 个档位间选择内存与上下文预算

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: > **核心目的**：把 **Qwen4-35B-A3B**（MoE 256 选 8，社区 heretic + uncensored 量化版）封装成
> L6: > **双击即用**的 Windows 本地推理套件：自动检测/下载模型、启动预热、密钥鉴权、局域网访问、
> L33: 把 llama.cpp 封装成**双击即用**的本地 MoE 推理套件：模型下载、内存预算、指令集变体、
> L296: OpenAI 兼容，端口固定 **35035**（刻意避开 8080 / 8000 / 11434）。

## 星数曲线

```mermaid
xychart-beta
    title "liuda1999/ryzen-ddr5-moe-deploy 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 17
    line [8, 10, 11, 12, 13, 14, 15, 16, 16]
```

2026-11-25 8 → 2027-01-01 16（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2fe1c60055ac` · [字段定义](../../DATASET.md)*
