# SickoZack/prometio

⭐ 3 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/SickoZack/prometio) · 个人维护

**统一的 AI 桌面/移动客户端：连接 Colab GPU、API 或本地模型进行聊天与代理任务**

Rust/Tauri 构建的原生应用，覆盖 Linux、Windows 与 Android，提供 LLM 聊天（含网页搜索与 Deep Research）、沙箱化 AI 代理、图像/视频生成工作室、可跨设备同步的常驻个人机器人，以及离线语音听写。代理具有文件读写、浏览器操作、命令执行能力，带四档权限级别与 Linux 沙箱隔离；支持多模型协作分工。模型来源为 Google Colab GPU、OpenAI 兼容 API 或本地服务器，用户自带账号与密钥，GPL v3.0、零遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱化代理：文件读写、内嵌浏览器、MCP 插件与命令执行
- 四档权限控制（Plan/Ask/Auto/Full）与消息级 Rewind 回滚
- 多模型协作：一个主模型分派任务，最多四个模型配合执行
- 100% 离线端上语音听写（Telegram TinyASR，约 34 MB/语言包）

## 适用场景

- 在同一应用里用 Colab GPU 或 API 密钥运行聊天与图像生成
- 让代理整理文件、修测试、比价并直接操作浏览器完成
- 手机与电脑共用一个常驻机器人，跨设备同步记忆与提醒

## 场景标签

`AI 助手` `图像生成` `视频生成` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Prometio** simplifies everything into a single fast, lightweight Rust/Tauri workspace: LLM chat with web search & 
> L16: |**Models & GPUs**|Google Colab GPUs (`llama.cpp`, FreeToken, Strata, ComfyUI, Diffusers), any OpenAI-compatible AP

## 星数曲线

```mermaid
xychart-beta
    title "SickoZack/prometio 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `f8ce93bd256b` · [字段定义](../../DATASET.md)*
