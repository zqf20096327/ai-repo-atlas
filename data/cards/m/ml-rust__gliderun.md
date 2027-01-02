# ml-rust/gliderun

⭐ 21 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ml-rust/gliderun) · 组织维护

**跨三平台的桌面语音/文字 AI 代理，执行电脑操作前先请求确认**

面向 macOS、Windows、Linux 的开源桌面 AI 代理：用户通过语音或文字下达任务，模型规划步骤，AXP-CU 通过视觉+OCR 与无障碍树读取屏幕，向桌面发送点击、输入与滚动。内置四档执行模式（Preview/Guide/Confirm/Live/Blocked），默认 Confirm 模式在风险步骤前暂停；运行中监测窗口切换、指针接管与敏感按钮。语音链路含 Silero VAD、Smart Turn v3 与本地 Whisper 转写。提供三平台安装包及源码构建方式，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四档执行模式：Safe/Confirm/Strict/Blocked，风险步骤前确认
- 语音输入：Silero VAD + Smart Turn v3 + 本地 Whisper 设备端转写
- AXP-CU 双通道读屏：视觉+可选本地 OCR 与无障碍树
- 支持本地与托管多模型，切换时保留语音配置与审批规则

## 适用场景

- 用语音或文字让电脑代为完成查找、记录等任务
- 需要本地模型离线运行桌面代理的场景
- 希望代理在执行风险操作前必须征得同意

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  An open-source desktop AI agent for macOS, Windows and Linux. Speak or type a task. Run it on any model, including 
> L39:  How a request runs. You speak or type a task. Your model plans the next step. A safety check sorts it: Safe runs, 
> L66:  Settings, Connection. On your machine: Ollama, Blazr, and Demo for offline use. Hosted: Claude, OpenAI, Gemini and

## 星数曲线

```mermaid
xychart-beta
    title "ml-rust/gliderun 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 22
    line [3, 13, 16, 18, 19, 20, 21, 21]
```

2026-12-19 3 → 2027-01-02 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `90dc47668706` · [字段定义](../../DATASET.md)*
