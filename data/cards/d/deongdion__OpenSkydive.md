# deongdion/OpenSkydive

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/deongdion/OpenSkydive) · 个人维护

**开源 computer-use 代理：AI 看屏操作鼠标键盘，用户可随时接管**

面向 Windows 与 macOS 的 computer-use 代理：客户端以 H.264 经 WebSocket 实时串流屏幕，模型基于画面生成鼠标键盘命令，独立模型调用在改动性动作前做安全检查；用户触碰鼠标键盘即中断冲突动作。默认接 Claude API，也支持 Anthropic 兼容 API、UI-TARS 动作空间及 EvoCUA 的 computer_use 调用格式，后端可用 vLLM 部署本地模型。语音请求经自托管 Whisper 识别。以 Python 包提供，需 Python 3.11+ 与 uv，Claude API 用量计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- H.264 屏幕 Live 串流（WebSocket）而非逐步截图
- 独立安全检查模型调用，用户输入优先中断
- 支持 Claude / Anthropic 兼容 / actiontext / computeruse 多种 API 适配
- Whisper 本地语音识别（可选 extras）

## 适用场景

- 让 AI 代理代为操作桌面完成表单填写等任务
- 用本地部署的开源视觉模型（如 EvoCUA）驱动桌面操作
- 语音口述让代理执行桌面请求
- 在用户保持可控的前提下自动化 GUI 操作

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An open-source alternative to OpenAI Skydive.** A computer-use agent for Windows and macOS: an AI model watches a 
> L5: Works with Claude computer use out of the box, and with other vision models behind an Anthropic-compatible API.

## 星数曲线

```mermaid
xychart-beta
    title "deongdion/OpenSkydive 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `910125d702b4` · [字段定义](../../DATASET.md)*
