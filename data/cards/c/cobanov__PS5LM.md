# cobanov/PS5LM

⭐ 966 · C++ · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/cobanov/PS5LM) · [官网](https://ps5lm.cobanov.dev) · 个人维护

**让越狱 PS5 在主机 GPU 上原生运行 GGUF 模型的本地服务器**

面向已越狱 PS5 的 llama.cpp 移植应用：将 GGUF 模型加载到主机 RDNA 2 GPU（Vulkan 后端，可用约 11.4 GB 共享内存），通过 OpenAI/Anthropic 兼容 API 与浏览器聊天页向局域网设备提供服务；支持 Hugging Face 自动下载模型、上下文长度规划、多模态输入、决策模型端点 /v1/systemone、可选 logits 内省端点，以及实验性的多主机 RPC 分片推理。需固件 7.00–13.60 并加载 kstuff-lite、etaHEN 等 payload，通过 FTP 安装 zip 包运行，无 GPL-3.0-or-later 许可之外的商业版本声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp Vulkan 后端在 PS5 GPU 上运行任意 GGUF 架构与量化
- 提供 OpenAI /v1/chat/completions、/v1/responses 与 Anthropic /v1/messages 兼容端点
- 决策模型端点 /v1/systemone，一次前向输出带概率的类型化判定
- 实验性 fleet：经 RPC 将一个 GGUF 分片到多台主机与 PC 的 CPU/GPU

## 适用场景

- 在家里把 PS5 变成局域网内所有设备的私有模型服务器
- 让编码工具（Codex、Claude Code、opencode）指向主机上的模型
- 用决策模型对文本和图像做快速 yes/no 与评分判定
- 把单卡放不下的模型分片到多台主机上运行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: PS5LM is for anyone with a jailbroken PS5 who wants a private model server at home. It loads a GGUF
> L35: - **It runs on the GPU.** llama.cpp's Vulkan backend on the console's RDNA 2 GPU, with 11.4 GB of the
> L38: - **It answers your network.** OpenAI's `/v1/chat/completions` and `/v1/responses` (Codex works against

## 星数曲线

```mermaid
xychart-beta
    title "cobanov/PS5LM 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 884 --> 973
    line [891, 892, 896, 900, 907, 910, 916, 920, 923, 926, 932, 933, 934, 936, 938, 939, 942, 945, 948, 950, 953, 958, 962, 966, 966]
```

2026-12-04 891 → 2027-01-02 966（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5768e3cbfba9` · [字段定义](../../DATASET.md)*
