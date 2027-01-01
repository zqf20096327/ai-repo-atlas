# er-sunny-me/rose-pc

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/er-sunny-me/rose-pc) · 个人维护

**Windows 本地语音 AI agent：语音/CLI/面板控制桌面与浏览器**

面向个人 PC 用户的本地优先 AI agent，通过 Gemini Live 语音、网页仪表盘或全局 rose 命令交互，支持 "Hey Rose" 唤醒词。可控制桌面、浏览器（Chrome 扩展）、终端与文件，按 Fast/Heavy 路径分流请求，Heavy 路径并行运行 Research/Coding/Testing/Review/Judge 多 agent，执行前有安全审批、可见 PowerShell 窗口与结果校验。文本大脑支持多 provider 自由切换并带 Mercury→Gemini 回退；桌面自动化、OCR 与密码库目前仅 Windows 可用，Linux/macOS 安装器与聊天可用但部分功能待移植。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Live 语音监督 + 本地 ONNX 唤醒词（Hey Rose/Hey Jarvis，零云端唤醒音频）
- 多 provider 文本大脑（Mercury/Gemini/NVIDIA NIM/OpenRouter/Cloudflare/Z.ai/自定义，含免费额度说明与连接测试）
- Fast/Heavy 智能路由 + 依赖感知 DAG 并行多 agent + 可选沙箱 LangGraph 执行
- 可见执行与诚实校验：exit code、单元测试、屏幕变化核对后才报告完成

## 适用场景

- 语音免手操作 Windows 桌面与浏览器任务
- 用 rose CLI 在终端里快速问答或执行技能
- 让并行 agent 分工完成研究、编码、测试与审查任务
- 只使用免费/本地模型跑后台与定时任务（FREE_ONLY 默认）

## 场景标签

`语音 Agent` `GUI 自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Rose is a local-first AI agent that lives on your Windows PC. You talk to it naturally by voice (**Gemini Live**), i
> L74: 2. **Text brain provider (optional)** — voice runs on **Gemini Live** by default (an **OpenAI Realtime** option sit
> L35: > **Coming soon on Linux/macOS:** the installer, dashboard and chat already work here. Desktop control, OCR and the

## 星数曲线

```mermaid
xychart-beta
    title "er-sunny-me/rose-pc 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `99f2fbc0dd10` · [字段定义](../../DATASET.md)*
