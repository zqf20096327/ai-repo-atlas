# seanyourhighness/L0xRE-Runtime

⭐ 87 · Cuda · 推送 2027-01-01 · [GitHub](https://github.com/seanyourhighness/L0xRE-Runtime) · [官网](https://github.com/seanyourhighness/L0xRE-Runtime/releases/latest) · 个人维护

**在 NVIDIA RTX GPU 上本地运行 Qwen/Inkling 等模型的运行时**

提供 Windows/Linux 安装器的本地 LLM 运行时：引导式安装选择自包含构建（捆绑 CUDA 13.3 与编译器运行时），校验模型文件并创建快捷方式，启动带内嵌 WebUI 的 OpenAI 兼容服务器。支持 DFlash2 投机解码、KV 前缀共享 fan-out（多并发请求复用预填充前缀）、按需视觉与 512K/1M 上下文 profile。按 GPU 显存提供多档量化 profile，并附带 fan-out 脚本与 SKILL.md 技能。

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

- OpenAI 兼容 API 服务器与内嵌 WebUI（http://127.0.0.1:8080）
- KV 前缀共享 fan-out，支持最多 50 并发 slot 的多用户服务
- DFlash2 投机解码与按 GPU 显存分档的量化 profile（8/12/16/24 GB）
- 安装器捆绑 CUDA 13.3 与编译器运行时，无需单独安装 CUDA Toolkit

## 适用场景

- 在 RTX 30/40/50 系列 GPU 上本地运行 Qwen4、Inkling 等模型
- 用 OpenAI 兼容接口把本地模型接入自己的客户端应用
- 多并发 agent 请求下共享长系统提示前缀以降低预填充开销
- 12 GB 显存消费级显卡上运行 30B 级模型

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `451a9a1b66b4` · [字段定义](../../DATASET.md)*
