# off-grid-ai/qwen4-phone

⭐ 152 · C · 推送 2026-12-28 · [GitHub](https://github.com/off-grid-ai/qwen4-phone) · [官网](https://huggingface.co/off-grid-ai/qwen4-35b-a3b-phone) · 组织维护

**把旧 Android 手机变成可远程访问的私人 Qwen4 本地 AI 服务器**

通过编码代理引导用户把 Qwen4-35B-A3B（2-bit 专家量化格式 NVQ2）部署到 Android 手机上：代理依次检查手机硬件、引导解锁/Root、下载约 24 GB 模型文件、按 RAM 分配常驻专家数、启动聊天服务器并配置 Tailscale 实现外网访问。手机以 C 引擎在 CPU 上推理（含 speculative decoding），提供网页聊天页与 OpenAI 兼容 API（含图片、tool calls、长上下文、thinking）。需要 2019 年后、10 GB 以上 RAM 的手机并 Root，2020 OnePlus Nord 上代码生成约 7.7-8.8 tok/s。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编码代理一句话完成从检查手机到启动服务的全流程（AGENTS.md 驱动）
- OpenAI 兼容 API（/v1），支持图片理解、tool calls 与无 32K 上限的长上下文
- NVQ2 2-bit 专家格式 + 热专家驻留 RAM + speculative decoding 的端侧推理
- 附基准对比数据（GSM8K/MMLU/HumanEval 等）与逐题结果日志

## 适用场景

- 把抽屉里的旧手机改造成无订阅、无云端的私人 LLM
- 让任何支持 OpenAI API 的应用调用手机上的本地模型
- 笔记本在外网通过 Tailscale 访问家中手机的模型服务

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: It's built on NVQ2, our 2-bit expert format, and that's part of OGAI-E, our open-source
> L61: You end up with your own chat page at `http://<your-phone>:8080`, plus an OpenAI-compatible address at
> L84: |`engine/nord`|The engine: a small C program that runs the model on the phone's CPU, with speculative decoding buil

## 星数曲线

```mermaid
xychart-beta
    title "off-grid-ai/qwen4-phone 星数(近 16 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 39 --> 161
    line [49, 53, 60, 68, 71, 76, 83, 110, 127, 139, 142, 144, 149, 150, 151, 151]
```

2026-12-16 49 → 2027-01-02 151（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6bafc149e9c8` · [字段定义](../../DATASET.md)*
