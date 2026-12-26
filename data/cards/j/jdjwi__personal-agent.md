# jdjwi/personal-agent

⭐ 69 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/jdjwi/personal-agent) · 个人维护

**自托管个人/团队 AI agent，以成员身份进 KakaoTalk 群聊**

以机器人账号形式被邀请进 KakaoTalk 群聊的自托管 agent，大脑为 Claude。功能包括：@提及应答与私聊应答、读取图片/PDF、按房间隔离的记忆与夜间记忆整理、日程安排与 Google Calendar 正式邀请、远程 MCP 服务器与 REST API 调用、SSH 服务器命令执行、个人云电脑浏览器自动化（Playwright）、Apple Watch 健康数据读取，以及加密 Vault。限制：KakaoTalk 无官方群聊 bot API，采用非官方客户端登录，存在账号被限制的风险；需一台常开 Mac 与 Claude API key。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 房间级隔离记忆、每日摘要与夜间记忆整理
- 远程 MCP 服务器与 REST API 连接，目录含 17 个通过校验的官方 MCP 服务
- 个人云电脑浏览器自动化与加密 Vault（模型不可见密钥值）
- '提议→展示风险→批准'的安全策略与每日/每月成本限额

## 适用场景

- 在 KakaoTalk 群聊中邀请 AI 助手帮团队处理日程与查询
- 让 agent 通过个人云电脑代为操作网站（如办理业务）
- 将 GitHub、Notion 等服务通过 MCP 接入群聊助手
- 结合 Apple Watch 健康数据做个人状态对话

## 场景标签

`AI 助手` `聊天机器人` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: 메신저 단톡방에 사람처럼 초대해서 쓰는 **셀프호스팅 개인·팀 AI 에이전트**입니다. 지금은 카카오톡을 지원하고, 다른 메신저는 채널 어댑터로 붙일 수 있게 설계했어요. 두뇌는 Claude입니다.
> L28:  메신저(카카오톡…) ──▶ 채널 어댑터 ──▶ 게이트웨이(src/index.ts) ──▶ 에이전트 코어(src/brain.ts) ──▶ Claude API

## 星数曲线

```mermaid
xychart-beta
    title "jdjwi/personal-agent 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-20", "2026-12-26"]
    y-axis "stars" 40 --> 71
    line [42, 64, 67, 68, 69, 69]
```

2026-12-05 42 → 2026-12-26 69（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ce14e5797575` · [字段定义](../../DATASET.md)*
