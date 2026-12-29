# dohwanyeo/V2Ray

⭐ 3 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/dohwanyeo/V2Ray) · [官网](https://v2ray.now) · 个人维护 · 中文 README

**Ubuntu/Debian V2Ray 节点一键部署脚本，含 AI 自愈排障**

面向海外 VPS 的 V2Ray 服务器部署脚本，架构为 VMess AEAD + WebSocket + Nginx TLS 1.2/1.3 真证书 + 纯 IP 握手拦截 + 学术站反代伪装 + TCP BBR。提供交互式向导完成域名解析、证书签发与客户端配置输出（vmess:// 链接/二维码/Clash Meta），内置 v2ray-ctl 命令行做 11 项体检、幂等自愈与 15 分钟 systemd 巡检，可选接入 Morse 推理平台调用中文 AI 排障助手。支持 Ubuntu 20.04+ 与 Debian 11+ 的 x86_64/arm64。声明与 Project V/V2Fly 无隶属。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- git clone 后一条 bash 命令完成安装与 11 项体检
- 三套自动域名方案：NameSilo API、Cloudflare cf CLI、deSEC 免费域名
- v2ray-ctl doctor/fix/chat 与 15 分钟 systemd 自愈巡检
- 内置 AI 排障对话，发送前本地脱敏且限定只读白名单命令

## 适用场景

- 在海外 VPS 上一键部署带真站伪装的 V2Ray 节点
- 没有 Linux 基础时照清单完成域名、证书与客户端导入
- 换公网 IP 或证书过期后自动修复解析与续期
- 让桌面 AI 助手或内置 AI 排障命令诊断节点故障

## 场景标签

 · 领域:网络工具/代理部署

## 证据(README 行号)

> L28: 本仓库砍掉了所有容易暴雷的裸奔协议，只打磨一套经过多年生产环境验证的黄金架构：**`V2Ray v5 (VMess AEAD) + WebSocket + Nginx TLS 1.2/1.3 真证书 + 纯 IP 握手硬件级拦截 
> L148: v2ray-ctl chat      # 启动内置中文 AI 排障工程师，用大白话提问即可自动查日志并执行修复

## 星数曲线

```mermaid
xychart-beta
    title "dohwanyeo/V2Ray 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `db7663857d81` · [字段定义](../../DATASET.md)*
