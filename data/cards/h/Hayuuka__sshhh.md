# Hayuuka/sshhh

⭐ 3 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/Hayuuka/sshhh) · 个人维护 · 中文 README

**让 AI agent 执行 SSH 但接触不到密码的本地凭据工具**

以 skill/脚本形式提供的本地 SSH 代理层：用户在独立控制台窗口录入密码，加密存入本地密码库（AES-GCM + scrypt），AI 调用时只引用主机名，脚本自行解密、连接并执行命令。支持多 agent 共用一份配置、命令与文件路径的白/黑名单策略、输出自动脱敏与 50 KiB 截断、JSONL 审计日志、主机指纹 TOFU 校验、可选 SSH 密钥认证及 hosts.toml 完整性签名。文档明确声明本地策略是防手滑而非安全边界，审计日志可被同用户进程改写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 密码只经脚本不经 AI：独立窗口录入、密文入库、输出自动替换 [REDACTED]
- 命令与文件通道正则策略（allow/deny），含 shell 元字符默认拒绝
- JSONL 审计日志、主机指纹 TOFU、hosts.toml HMAC 完整性签名
- 状态码协议：脚本返回保留退出码并给出 AI 应采取的下一步

## 适用场景

- 让 AI 编程助手部署代码到服务器而不把密码写进 .env 或对话
- AI 排查线上问题：看日志、查磁盘、重启服务
- 限制 AI 只能跑只读命令，事后审计它跑了什么
- 公司要求生产环境密码不进入任何第三方 AI 服务

## 场景标签

 · 领域:开发者工具/安全与凭据管理

## 证据(README 行号)

> L4: 让 AI 能连你的 SSH 服务器，但它**永远看不到密码**。
> L14: - 让 **Claude Code / Codex / DSH / Zcode / WorkBuddy** 这类 AI 编程助手
> L30: sshhh 换了个做法：**密码只经过脚本，不经过 AI**。

## 星数曲线

```mermaid
xychart-beta
    title "Hayuuka/sshhh 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `5e63190e1866` · [字段定义](../../DATASET.md)*
