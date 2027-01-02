# youssefKadaouiAbbassi/ember

⭐ 4 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/youssefKadaouiAbbassi/ember) · 个人维护

**本地 GPU 运行 LLM 的桌面应用，供 OpenAI 兼容客户端调用**

一个 Rust 编写的跨平台桌面应用，从 Hugging Face 下载 GGUF 模型并在用户显卡上通过 llama.cpp 运行，暴露本地 OpenAI 兼容地址供 opencode 或任意支持该 API 的程序使用。读取 GPU 显存筛选可运行的模型版本并标注最佳适配，按可用显存自动选择 16K–128K 上下文，可视化显存占用。提供 Windows 安装包、macOS dmg 与 Linux AppImage，预览版未签名。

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

- 读取 GPU 显存，隐藏过大模型版本并标注 Best fit
- 自动选择当时可容纳的最大上下文（16K–128K）
- 提供本地 OpenAI 兼容端点与内置聊天页面
- 支持图片输入模型与 drafter 模型加速

## 适用场景

- 在本地 GPU 上运行开源语言模型而无需命令行配置
- 为 opencode 等 OpenAI 兼容客户端提供本地模型后端
- 下载 GGUF 模型并按显存选择合适量化版本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: ember is a small desktop app that downloads language models from Hugging Face and runs them on your graphics card w
> L20: llama.cpp. It gives you a local address that opencode, or any program that works
> L31: Works with NVIDIA, AMD and Intel graphics and with Apple chips. The right engine for yours is downloaded on the fir

## 星数曲线

```mermaid
xychart-beta
    title "youssefKadaouiAbbassi/ember 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-26 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4b643d8bddda` · [字段定义](../../DATASET.md)*
