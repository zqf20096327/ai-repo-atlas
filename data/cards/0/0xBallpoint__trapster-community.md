# 0xBallpoint/trapster-community

⭐ 180 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/0xBallpoint/trapster-community) · [官网](https://docs.trapster.cloud/community/) · 个人维护

**内网低交互蜜罐：伪造15种协议服务捕获入侵行为**

面向内网部署的低交互蜜罐，运行仿真的假服务使 nmap/netexec 识别为 Debian 主机或 Windows 域控，任何扫描、连接与登录尝试即视为入侵信号。支持 15 种协议仿真，捕获明文口令与可 hashcat 破解的哈希（NetNTLM、PostgreSQL SCRAM、VNC）；HTTP 引擎支持 YAML 配置克隆任意网站，并可调用 LLM 生成未知请求的响应（含 SSH 伪 shell），README 注明 AI 响应可被指纹识别、不宜作为生产检测手段。日志支持 JSON/ECS 格式输出至终端/文件/API/Redis。单 JSON 配置文件、交互式向导与 Docker 镜像部署。另有商业版提供预配置系统与中央面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 种协议仿真（SSH/RDP/LDAP/MSSQL/MySQL 等）
- 捕获明文口令与 NetNTLM/SCRAM/VNC 哈希
- HTTP 引擎：YAML 克隆网站 + LLM 生成未知 URL 响应
- 日志 JSON/ECS，输出至终端/文件/API/Redis

## 适用场景

- 内网部署诱捕主机，发现扫描与爆破行为
- 捕获攻击者使用的凭据用于分析
- 通过伪造网站观察针对特定设备的攻击工具与行为

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: Trapster Community is a low-interaction honeypot for internal networks. It runs fake
> L17: - **HTTP engine with AI**: clone any website with a YAML configuration, and let AI generate the responses to some H
> L214: The HTTP module can emulate any website. It works with YAML configuration files to match requests using regular ex

## 星数曲线

```mermaid
xychart-beta
    title "0xBallpoint/trapster-community 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-17", "2026-12-18", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 169 --> 181
    line [170, 171, 172, 171, 172, 175, 176, 179, 180, 180]
```

2026-12-03 170 → 2027-01-01 180（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `05824d236855` · [字段定义](../../DATASET.md)*
