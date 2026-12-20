# congduan/andagent

⭐ 3 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/congduan/andagent) · [官网](https://congduan.github.io/andagent/) · 个人维护 · 中文 README

**Android 端上 AI 助手：对话直接调用设备能力，自带工具目录**

面向 Android 的端上 AI 助手应用：对话中直接调用文件、日历、蓝牙/Wi-Fi、传感器、NFC、屏幕录制、shell、SQLite 等系统 API，结果以富卡片（图表/图片/地图/音视频/表格）内联渲染。前端为打包进 APK 的 React + assistant-ui；原生层为 Kotlin WebView 壳与工具注册表；模型接入任意 OpenAI 兼容端点，经 OkHttp 代理、SSE 流式返回，单轮最多 200 次工具调用。带分层记忆、LiveLoop 后台唤醒、QuickJS 脚本、cron 定时任务。需自行用 Gradle 构建 APK，无预编译安装包路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 200 个原生工具，覆盖设备信息/文件/日历/通信/NFC/相机/VPN 等域
- QuickJS 脚本引擎（独立线程、64MB 限制、超时中断）与 SQLite/文档生成
- 分层记忆与 LiveLoop：跨定时唤醒继续 agent 工作
- 模型为自带（BYO）：任意 OpenAI 兼容端点，密钥仅存本机

## 适用场景

- 在手机上用对话直接操作文件、日历、NFC、相机等设备功能
- 通过 SSH/Termux 工具在对话中执行远程或本地脚本
- 本地网络连接 Ollama/LM Studio 做离线优先的端侧助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: An on-device AI assistant for Android. It calls device capabilities directly from the conversation — files, media st
> L11: - **Model**: any OpenAI-compatible endpoint. Requests are proxied through native OkHttp (to bypass WebView CORS) an
> L32:        ├─ llmFetchStart/llmCancel → OkHttp → OpenAI-compatible endpoint (SSE stream back)

## 星数曲线

```mermaid
xychart-beta
    title "congduan/andagent 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `021bc2972b0e` · [字段定义](../../DATASET.md)*
