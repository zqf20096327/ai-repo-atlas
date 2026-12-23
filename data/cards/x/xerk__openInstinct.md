# xerk/openInstinct

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/xerk/openInstinct) · 个人维护

**可自托管的个人 AI 助手：自带浏览器与终端，密码对模型保密**

开源自托管的个人 AI 助手基础设施：Claude 模型逐步决策，驱动真实 Chrome 与终端代替用户完成购物、订餐、写代码等任务。凭证存于本机 AES-256-GCM 加密保险库，模型只见名称不见值；沙箱会话可暂停恢复、登录 Cookie 加密备份还原；每步操作写入哈希链式 JSONL 审计日志。支持本地 --local 模式与自托管 E2B（Firecracker microVM）沙箱，Python 3.11+ 与 Anthropic API key 为必需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加密保险库：模型按名索取凭证，值经 stdin 输入且截图与日志中隐藏
- 自托管 E2B 沙箱（Firecracker microVM），会话暂停恢复、登录跨沙箱还原
- 哈希链式 JSONL 审计日志，支持 oi audit verify 校验
- 本地模式直接使用已安装 Chrome，无需额外账户

## 适用场景

- 让助手用保存的登录和卡信息代我在电商网站搜索下单
- 在隔离沙箱中让 AI 浏览网页、读取邮件验证码并完成登录
- 让助手读写文件、跑测试修复代码等终端任务
- 自托管多用户助手服务，凭证不出本机

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: openInstinct: open-source, self-hosted personal AI assistant
> L43: A Claude model decides each step and works with a real, non-headless Chrome and a terminal, in
> L55: |**Vault**|Logins and cards are encrypted on your machine. The model only ever sees names like `noon.password`.|

## 星数曲线

```mermaid
xychart-beta
    title "xerk/openInstinct 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 3]
```

2026-12-12 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a4b47cf088ec` · [字段定义](../../DATASET.md)*
