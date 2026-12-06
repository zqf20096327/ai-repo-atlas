# huggingface/frp

⭐ 183 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/huggingface/frp) · 组织维护

**Gradio 分享链接的自建 FRP 分享服务器（FRP fork）**

Fast Reverse Proxy（FRP）的 fork，运行在 Gradio Share Server 上以生成 Gradio 的 share 链接。FRP 由客户端（打包了常见操作系统的二进制，首次创建分享链接时下载）与服务端（官方托管，也可自建）两部分组成。README 给出自建分享服务器的完整流程：Linux 服务器、弹性 IP 与通配符域名、安装 Docker、克隆仓库、编辑 frps.ini 配置、Docker 构建并运行容器、开放端口；自建可使用自定义域名、去除 72 小时链接过期限制、并将流量收于私有 VPC 内。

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

- 作为 Gradio share=True 链接的底层反向代理服务端
- 支持自定义域名替代 *.gradio.live
- 自建服务器可移除 72 小时链接过期限制
- 提供 Dockerfile 构建 frps 服务端容器

## 适用场景

- 为自己的 Gradio 应用生成自定义域名的分享链接
- 企业内网/VPC 环境下自托管分享服务以控制流量
- 需要链接长期有效而非 72 小时过期的场景

## 场景标签

 · 领域:网络工具/开发部署基础设施

## 证据(README 行号)

> L3: This repo is a fork of Fast Reverse Proxy (FRP), which runs on Gradio's Share Server to enable Gradio's Share links.
> L18: **How does this happen?** Your Gradio app runs on a Python server locally, but we use FRP to expose the local serve
> L20: * FRP Server: this runs on Gradio's Share Server, but since the FRP Server is open-source, you can run it on your o

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/frp 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 182 --> 184
    line [183, 183]
```

2026-12-04 183 → 2026-12-06 183（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7bc812d62ba0` · [字段定义](../../DATASET.md)*
