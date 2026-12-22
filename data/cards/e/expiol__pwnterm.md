# expiol/pwnterm

⭐ 72 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/expiol/pwnterm) · [官网](https://pwnterm.sh) · 个人维护 · 中文 README

**终端红队 CLI Agent，记住渗透过程并锁定代理与范围**

以 Go 编写的终端交互式红队 Agent：用本地 SQLite 保存攻击图（资产、凭据、假设、死路），支持会话中断恢复；可跨 admin/user/未认证三种会话重放同一请求以发现授权缺陷（BOLA）；将扫描器输出蒸馏为资产；内置范围检查与代理钉扎，代理断开时关闭连接并锁定直连流量；每条发现附请求/响应与一键复现命令，可导出证据 zip。首次启动需选择模型，通过自然语言对话配置代理、范围与远程机器。仅限授权安全测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 攻击图持久化，中断的运行可恢复
- 多角色请求重放对比以定位授权漏洞
- 代理钉扎与范围 kill-switch，失联即锁直连流量
- 发现附复现命令并可导出自包含证据 zip

## 适用场景

- 授权渗透测试中记录资产、凭据与已测假设
- 批量重放多角色会话查找 BOLA 类授权缺陷
- 整理扫描器输出为资产清单
- 汇总带证据包的测试报告

## 场景标签

`网络安全` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **The red-team agent for your terminal. Remembers the engagement, locks your proxy and scope, and backs every findin
> L31: Pick a model on first launch (DeepSeek, Claude, OpenAI, Gemini, local Ollama/vLLM, or any custom gateway), then tal
> L35: - **Persistent attack memory** — discovered assets, credentials, tested hypotheses, and dead ends survive long runs

## 星数曲线

```mermaid
xychart-beta
    title "expiol/pwnterm 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 68 --> 73
    line [69, 70, 72, 72]
```

2026-12-18 69 → 2026-12-22 72（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b109264f2ad6` · [字段定义](../../DATASET.md)*
