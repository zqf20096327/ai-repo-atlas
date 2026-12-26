# 0xbitx/kira

⭐ 3 · HTML · MIT · 推送 2026-11-22 · [GitHub](https://github.com/0xbitx/kira) · 个人维护

**面向渗透测试者的 Linux 桌面 Web 攻击测试套件**

Kira 是一个 Linux x86-64 桌面应用，运行本地拦截 HTTPS 代理并记录全部请求响应，提供 Intercept、Repeater、Intruder、Decoder/Comparer、54 项漏洞检查与 32 个侦察模块的扫描器、站点地图、1,053 条 payload 库、OAST 回调与 JWT 工具。AI analyst 为可选功能，可调用 OpenRouter、DeepSeek、本地 Ollama、LM Studio 或任意 OpenAI 兼容端点对捕获流量做摘要与分析。以自包含 ELF 分发，需 GTK 3 与 WebKitGTK 4.1，无 headless 模式，数据全部留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地拦截 HTTPS 代理（mitmproxy 后端）+ 全流量检查器，支持 HAR 1.2 导出
- 54 项 Web 漏洞检查与 32 个侦察模块，支持 Tor 路由与会话复用
- 1,053 条 payload / 64 类别、Intruder 四种攻击模式、OAST 回调与 Race lab
- 可选 AI analyst 接入 OpenRouter/DeepSeek/Ollama/LM Studio 或任意 OpenAI 兼容端点

## 适用场景

- 对自有或授权目标做 Web 渗透测试与红队演练
- 在本地拦截并重放、fuzz 修改浏览器流量
- 打 CTF 或搭建安全实验环境

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L23: **Kira is a desktop app for testing web applications.** It runs a local
> L62: - **AI analyst:** opt-in summaries and analysis of captures, suspicious
> L80: Kira is a single self-contained **Linux x86-64 ELF** with the proxy core,

## 星数曲线

```mermaid
xychart-beta
    title "0xbitx/kira 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c52348b59925` · [字段定义](../../DATASET.md)*
