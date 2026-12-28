# logxio/picchio

⭐ 17 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/logxio/picchio) · [官网](https://logxio.github.io/picchio/) · 个人维护

**给本地 LLM 用户的 GPU 放置诊断工具：检测模型是否溢出到 CPU**

读取 llama.cpp/Ollama 等引擎的层放置日志，并与操作系统级 GPU 遥测（Metal、NVML、amdgpu sysfs）时间对齐，单次运行输出 GPU 放置、prefill/decode 速率、内存增量、功耗及 HEALTHY/SILENT CPU FALLBACK 等判定结论。单文件 Python 实现，仅依赖标准库，支持 macOS/Linux/Windows 的 Python 3.9+。附带 guard 监视、plan 内存预检、compare 对比、bug 报告生成等子命令，并收录多台机器的可复算诊断回执。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引擎放置日志与 OS GPU 遥测双证据源对齐，输出诊断判定
- guard 子命令监视运行中的进程/服务器的 GPU 驱逐
- plan 子命令在下载前从远程 header 检查内存适配
- 回执可从原始日志离线复算（无需 GPU 或模型下载）

## 适用场景

- 诊断本地推理 tok/s 偏低是硬件限制还是 CPU 溢出
- 下载大模型前检查其在目标上下文长度下的内存适配
- 为 llama.cpp/Ollama 生成可直接粘贴的 GitHub Issue 报告

## 场景标签

 · 领域:LLM 推理诊断/基准

## 证据(README 行号)

> L9: A local LLM server can return `200 OK`, stream tokens, and log `33/33 layers on GPU` while the GPU sits at `0%` util
> L11: **Picchio** pairs engine placement logs (`llama.cpp`, `Ollama`) with time-aligned OS GPU telemetry (`Metal`, `NVML`

## 星数曲线

```mermaid
xychart-beta
    title "logxio/picchio 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bd060f9fff50` · [字段定义](../../DATASET.md)*
