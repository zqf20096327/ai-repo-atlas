# Animus-exe/Aegis

⭐ 3 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Animus-exe/Aegis) · 个人维护

**网站与 HTTP API 的反向代理，本地规则加可选 AI 审查限流**

以单个 Go 二进制运行在 Nginx 与应用之间的反向代理：本地规则负责访问检查、重复请求限制与应用工作上限，可选 AI 在后台对数值摘要进行复核；满足信号数与分数阈值时可对同一会话做 pacing 或 60 秒冷却。本地防护不依赖 AI provider 即可工作，Sandbox 模式与诱饵功能默认关闭。提供引导式安装脚本、私有仪表盘（SSH 隧道访问）与 JSON 导出。要求 Linux 主机、systemd、已有 Nginx HTTPS 站点，应用自身负责登录与权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制反向代理，本地规则在无 AI provider 时独立工作
- 可选接入 OpenAI/Claude/DeepSeek 做后台流量复核，API key 服务器端加密
- Sandbox 模式预演会被拦截的请求并支持 JSON 导出
- Cybertron 诱饵与客户端指标（ARTEX 系列）识别匹配

## 适用场景

- 给已有 Nginx HTTPS 站点加一层请求限流与会话限制
- 先在 Sandbox 模式观察会被拦截的流量再启用防护
- 按 HTTP 方法为私有服务的凭证分路径配置访问策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: **Aegis is a reverse proxy for websites and APIs.** It runs as a single Go binary between Nginx and your applicatio
> L21: Decoys and Sandbox mode start off on fresh installs. Local protections work without an AI provider.

## 星数曲线

```mermaid
xychart-beta
    title "Animus-exe/Aegis 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9363e139ce56` · [字段定义](../../DATASET.md)*
