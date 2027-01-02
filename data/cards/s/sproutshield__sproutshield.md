# sproutshield/sproutshield

⭐ 4 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/sproutshield/sproutshield) · [官网](https://sproutshield.org) · 组织维护

**家庭安全与反诈自托管平台：保护儿童与老人上网安全**

面向 Android 与 Windows 的家庭安全、家长控制与诈骗防护平台，服务儿童、青少年、老人及注重隐私的用户。核心机制：设备端规则与 ONNX 模型先行风险检测，可疑文本可选用临时性服务端 LLM 分诊（仅内存分析、不存原始消息）。组件包括 Kotlin Android 应用、.NET 8 Windows 服务、Next.js 家庭仪表盘与 FastAPI 后端，支持 Docker Compose 自托管，提供本地 Ollama 或 LiteLLM 两种 LLM 接入配置。许可证为 Elastic License 2.0，禁止未授权托管服务。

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

- 设备端 ONNX 风险检测（toxicity + 诈骗模式），不读取私人消息
- 可选临时性 LLM 分诊：Ollama 本地 Docker 或 LiteLLM 网关，零持久化
- Android/Windows 客户端 + Next.js 家庭仪表盘 + FastAPI 后端全栈
- 支持家庭自托管、Cloudflare Tunnel 或云主机部署

## 适用场景

- 为孩子设备设置应用/网站拦截与屏幕时间查看
- 为老人配置诈骗短信与远程访问陷阱预警
- 在家用 NAS 或树莓派自托管家庭安全服务
- 通过 Cloudflare Tunnel 远程访问家中防护服务器

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: SproutShield is a **free, source-available family safety, parental control, and scam protection platform** for Andr
> L12: This project started as a self-hostable, auditable alternative to apps like Bark, and has grown to also protect eld
> L18: - **Android app** — native Kotlin + Jetpack Compose with on-device ONNX risk detection, Scam Shield warnings, app/w

## 星数曲线

```mermaid
xychart-beta
    title "sproutshield/sproutshield 星数(近 3 点)"
    x-axis ["2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3b5e93124ed5` · [字段定义](../../DATASET.md)*
