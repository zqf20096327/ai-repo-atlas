# mavizao/napkin

⭐ 58 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/mavizao/napkin) · [官网](https://huggingface.co/maviga/napkin) · 个人维护

**面向 AMD Ryzen AI APU 的本地 LLM 推理引擎**

面向 AMD Ryzen AI APU（Strix Halo/Strix Point/Krackan Point）的本地推理引擎，原生使用 RDNA 3.5 GPU 与 XDNA 2 NPU，在 Windows 11 与 Linux 上运行语言与视觉模型。内置聊天、仪表盘及兼容 OpenAI/Anthropic 客户端的 HTTP API，自带权重加载器、GPU 内核、调度器与 CLI，可从源码构建或使用预编译二进制；按模型给出最低内存要求（48–128 GB），模型权重另行下载且有其自身许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Anthropic 兼容 HTTP API，附聊天界面与仪表盘
- 自带权重加载器、GPU 内核与调度器，不封装 llama.cpp/vLLM/PyTorch
- 支持文本、图像与扫描 PDF，上下文最高 1,048,576
- 支持双模型同时驻留与 Eco 功耗模式

## 适用场景

- 在 Ryzen AI Max+ 395 等本地硬件上运行大模型推理
- 为 Claude Code 等客户端提供本地 API 后端
- 在离线环境中提供 OpenAI 兼容服务接口

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Open-source local LLM inference for AMD Ryzen AI APUs on Windows 11 and Linux.
> L11: NAPKIN runs language and vision models locally. It includes a chat, a dashboard and an HTTP API compatible with Ope
> L172: NAPKIN uses its own weight loader, GPU kernels and scheduler rather than wrapping llama.cpp, vLLM or PyTorch. Duri

## 星数曲线

```mermaid
xychart-beta
    title "mavizao/napkin 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 61
    line [16, 18, 46, 50, 57, 57]
```

2026-12-26 16 → 2027-01-02 57（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1711903e07e1` · [字段定义](../../DATASET.md)*
