# kai1537/soojoy-pt

⭐ 7 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kai1537/soojoy-pt) · [官网](https://www.soojoy.net/pt/) · 个人维护 · 中文 README

**给安全从业者的 AI Agent 自动渗透测试自托管平台**

开源自托管的渗透测试平台：将授权目标交给 AI Agent，自动编排容器化 Kali 中的 nmap、sqlmap、ffuf、nuclei、hydra 等 50+ 工具，完成信息收集、漏洞扫描与验证，并生成 Markdown/HTML 九章客户报告。提供专业模式（终端工作台、内网横向、反弹 Shell、任务与报告中心）与无障碍模式（对话式渗透、语音输入）。通过白名单限制可测目标、默认仅允许本机、硬拦截灾难性命令，任务观测含 token 消耗统计。Windows 一行命令安装或 Docker Compose 部署，支持飞牛 fnOS 与在线 OTA 更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Agent 自动编排 Kali 容器内 50+ 渗透工具并生成九章客户报告
- 白名单授权护栏：默认仅本机回环，硬拦截灾难性命令
- 支持 OpenAI 兼容接口（默认 DeepSeek，可配本地 Ollama）
- 内网横向、反弹 Shell 会话管理与攻防技能库扩展

## 适用场景

- 对自有或书面授权的资产做自动化渗透测试
- 红队与安全服务商生成客户交付报告
- CTF 与安全教学环境的实验平台

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: SOOJOY.AI 是一套开源自托管的 **AI 渗透测试平台**（AI pentest platform）：把已授权目标交给 AI Agent，它会自动完成信息收集、漏洞扫描、nmap / sqlmap / ffuf / nucl
> L91: - **AI 黑盒渗透**：标准 / 快速 / 深度档位，SQLi、XSS、SSRF、IDOR、RCE、弱口令、JWT 等技能定向；支持自定义打法与技能多选。
> L119: - 内存建议 **4GB 以上**（Kali 按需安装工具时占用更高），磁盘预留 **10GB 以上**；

## 星数曲线

```mermaid
xychart-beta
    title "kai1537/soojoy-pt 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `573a0eb2c253` · [字段定义](../../DATASET.md)*
