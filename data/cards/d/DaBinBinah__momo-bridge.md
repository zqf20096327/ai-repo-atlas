# DaBinBinah/momo-bridge

⭐ 5 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/DaBinBinah/momo-bridge) · [官网](https://x.com/yedabinbinah) · 个人维护 · 中文 README

**把 Momo 私人助手转成 OpenAI 兼容接口的反代插件**

hey-momo 的非官方反代插件，通过 Momo 网页端接口把用户的 Momo 私人助手封装为 OpenAI 兼容 API，可在 Magpie 中作为普通模型调用，也可接入 Cherry Studio、DSH、OpenCode 等支持 OpenAI 接口的客户端。提供流式输出、主动性低/中/高模型切换、每周 Token 额度查询，对话在 Momo 中以侧聊形式保留上下文。限制：需邀请制 Momo 账号，不执行客户端工具/MCP/Skill，暂不支持图片文件，仅限个人自用。另提供独立本地服务模式与诊断命令。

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

- 将 Momo 助手封装为 OpenAI 兼容 API，支持流式输出
- 通过模型名切换主动性低/中/高（账号级设置）
- 提供 npx 诊断命令检测安装、登录与额度状态
- 支持独立本地服务模式与邮箱验证码/浏览器/Cookie 三种登录方式

## 适用场景

- 在 Magpie 等 OpenAI 兼容客户端里直接与自己的 Momo 助手对话
- 无桌面服务器上以 Cookie 方式运行本地 API 服务
- 查看和管理 Momo 账号的每周 Token 额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: 把你在 Hey Momo 的私人助手 **Momo** 接进 **Magpie**，当普通模型用。
> L10: 支持流式输出，接好后 **Cherry Studio、DSH、OpenCode** 等任何支持 OpenAI 接口的客户端都能直接和 Momo 聊。
> L74: - 独立本地服务 / Standalone server: `MOMO_COOKIE='name=value; …' npx -p momo-bridge momo-bridge-api` → `http://127.0.0.1:

## 星数曲线

```mermaid
xychart-beta
    title "DaBinBinah/momo-bridge 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-21 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a2f17c67770c` · [字段定义](../../DATASET.md)*
