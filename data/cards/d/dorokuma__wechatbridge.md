# dorokuma/wechatbridge

⭐ 12 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dorokuma/wechatbridge) · 个人维护 · 中文 README

**把个人微信消息桥接到终端编码 agent，回复与文件双向回传**

后台运行的 Python 桥接程序：通过腾讯 iLink 长轮询接收个人微信的文本、语音、图片与文件，交给本机已登录的 CLI agent（agy/codex/grok/dsh/pig）处理后，将回答与生成文件经加密 CDN 回传（上限 100MB）。语音自动转写；/backend 支持运行时热切换后端；按用户维护独立工作区、历史与会话状态；内置危险提示词确认门、发送者白名单、串行队列与并发上限，附带 systemd 部署单元与 cgroup 内存限制模板。需 Python 3.10+，至少配置并登录一个后端 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 个人微信扫码即用，iLink 长轮询无需公网 IP 或企业微信
- 5 个后端 CLI 运行时热切换，按用户独立工作区与历史
- 语音转写、图片/文件直传 agent、生成文件经 CDN 回传
- 危险提示词关键词门 + 确认 token，发送者白名单默认拒绝

## 适用场景

- 在微信里远程给本机的编码 agent 下任务并取回产物
- 多人各自通过微信使用同一主机上的 agent，互不串会话
- 小内存 VPS 上以 systemd 多实例方式常驻运行

## 场景标签

`编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L14: WeChatBridge runs in the background and keeps long-polling WeChat for new messages through Tencent's official iLink
> L20:     C <--> D["🤖 CLI Agents<br/>agy / codex / grok / dsh / pig"]
> L30: |🔀 **5 backends, hot-swap**|`/backend` switches `agy` / `codex` / `grok` / `dsh` / `pig` at runtime — no restart, p

## 星数曲线

```mermaid
xychart-beta
    title "dorokuma/wechatbridge 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [11, 10, 11, 12, 12]
```

2026-12-04 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `291c055c9a20` · [字段定义](../../DATASET.md)*
