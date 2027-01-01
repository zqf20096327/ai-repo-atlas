# VishalRaut2106/mitra

⭐ 16 · JavaScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/VishalRaut2106/mitra) · [官网](https://bolomitra.vercel.app/) · 个人维护

**语音控制桌面的开源桌面代理：印地语/英语/混语操作屏幕**

基于 Electron 的桌面应用，用户通过语音或命令条控制 Windows/macOS/Linux：打开应用、搜索 YouTube/Google、点击编号控件、多步屏幕任务。本地命令离线运行无需 API key；完整视觉与语音需接入 Gemini Live、OpenAI Realtime、Ollama 或设备端 Qwen3-VL 2B + Whisper。带唤醒词、Dynamic Island 浮动条、可配置审批级别（敏感操作/逐步确认/免确认）、API 密钥 OS 级加密存储。提供安装包、便携版与 headless CLI，可从源码构建（需 Node.js 22.13+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Hindi、English、Hinglish 及 100+ 语言的桌面语音控制
- 本地命令离线执行（应用启动、搜索、滚动、编号点击），无需 API key
- 多种 AI 接入：Gemini Live、OpenAI Realtime、Ollama、设备端 Qwen3-VL 2B
- 安全机制：最小急动曲线鼠标移动、屏幕变化校验、鼠标移动自动暂停

## 适用场景

- 双手离开键盘用语音操作 Windows/Mac 桌面应用
- 用印地语或 Hinglish 命令搜索、打字、点击按钮
- 本地模型环境下私密运行屏幕视觉代理
- 终端自动化中用 headless CLI 执行截图等单条命令

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control your desktop in **Hindi, English, or Hinglish** (plus 100+ languages). Ask Mitra to open apps,search YouTube
> L48: - **Sees your screen & Show numbers:** Connects to vision-capable AI models to find buttons, links, and inputs on y

## 星数曲线

```mermaid
xychart-beta
    title "VishalRaut2106/mitra 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 8 --> 17
    line [9, 11, 13, 14, 15, 16, 16]
```

2026-12-19 9 → 2027-01-01 16（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `82f5f07f93c2` · [字段定义](../../DATASET.md)*
