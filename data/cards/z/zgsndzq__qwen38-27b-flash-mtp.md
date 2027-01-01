# zgsndzq/qwen38-27b-flash-mtp

⭐ 15 · C++ · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/zgsndzq/qwen38-27b-flash-mtp) · [官网](https://huggingface.co/SuperLogic/Qwen3.8-27B-Flash-MTP-GGUF) · 个人维护 · 中文 README

**8 GB 显存本地跑 27B 三值模型的推理启动包与聊天客户端**

打包了 Qwen3.8-27B-Flash-MTP 三值模型的本地运行方案：权重 gguf 放在 Hugging Face，Windows 二进制（含 CUDA 运行时）放 Releases，解压放入权重后双击 llmserver.bat 即在 127.0.0.1:18080 启动服务，浏览器或自带 llmchat 客户端可对话。引擎是 PrismML 的 llama.cpp fork，官方 llama.cpp 不支持其 PTQ1_0 张量与 MTP 草稿上下文；features.ini 控制 24k 短名单、tiered KV、概率起草等机制，源码可自行编译。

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

- 5.80 GB gguf 单文件含 MTP 草稿头，27B 模型整模型驻留 8 GB 显卡
- Releases 提供 Windows 二进制 + CUDA 运行时，解压即跑
- 自带浏览器界面与 llmchat 命令行聊天客户端
- 支持运行旧版 Bonsai 2 模型（切换 server.v1.json 配置）

## 适用场景

- 在没有大显存的工作笔记本上本地跑 27B 三值模型
- 搭建 127.0.0.1 本地推理服务并用聊天客户端对话
- 基于 Bonsai 2.5 三值底座做 MTP 投机解码实验

## 场景标签

`推理引擎` `模型量化` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: 引擎是 `PrismML-Eng/llama.cpp` 的 fork，官方 llama.cpp 跑不了这个模型
> L27: listening on http://127.0.0.1:18080
> L30: 然后浏览器开 `http://127.0.0.1:18080`，或者用 `llmchat\llmchat.bat`。

## 星数曲线

```mermaid
xychart-beta
    title "zgsndzq/qwen38-27b-flash-mtp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `10adb81d4bc7` · [字段定义](../../DATASET.md)*
