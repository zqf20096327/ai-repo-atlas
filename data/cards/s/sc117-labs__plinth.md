# sc117-labs/plinth

⭐ 275 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sc117-labs/plinth) · [官网](https://plinth.sc117.org/) · 组织维护 · 中文 README

**给 Windows/Linux 用户的本地 LLM 一键运行与 API 服务工具**

Plinth 是一款本地运行大语言模型的桌面应用（Rust/Tauri）：用户选择 Hugging Face 模型后，它读取模型文件头部并与本机显存、内存、磁盘对比，给出能否运行的判断，再下载、启动并以 OpenAI 与 Anthropic 兼容 API 对外服务。应用管理四个推理引擎（llama.cpp、Strata、PolyStrata、Basalt），支持模型热切换而不改变连接地址，内置聊天页、实时监控与基准测试。限制：无 macOS 版本；Strata 等引擎仅在单一 RTX 5070 Ti 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取模型文件头部，在下载前判断模型能否在本机运行
- 提供 OpenAI 与 Anthropic 兼容 API，应用可切换模型而无需改配置
- 四个引擎可切换，模型文件保留，转换前先询问
- 文件经 SHA-256 校验，默认支持 hf-mirror.com 镜像，ModelScope 可选

## 适用场景

- 在 Windows/Linux PC 上一键下载并运行 GGUF 等本地模型
- 为 Cherry Studio、Open WebUI、Cline 等客户端提供统一的本地 API 地址
- 在下载 40 GB 模型前确认显存是否够用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Plinth runs large language models on your own PC, and keeps them steady.** Pick one and it tells you whether it wi
> L27: Your apps connect to plinth, not to a model. Load a different model and the address stays the same, so there is not

## 星数曲线

```mermaid
xychart-beta
    title "sc117-labs/plinth 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 236 --> 278
    line [239, 242, 263, 271, 275, 275]
```

2026-12-27 239 → 2027-01-02 275（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `acd0cf808de5` · [字段定义](../../DATASET.md)*
