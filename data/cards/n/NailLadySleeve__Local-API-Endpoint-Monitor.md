# NailLadySleeve/Local-API-Endpoint-Monitor

⭐ 20 · MIT · 推送 2026-12-13 · [GitHub](https://github.com/NailLadySleeve/Local-API-Endpoint-Monitor) · 个人维护

**监控本地 LLM API 端口与 GPU 状态的 Windows 便携工具**

面向 Windows 10/11 的便携式监控工具：读取 Ollama（11434）、LM Studio / llama.cpp（1234）等本地 API 端口的活跃状态，显示 GPU 显存占用与 tokens/sec 吞吐量。工作流为扫描→配置→应用，修改系统/注册表前自动生成备份快照（.reg/.zip/配置副本）并支持一键撤销。完全离线运行，无遥测，单文件夹解压即用，提供 x64 zip 直接下载。首次运行可能触发 SmartScreen 提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监控 Ollama/LM Studio/llama.cpp 的本地 API 端口活跃状态
- 实时显示 GPU 显存与 tokens/sec 吞吐
- 修改前自动备份快照，支持一键回滚
- 便携单文件夹部署，离线运行零遥测

## 适用场景

- 运行本地大模型时监控端口与 GPU 显存占用
- 查看本地推理服务的 tokens/sec 吞吐量
- 修改系统设置前需要可撤销的备份快照

## 场景标签

 · 领域:本地 LLM 基础设施/系统监控

## 证据(README 行号)

> L10:  Monitor live GPU VRAM, tokens/sec throughput, and active local API ports for Ollama, LM Studio, and llama.cpp. Lig
> L25: Monitor live GPU VRAM, tokens/sec throughput, and active local API ports for Ollama, LM Studio, and llama.cpp. Desi

## 星数曲线

```mermaid
xychart-beta
    title "NailLadySleeve/Local-API-Endpoint-Monitor 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-14 20 → 2026-12-19 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f2e16ffe89c5` · [字段定义](../../DATASET.md)*
