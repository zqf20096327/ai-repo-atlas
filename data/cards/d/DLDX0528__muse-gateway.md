# DLDX0528/muse-gateway

⭐ 38 · Python · 推送 2026-12-17 · [GitHub](https://github.com/DLDX0528/muse-gateway) · 个人维护 · 中文 README

**自托管网关：把 muse.ai 会话转成 OpenAI/Anthropic 兼容 API**

将浏览器中已登录的 muse.ai 会话经 Cookie 导出转换为本地网关的凭据，网关以 127.0.0.1 监听并暴露 OpenAI 兼容（/chat/completions、/responses）与 Anthropic 兼容（/v1/messages）两条入口，请求需携带启动时随机生成的 API Key。随包提供工具脚本：Playwright 自动登录抓取 Cookie、格式转换、连通性冒烟验证、Windows 后台启动与开机自启、以及一键写入 DeepSeek Harness provider 配置。前置要求 Python 3.10+ 与 muse.ai 账号；Cookie 过期需重新导出，Linux/macOS 下部分 PowerShell 脚本不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 暴露 OpenAI 与 Anthropic 两条兼容协议入口，模型名统一为 muse
- Playwright 自动登录抓取 muse.ai 会话 Cookie，含手动导出转换的备用路径
- 启动自动生成 32 位随机 API Key，绑定 127.0.0.1 并强制鉴权
- 附带 verify.py 冒烟测试覆盖 health/chat/tools/anthropic 四项

## 适用场景

- 把 muse.ai 网页会话接入 Claude Code、Codex CLI 等编码工具
- 让支持自定义 base_url 的 OpenAI SDK 客户端使用 muse 模型
- 在本机后台常驻网关并开机自启，供多个客户端共用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把你在浏览器里已登录的 **Muse (muse.ai)** 会话，暴露成标准的 **OpenAI / Anthropic 兼容 API**，再接入任意 AI Harness 或客户端（DeepSeek Harness / Clau
> L109: |OpenAI 兼容|`http://127.0.0.1:18081/v1`|`/chat/completions`、`/responses`、`/models`|
> L110: |Anthropic 兼容|`http://127.0.0.1:18081`|`/v1/messages`|

## 星数曲线

```mermaid
xychart-beta
    title "DLDX0528/muse-gateway 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 12 --> 40
    line [14, 20, 32, 33, 35, 38, 38]
```

2026-12-19 14 → 2026-12-28 38（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `13a834c6a93d` · [字段定义](../../DATASET.md)*
