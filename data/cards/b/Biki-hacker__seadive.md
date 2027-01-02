# Biki-hacker/seadive

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Biki-hacker/seadive) · [官网](https://biki-hacker.github.io/seadive/) · 个人维护

**Windows 原生 computer-use agent：观察桌面、AI 规划、本地执行**

以 Rust 构建的 Windows 本地 computer-use 运行时，面向 Windows 11 x64。用户描述目标后，可选的 AI 供应商生成结构化计划，程序校验计划、应用本地安全规则、按需请求确认、执行原生 Windows 操作并核验结果。感知层使用 Windows UI Automation、DXGI 桌面复制、内置 OCR 与可选图标检测；执行通过 SendInput 与虚拟光标。默认确认审批模式，支持 --dry-run，任务历史存于本地 SQLite。MCP server 尚在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生桌面访问：UIA prefetch、DXGI/WGC 屏幕捕获、内置 Windows OCR 与可选 Set-of-Marks 图标检测
- 内置 10 个 AI 供应商预设（OpenAI/Anthropic/OpenRouter/Ollama 等）及自定义 OpenAI 兼容端点，含思考深度控制
- 安全控制：默认确认、类型化动作校验、常驻 Yes/No 覆盖层、Esc×2 中止、受保护文件路径
- 本地语音识别（Moonshine + Silero VAD，CPU）与 SHA-256 校验的自更新

## 适用场景

- 让 AI 按自然语言目标操作 Windows 桌面完成工作任务
- 浏览器与桌面混合的自动化工作流，含 Chrome DevTools 协议集成
- 在预算模型与普通硬件上控制自动化运行成本
- 通过语音口述任务并回放带前置条件检查的工作流

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A native Windows computer-use runtime, built in Rust.
> L38: Seadive is a local-first Windows computer-use agent—not a chatbot with unrestricted
> L68: - **Provider choice & thinking modes:** built-in presets for OpenAI, Google,

## 星数曲线

```mermaid
xychart-beta
    title "Biki-hacker/seadive 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-25 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `506c16abf075` · [字段定义](../../DATASET.md)*
