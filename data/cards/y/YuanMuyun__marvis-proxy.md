# YuanMuyun/marvis-proxy

⭐ 3 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/YuanMuyun/marvis-proxy) · 个人维护 · 中文 README

**把腾讯 Marvis 变成本机 OpenAI 兼容 API 的 Windows 代理**

Windows 桌面代理程序（另提供安卓 APK），通过 QQ/微信扫码登录腾讯 Marvis 账号，将其包装为本机 OpenAI 兼容 API（/v1/chat/completions，支持 SSE 流式），供 Cherry Studio、ChatBox、LobeChat 等支持自定义 OpenAI 接口的客户端接入。机制包括多账号自动轮换、token 自动刷新、内置 mihomo 内核做出口切换以应对上游风控。需用户自备腾讯账号；默认只监听 127.0.0.1，局域网访问需手动开启。提供安装包与源码构建脚本。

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

- OpenAI 兼容接口：/v1/models 与 /v1/chat/completions（支持流式 SSE），带 CORS
- QQ/微信扫码登录，多账号自动轮换与 token 自动刷新
- 内置 mihomo 内核与 Clash 订阅节点做自动出口，撞风控自动换节点/换设备指纹
- 提供 Windows 安装包与安卓 APK（arm64-v8a，内置 Node 运行时）

## 适用场景

- 让支持自定义 OpenAI 接口的桌面客户端接入腾讯 Marvis 模型
- 手机通过局域网/热点连接电脑上运行的代理服务
- 多账号场景下自动轮换以降低单账号触发风控的频率

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: 把腾讯 Marvis（手机/PC 客户端里用的那个模型）变成本机的 **OpenAI 兼容 API**，给任何支持自定义 OpenAI 接口的软件用（Cherry Studio、ChatBox、OpenWebUI、LobeChat
> L43: - `POST /v1/chat/completions` — OpenAI Chat Completions（支持 `stream: true`）

## 星数曲线

```mermaid
xychart-beta
    title "YuanMuyun/marvis-proxy 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `552e9f31ba28` · [字段定义](../../DATASET.md)*
