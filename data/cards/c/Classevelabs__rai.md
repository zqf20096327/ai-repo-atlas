# Classevelabs/rai

⭐ 18 · Rust · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/Classevelabs/rai) · [官网](https://classeve.com/public/rai) · 组织维护

**纯 CPU 本地运行语言模型的推理引擎，附聊天页与 API**

用 Rust 编写的本地 LLM 推理工具：在无显卡的电脑 CPU 上运行 4-bit 量化模型，提供 Windows/macOS/Linux 一键安装脚本与 .deb/.rpm 包，附浏览器聊天界面 RAI Studio 与聊天 API。rai-get-model 从 Hugging Face 按固定版本下载并校验指纹、转换为 .raimodel 格式；支持 Qwen、Llama、Mistral、Gemma、Phi-3 等模型家族。程序默认不联网、无账号无遥测。也可从源码构建，引擎发布于 crates.io。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU-only 推理，无需显卡与 Python，一行脚本安装
- rai-get-model 下载、校验指纹并转换模型为 .raimodel
- rai serve 启动本地聊天页与 API（localhost:8090）
- 引擎作为库发布于 crates.io（classeve-rai-infer）

## 适用场景

- 在没有显卡的笔记本上本地运行对话模型
- 数据不出本机的私有化聊天与 API 服务
- 将 Hugging Face 模型转换为本地量化格式离线使用

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: RAI runs language models on your own computer, on the processor alone. There
> L127: |`rai serve <model>`|Starts the chat page and the chat API|
> L145: The engine is also a library on crates.io,

## 星数曲线

```mermaid
xychart-beta
    title "Classevelabs/rai 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-02 16 → 2026-12-31 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3ab55f15f34d` · [字段定义](../../DATASET.md)*
