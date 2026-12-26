# huggingface/frp

⭐ 183 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/frp) · 组织维护

**为 Gradio Share 链接提供服务的 FRP 分支与自建 Share Server 指南**

FRP（Fast Reverse Proxy）的分支仓库，运行在 Gradio 的 Share Server 上以生成 *.gradio.live 形式的分享链接；tls 分支在 FRP 隧道上实现基于 TLS 的加密。README 解释 FRP Client/Server 的隧道机制，并给出在自有 Linux 服务器上部署 Share Server 的完整流程：安装 Docker、克隆仓库、编辑 frps.ini、构建并运行 frps 容器、开放端口；自建后可通过 Gradio launch() 的 share_server_address 参数使用，获得自定义域名与更长链接有效期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tls 分支在 FRP 隧道上实现 TLS 加密
- FRP Client 二进制覆盖常见操作系统，首次创建分享链接时自动下载
- 提供自建 Share Server 的 Docker 部署流程（docker build/run）
- 自建服务器支持自定义域名、取消 7 天过期限制

## 适用场景

- 自建 Gradio 分享服务器以使用自己的域名
- 让 Gradio 分享链接不按 7 天默认时限过期
- 在私有云 VPC 中部署分享服务器满足安全/隐私要求

## 场景标签

 · 领域:开发部署/网络基础设施

## 证据(README 行号)

> L3: This repo is a fork of Fast Reverse Proxy (FRP), which runs on Gradio's Share Server to enable Gradio's Share links.
> L20: **How does this happen?** Your Gradio app runs on a Python server locally, but we use FRP to expose the local serve
> L33: It's also quite straightforward. In your Gradio app, the only change you'll make is passing in the IP address to yo

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/frp 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-26"]
    y-axis "stars" 182 --> 184
    line [183, 183]
```

2026-12-04 183 → 2026-12-26 183（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `0b55309a8c2a` · [字段定义](../../DATASET.md)*
