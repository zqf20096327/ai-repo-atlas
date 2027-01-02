# MastLLM/OpenTARS

⭐ 11 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/MastLLM/OpenTARS) · [官网](https://mastllm.github.io/OpenTARS/) · 个人维护

**本地桌面 AI 助手：自然语言操作 Linux/Windows/macOS 电脑**

面向 Linux、Windows、macOS 桌面用户的开源本地 AI 助手，用自然语言执行打开/关闭程序、移动窗口、点击按钮、整理文件、屏幕问答、图像编辑、语音交互、定时任务等操作。自带针对该场景训练的 Gargantua 模型系列（基于 Gemma 4，Code 版基于 Qwen2.5-Coder），运行于 llama.cpp 引擎；由常驻的 Murph 小模型按请求分发到合适模型。默认本地运行，删除/发送/安装等操作需用户确认，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过系统无障碍 API 按名称点击按钮，不依赖截图坐标
- Murph 路由模型按请求毫秒级分发，失败后切换下一模型
- 语音输入支持唤醒词 "TARS"，Gargantua 2.5 直接理解英文与葡萄牙语
- 模型商店搜索 Hugging Face GGUF 模型并做 SHA-256 校验

## 适用场景

- 用一句话整理 Downloads 文件夹或排列窗口
- 在任意应用中选中文本做改写、总结、翻译
- 在终端或 SSH 中用命令行聊天并执行脚本化请求
- 在 Linux KVM 虚拟机中运行有风险的自动化任务

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Ask in your own words. openTARS opens programs, clicks buttons, types, finds files, reads the screen and runs comman
> L97: Other assistants wrap a general model in a long prompt. **Gargantua** was trained on thousands of requests actually
> L129: - **Local by default.** With a local model, your conversation, your voice and your screen stay on your machine. Cl

## 星数曲线

```mermaid
xychart-beta
    title "MastLLM/OpenTARS 星数(近 3 点)"
    x-axis ["2026-12-19", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-19 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1f0a851d42e0` · [字段定义](../../DATASET.md)*
