# navadeep0508/Kryth

⭐ 122 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/navadeep0508/Kryth) · [官网](https://kryth.vercel.app) · 个人维护

**Windows 桌面 AI agent：编码、终端、浏览器自动化一站式**

面向 Windows 10/11 的原生桌面 AI agent，用 Tauri 2 + React 19 界面连接受监管的 Python agent 运行时（kryth-bridge sidecar）。功能覆盖工作区文件读写与 inline diff 编辑、终端命令与测试执行、嵌入式 WebView2 多标签浏览器自动化、计划清单与多步工作流验证。会话受后端就绪门控（IPC、进程健康、loopback WebSocket 认证）。0.1.0 仅提供未签名的 x64 NSIS 安装包，需自行配置云端或本地 LLM provider 的 API key。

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

- 编码工具链：read/write/edit/apply_patch/grep 等路径受限文件操作与 diff 查看
- 嵌入式 WebView2 多标签浏览器自动化（DOM 快照、虚拟指针）
- 受监管终端执行与 test_runner（pytest/vitest/cargo 等）
- 多 provider 支持：OpenAI 兼容 API、Anthropic、Gemini、本地服务器

## 适用场景

- 在桌面端用自然语言驱动 agent 修改项目代码并跑测试
- 自动化网页操作而无需占用物理鼠标键盘
- 接入本地 Ollama/LM Studio 做离线编程助手

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A native Windows desktop AI agent for coding, terminal execution, internal WebView2 browser automation, planning, a
> L22: KRYTH is a native Windows desktop AI agent that connects a Tauri 2 + React 19 interface directly to a supervised Py

## 星数曲线

```mermaid
xychart-beta
    title "navadeep0508/Kryth 星数(近 3 点)"
    x-axis ["2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 120 --> 123
    line [121, 122, 122]
```

2026-12-25 121 → 2027-01-02 122（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6909a0aad5ef` · [字段定义](../../DATASET.md)*
