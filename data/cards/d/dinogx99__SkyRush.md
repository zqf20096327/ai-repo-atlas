# dinogx99/SkyRush

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dinogx99/SkyRush) · 个人维护

**Windows 桌面语音/文字自动化 agent，Rust 编写**

Rust 编写的 Windows 桌面自动化 agent：通过 Windows UI Automation 读取控件、截取窗口图像并校验操作结果，用户以语音（英文/阿拉伯语，唤醒词 Sky/سكاي）或 Ctrl+Shift+Space 快捷键输入指令，可执行打开窗口、滚动、表单填写、文件管理等操作，按 Esc 中断。推理后端可选本地 Qwen3-VL（借助外部 llama-server 进程读取 Ollama 模型库）或托管/自建 OpenAI 兼容服务器；语音识别用 Cohere Transcribe 2.0 Nano。从源码构建，仅支持 Windows 11 x64。README 提醒远程模型会接收屏幕内容，建议从非敏感窗口开始。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Windows UI Automation 控件并独立指针定位目标窗口
- 本地 Qwen3-VL（4B/8B，内存阈值自动选择）或 OpenAI 兼容托管后端
- 英文与阿拉伯语唤醒与语音输入，本地语音识别（Cohere Transcribe Nano）
- 任务中检测变化并复核结果，Esc/语音 Stop 可中断

## 适用场景

- 用语音或文字让 agent 打开、切换和操作 Windows 应用窗口
- 让 agent 自动填写和验证屏幕上的表单
- 在阿拉伯语环境下用语音控制桌面任务
- 创建/复制/移动/重命名文件的语音指令操作

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: SkyRush 2 is a **Windows desktop automation agent written in Rust**. Ask a question about the window in front of you
> L23: |Speech and reasoning|Local speech uses Cohere Transcribe Nano. Local reasoning reads Qwen3-VL files from Ollama’s 
> L49: Use **This computer** for local reasoning. You need a compatible NVIDIA driver with NVML, enough free GPU memory, a

## 星数曲线

```mermaid
xychart-beta
    title "dinogx99/SkyRush 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0e07d420dba9` · [字段定义](../../DATASET.md)*
