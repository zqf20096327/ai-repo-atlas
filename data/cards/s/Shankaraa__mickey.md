# Shankaraa/mickey

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Shankaraa/mickey) · [官网](https://shankaraa.github.io/mickey/) · 个人维护

**语音/文字指挥的开源电脑操作 Agent（Alpha）**

面向普通桌面用户的 AI 操作代理：用户用文字或语音下达指令，Mickey 通过辅助功能树、OCR 与像素检测定位界面按钮，展示计划后代替用户点击和输入，可作用于包括老旧商业应用在内的任意程序；首次执行经用户批准后存为记忆，二次执行可不调用模型直接重放。安全门与停止控制默认开启，删除/发送/支付类操作必须确认。支持云端与本地模型（OpenAI 兼容接口），Python 编写，目前支持 Windows 与 Linux X11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 辅助功能树+OCR+像素检测定位控件，视觉模型仅在用户允许时调用
- 学习一次后从记忆重放，重放路径零模型调用
- 安全门逐动作允许/询问/拦截，任意按键触发 kill switch
- 兼容任意 OpenAI 兼容服务器：vLLM/Ollama/llama.cpp/LM Studio/DeepSeek/OpenRouter

## 适用场景

- 在旧业务软件里用一句话完成导出/填报等重复操作
- 把录制的任务变成零模型调用的记忆重放
- 本地模型环境下离线执行桌面自动化
- 语音下达指令、确认后由代理操作电脑

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: **Tell your computer what to do, in any app, and watch it happen.** Type or say "export invoice INV-1003 as PDF".
> L102: |**Stays safe**|One gate allows, asks or blocks every action. Delete, send, pay and submit always ask|
> L85: |**vLLM** (your GPU)|`mickey use vllm --model Qwen/Qwen3-8B-Instruct`|Start the server first: `vllm serve Qwen/Qwen

## 星数曲线

```mermaid
xychart-beta
    title "Shankaraa/mickey 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-28", "2027-01-01"]
    y-axis "stars" 6 --> 13
    line [7, 8, 10, 11, 12, 12]
```

2026-12-10 7 → 2027-01-01 12（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `4df60261de38` · [字段定义](../../DATASET.md)*
