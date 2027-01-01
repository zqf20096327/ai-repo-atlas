# Rccrd12/mantissa

⭐ 37 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Rccrd12/mantissa) · 个人维护

**让小显存 GPU 笔记本本地运行大型 MoE 模型的推理服务**

面向 Windows 与 Linux 的本地 LLM 推理服务器与桌面应用：通过把未使用的专家权重留在内存、显存仅缓存当前会话用到的专家，并默认采用 DFlash 2 投机解码，使 Qwen4-35B-A3B 与 Inkling 2 Mini 等 MoE GGUF 模型可在 8 GB 显存显卡上运行。提供聊天窗口、模型管理与实时监控页，通过 OpenAI 与 Anthropic 兼容 API 供本机或手机上的其他应用调用。Windows 提供安装包并自动更新，Linux 可从源码脚本启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家权重驻留内存、显存按会话缓存的 MoE 运行方式
- DFlash 2 投机解码（可 Auto 切换 MTP drafter），输出经模型逐步校验
- OpenAI (/v1) 与 Anthropic (/v1/messages) 兼容 API，支持手机访问
- 安装器按 GPU/RAM 自动选择量化、上下文与 KV 缓存配置

## 适用场景

- 在 8 GB 显存的游戏本上本地运行 26–35B 级 MoE 模型
- 为本地应用或手机提供 OpenAI 兼容 API 接入点
- 加载 Hugging Face 上任意兼容的 MoE GGUF 量化文件

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: * **An app, or just the terminal.** On Windows one installer gives you a window with the chat, the Models page and 
> L94: 3. Pick a model on the Models page and chat. Other apps reach it at `http://127.0.0.1:8080/v1` (OpenAI) or `/v1/mes
> L121: ## How it works

## 星数曲线

```mermaid
xychart-beta
    title "Rccrd12/mantissa 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 40
    line [4, 5, 4, 6, 7, 27, 35, 37]
```

2026-12-18 4 → 2027-01-01 37（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6d20156d4a39` · [字段定义](../../DATASET.md)*
