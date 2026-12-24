# regents-ai/cloak

⭐ 18 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/regents-ai/cloak) · [官网](https://regents.sh/cloak) · 组织维护

**macOS 菜单栏应用：本地离线 AI 推理与密钥脱敏代理网关**

面向 macOS (Apple Silicon) 用户的隐私推理客户端：本地运行 MLX（vmlx-swift）、Metal llama.cpp 与 libmtmd 视觉引擎，支持离线聊天、音视频转录、PDF 结构化读取与 Photos 问答；CloakDoor 网关在 127.0.0.1:8742 提供 OpenAI/Anthropic 兼容接口，为 Claude Code 等编码代理做密钥脱敏后转发；可选接入 NEAR AI TEE、Venice、Boundless、zkAPI 云端通道，经 Tor 与本地提示词改写（Qwen 3.5 9B）发出请求。三级 Security Profile 控制可连目标，零遥测。要求 Apple Silicon 与 macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地引擎：vmlx-swift MLX、Metal llama.cpp + libmtmd 视觉，权重下载后可完全离线
- CloakDoor 本地网关同时提供 OpenAI 与 Anthropic 接口，路由 Claude Code/Codex/Grok Build/OpenCode/Goose 等编码代理
- TEE 证明校验：Intel TDX quote 验证、混合后量子 TLS、E2EE v3 加密与 Ed25519 响应签名
- 三级 Security Profile（Local Mac only / zkAPI only / Cloud allowed）即时生效，零遥测

## 适用场景

- 在 Mac 上离线运行本地模型进行聊天与照片问答
- 让 Claude Code 等编码代理经本地网关脱敏后再调用模型
- 通过 TEE/Tor/zkAPI 通道进行低关联性的云端推理
- 利用空闲 Apple Silicon 算力参与 Darkbloom Earn 获取收益

## 场景标签

`模型网关` `推理引擎` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Regents Cloak** is a free, open-source (MIT) macOS menu bar app for private AI — run models offline on Apple Silic
> L85: - **Fast local Apple Silicon inference, offline Photos Q&A & native tool calling** — pure-Swift MLX (`vmlx-swift` w
> L88: - **Connected Apps (`CloakDoor`) with Per-App Policies, Privacy Shield & Spend Guardrails** — speaks both **OpenAI*

## 星数曲线

```mermaid
xychart-beta
    title "regents-ai/cloak 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 19
    line [4, 5, 6, 9, 10, 12, 14, 16, 17, 18, 18]
```

2026-12-03 4 → 2026-12-24 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ca105ea4b2bc` · [字段定义](../../DATASET.md)*
