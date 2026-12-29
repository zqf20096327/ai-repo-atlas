# Nayjest/lm-proxy

⭐ 178 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Nayjest/lm-proxy) · 个人维护

**统一多家 LLM 提供商与本地推理的 OpenAI 兼容 HTTP 网关**

基于 Python 与 FastAPI 构建的 HTTP 代理服务器，将 Google、Anthropic、OpenAI 等云端提供商与本地 PyTorch 推理统一到单一 OpenAI 格式 API 端点。支持按模型名通配符模式动态路由请求、实时 token 流式输出、虚拟 API 密钥管理与分组访问控制（可对接 Keycloak/OIDC 校验），配置文件支持 TOML/YAML/JSON/Python，可通过 pip 安装作为 Python 库导入或以独立服务运行，官方提供 Docker 镜像与 Docker Compose 示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型名模式（通配符）将请求路由到不同提供商
- 虚拟 API 密钥与用户分组访问控制，支持外部 HTTP 校验（Keycloak/OIDC）
- TOML/YAML/JSON/Python 四种配置格式与 env: 环境变量引用
- 可作为 Python 库导入或独立 HTTP 服务运行，支持负载均衡配置示例

## 适用场景

- 不改客户端代码切换云端提供商与本地模型
- 为团队按分组分配不同模型的访问权限与配额
- 在多个上游服务间做简单负载均衡

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Lightweight, OpenAI-compatible HTTP proxy server / gateway unifying access to multiple Large Language Model provide
> L15: Built with Python, FastAPI and MicroCore, **LM-Proxy** seamlessly integrates cloud providers like Google, Anthropic
> L27: - **Dynamic Routing**: Route requests to different LLM providers based on model name patterns

## 星数曲线

```mermaid
xychart-beta
    title "Nayjest/lm-proxy 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-28", "2026-12-29"]
    y-axis "stars" 160 --> 179
    line [161, 162, 165, 167, 168, 169, 172, 173, 178, 177, 178, 178]
```

2026-11-30 161 → 2026-12-29 178（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb611fbfc9ac` · [字段定义](../../DATASET.md)*
