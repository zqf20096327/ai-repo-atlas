# pepuscz/strix-halo-llm

⭐ 43 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/pepuscz/strix-halo-llm) · 个人维护

**在 BOSGAME M5 上部署六个大模型的 Ansible 配方与实测数据**

为 BOSGAME M5（Ryzen AI Max+ 395 / Radeon 8060S / 128 GiB RAM）提供六个模型的固定版本 Ansible 部署配方与实测结果，其中三个配置扩展一或两块经 OCuLink 连接的 RX 7900 XTX 外接 GPU。每个模型给出 decode/prefill 速度（tok/s）、30 项编码与数学任务通过数、perplexity 等指标，并按是否外接 GPU、量化格式（EXL3、GGUF 类 UD/IQ 等）分列多套配置。安装器校验硬件与模型文件、构建运行时并启用本地推理服务（127.0.0.1 端口）；要求 Ubuntu 26.04 LTS 与特定内核版本。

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

- 六个模型的 Ansible 配方，按 0/1/2 块 RX 7900 XTX 与量化格式分多套配置
- 提供 decode/prefill 速度、30 项质量任务通过数与 perplexity 实测数据
- 安装器校验硬件与模型文件，构建运行时并以 systemd 服务提供本地推理端口
- 首次与 60 秒空闲后二次运行的双组测量，含专家权重迁移到更快内存的场景

## 适用场景

- 在 Ryzen AI Max+ 395 迷你主机上部署 1M 上下文的大模型
- 用 OCuLink 外接 RX 7900 XTX 扩展本地推理显存
- 对比不同量化格式在长上下文输入下的速度与质量
- 以 Ansible 固定配方复现整套推理环境

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Installable recipes, measured results and pinned sources for six models on a **BOSGAME M5 / Ryzen AI Max+ 395**, thr
> L182: The installer verifies the hardware and artifacts, builds the runtime, and enables `strix-halo-inference.service` 
> L191: The orchestration, scripts, and documentation are MIT licensed. Models, runtimes, libraries, drivers, and build de

## 星数曲线

```mermaid
xychart-beta
    title "pepuscz/strix-halo-llm 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 36 --> 44
    line [37, 38, 39, 40, 41, 42, 43, 43]
```

2026-12-03 37 → 2027-01-02 43（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bef2c07dd27b` · [字段定义](../../DATASET.md)*
