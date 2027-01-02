# seanyourhighness/L0xRE-Runtime

⭐ 87 · Cuda · 推送 2027-01-01 · [GitHub](https://github.com/seanyourhighness/L0xRE-Runtime) · [官网](https://github.com/seanyourhighness/L0xRE-Runtime/releases/latest) · 个人维护

**在 NVIDIA RTX GPU 上本地运行多个 LLM 的推理运行时**

面向 RTX 30/40/50 系 GPU 的本地推理运行时：引导式安装器下载自包含的 Windows/Linux 构建（捆绑 CUDA 13.3 与编译器运行时），校验模型文件并创建启动快捷方式。运行 OpenAI 兼容服务器并内嵌 WebUI，支持 DFlash2 投机解码、KV 前缀共享 fan-out、512K/1M 上下文与按需视觉；提供 8GB/12GB/16GB/24GB+ 多档 VRAM profile 与切换脚本，附 Python 无依赖 fan-out 辅助脚本与 SKILL.md 技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 服务器，内嵌 WebUI（127.0.0.1:8080）
- KV 前缀共享 fan-out：一个预填充前缀供 N 个并行子请求共享
- DFlash2 投机解码与多档量化模型 profile（8–24 GB VRAM）
- 自包含安装包捆绑 CUDA 13.3，无需单独安装 CUDA Toolkit

## 适用场景

- 在本地 RTX GPU 上以 OpenAI 兼容接口运行模型供客户端接入
- 共享长系统提示词的并行 agent 任务 fan-out 提速
- 12GB 显卡上通过 hybrid profile 分层到内存运行大模型
- 为读取 SKILL.md 的 agent 框架添加 /fanout 斜杠命令

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Run **Qwen4-35B-A3B**, **Muse Glimmer 1.5 30B**, **Inkling 2 Mini**, and **Qwen3.8 27B** locally on your NVIDIA RTX 
> L72: Leave the launcher running. Once the model loads, open the built-in WebUI at http://127.0.0.1:8080/ (pass `-- --no-

## 星数曲线

```mermaid
xychart-beta
    title "seanyourhighness/L0xRE-Runtime 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 45 --> 89
    line [48, 51, 52, 53, 54, 64, 70, 73, 82, 86, 86]
```

2026-12-14 48 → 2027-01-02 86（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bb69e6a9cdaf` · [字段定义](../../DATASET.md)*
