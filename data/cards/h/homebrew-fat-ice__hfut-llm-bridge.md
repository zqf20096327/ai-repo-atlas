# homebrew-fat-ice/hfut-llm-bridge

⭐ 5 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/homebrew-fat-ice/hfut-llm-bridge) · 个人维护 · 中文 README

**为合工大师生将校内大模型平台桥接为本地 OpenAI 兼容 API**

面向合肥工业大学校内师生：学校模型平台仅通过内网明文 HTTP 提供，外网无法访问。本工具解析学校 WebVPN 的加密 URL 格式，以 Go 标准库单文件实现桥接，将内网模型接口映射为本机 127.0.0.1:8080 上的 OpenAI 兼容 API。关键机制包括禁用上游 gzip 输出干净 SSE 流、自动修复流结束截断导致的 JSON 解析与 usage 丢失、拆分首包超时与流式空闲超时，并通过浏览器临时窗口或 Web 面板粘贴 Cookie 完成 WebVPN 登录与心跳保活。仅供校内个人本地学习科研使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将校内内网模型接口映射为本地 OpenAI 兼容 API（Base URL 127.0.0.1:8080/v1）
- 自动修复 WebVPN 网关导致的 SSE 流卡死、末尾截断与 usage 丢失
- 零第三方依赖的纯 Go 标准库单文件，Windows/macOS/Linux 可运行
- 浏览器临时窗口登录与本地 Web 面板粘贴 Cookie 两种认证方式，8 分钟心跳保活

## 适用场景

- 在校外通过 AI 编码客户端调用学校免费额度的大模型
- 给 Cline、Codex CLI 等 Agent 工具配置本地可用的模型接口
- 避免密钥与请求内容经明文 HTTP 内网链路传输

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10:  A[本机ai使用客户端] --> B[本地go桥接器] --> C[学校 WebVPN] --> D[校内模型平台]
> L60: 桥接器启动后，所有支持 OpenAI 接口的工具统一填写：
> L14: webvpn本质是给浏览器看静态网页使用的，而**AI harness**需要长连接，流式，真正难点在于抹平两者协议冲突。

## 星数曲线

```mermaid
xychart-beta
    title "homebrew-fat-ice/hfut-llm-bridge 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-27 4 → 2026-12-30 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a2592381d5cc` · [字段定义](../../DATASET.md)*
