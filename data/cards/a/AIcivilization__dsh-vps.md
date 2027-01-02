# AIcivilization/dsh-vps

⭐ 16 · JavaScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/AIcivilization/dsh-vps) · [官网](https://aicivilization.github.io/dsh-vps/) · 组织维护 · 中文 README

**把 DeepSeek Harness 一键部署到 VPS 的登录网关工具**

针对 DeepSeek Harness（DSH）默认仅信任本机浏览器、反代到公网后特权页面失效的问题，本工具在 VPS 上以一条 curl|bash 命令或在本机 DSH 内填表安装，前置一个零运行时依赖的 Node 登录网关（dsh-gate）：scrypt 口令 + HMAC 会话 Cookie + 登录限流，服务端完成 DSH 会话认证后透传，使设置、API Key、插件市场在公网域名下照常可用。自动 HTTPS 由 Caddy 签发续期，systemd 托管，提供备份回滚、一次性启动令牌向导与运维 CLI。环境要求 Ubuntu 22.04+/Debian 12+、2C2G 以上、端口 80/443 开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零运行时依赖登录网关（dsh-gate）：scrypt 口令 + HMAC 会话 + 登录限流
- Caddy 自动签发续期 HTTPS 证书，改域名热加载
- DSH 官方版本一键升级：备份 → 自检 → 失败自动回滚
- 以 DSH 插件形式提供填表式 SSH 安装/卸载（Mac/Windows/Linux）

## 适用场景

- 把 DSH 部署到自己的 VPS，随时用浏览器访问原版界面
- 公网安全暴露 DSH 的设置页、API Key 与插件市场
- 国内网络环境用 --mirror cn 加速安装

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L21: > **这是 DSH 的 VPS 部署工具：把带登录界面的原版 DSH 装到你自己的 VPS 上，之后在任何地方用浏览器访问。** 两种装法任选其一：
> L37: dsh-vps 用一个零运行时依赖的登录网关（dsh-gate）架在 DSH 前面：公网请求先过 scrypt 登录门，再由网关以服务端身份完成 DSH 会话认证并透传。你在任何地方打开浏览器，用的都是官方原版的 DSH Web 
> L145: **新装直接是官方最新版。** 安装时取 npm 上官方最新版（与下面的升级提示同一规则：latest 与 next 中较新、发布满 12 小时）；万一装不上或装好起不来，自动退回本项目验证过的版本。想指定版本：安装命令末尾加 

## 星数曲线

```mermaid
xychart-beta
    title "AIcivilization/dsh-vps 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2027-01-02"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 16]
```

2026-12-04 13 → 2027-01-02 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cfe99111505c` · [字段定义](../../DATASET.md)*
