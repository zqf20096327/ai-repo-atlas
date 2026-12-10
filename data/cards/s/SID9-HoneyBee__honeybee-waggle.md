# SID9-HoneyBee/honeybee-waggle

⭐ 3 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/SID9-HoneyBee/honeybee-waggle) · 个人维护

**在本地网页界面统一使用 Claude 与 GPT 订阅 CLI 和 API，并跨会话传递上下文**

面向同时持有 Claude 与 ChatGPT 订阅及 API 额度的用户，提供本地运行的 Web 界面，支持四种执行方式：本机运行 Claude Code CLI、Codex CLI、直接调用 Anthropic Messages API 与 OpenAI Responses API。会话间可通过附件共享问答整理内容，跨厂商附件需确认。API 模式可连接文件夹进行文件读取与修改，执行由本地服务器完成并需逐次审批，含敏感文件强制审批、API 密钥存入 OS 凭据存储、Claude API 月预算上限等机制。仅限本机使用，无登录认证，禁止暴露到外部。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种执行方式：Claude Code/Codex CLI 与 Anthropic/OpenAI API 直连
- 会话间附件共享问答整理内容，跨厂商附件发送前确认
- API 模式文件夹操作需审批，路径越界阻断，敏感文件强制审批
- 密钥存入 Windows 凭据管理器，提供 Claude API 月预算上限

## 适用场景

- 在同一个界面切换使用 Claude 与 GPT 的订阅和 API
- 把上一个会话的问题和最终回答带给下一个会话继续工作
- 让模型在指定文件夹内读写文件并逐次审批修改

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: Claude와 GPT를 **구독(CLI 에이전트)과 API로 한 화면에서** 쓰고, **서로의 세션 내용을 이어받아** 작업하는 로컬 웹앱입니다.
> L25: |Claude 구독|내 PC의 Claude Code CLI 실행|작업 폴더에서 파일 읽기·수정·셸 실행|
> L109: apps/server    Node + TypeScript. CLI 실행·API 호출 어댑터, 세션 저장, WebSocket 서버

## 星数曲线

```mermaid
xychart-beta
    title "SID9-HoneyBee/honeybee-waggle 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `def369d19e9e` · [字段定义](../../DATASET.md)*
