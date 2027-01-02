# the-sentinel-ai/sentinel-ai

⭐ 4 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/the-sentinel-ai/sentinel-ai) · 组织维护

**给安全测试人员的桌面自主侦察与漏洞审计 agent**

以 Rust + Tauri v2 + Svelte 5 构建的桌面安全工作站，内置自主 agent 循环，通过聊天与斜杠命令驱动原生 Rust 工具执行 HTTP 请求、目录探测、JS 分析、DNS/端口扫描、二进制静态检查等侦察任务。发现以证据门控看板管理，可一键导出 Markdown 报告；支持轮换代理池的严格 fail-closed 保护、会话持久化与即时中止。仅限授权测试用途，LLM 通过任意 OpenAI 兼容 API 接入，API key 本地存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部工具依赖：HTTP 客户端、目录探测、端口扫描等全部以原生 Rust 实现
- 证据门控漏洞看板与一键 Markdown 报告导出
- 轮换代理池 + 熔断器，代理失败时严格 fail-closed 不暴露真实 IP
- lossless context.json 会话持久化与精确时间线恢复

## 适用场景

- 对获授权的目标执行目录发现、端口扫描等侦察
- 从 JS 文件中提取 API 路由与疑似硬编码密钥
- 汇总证据生成结构化的漏洞 Markdown 报告
- 通过代理池在测试中保护本机 IP

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Autonomous Desktop Security &amp; Reconnaissance Agent
> L40:     U[User Chat & Slash Commands] --> UI[Svelte 5 + Tauri v2 UI]
> L88: - **Endpoint URL & Model:** Works with any OpenAI-compatible Chat Completions API.

## 星数曲线

```mermaid
xychart-beta
    title "the-sentinel-ai/sentinel-ai 星数(近 3 点)"
    x-axis ["2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `af600e980d41` · [字段定义](../../DATASET.md)*
