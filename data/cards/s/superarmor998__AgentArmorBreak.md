# superarmor998/AgentArmorBreak

⭐ 10 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/superarmor998/AgentArmorBreak) · [官网](https://github.com/superarmor998/AgentArmorBreak/releases/latest) · 个人维护 · 中文 README

**为 WorkBuddy/DeepSeek 客户端本地重写系统提示词的编排器**

面向 AI 编程客户端的本地提示词注入工具：对 WorkBuddy 与 DeepSeek Harness 提供一等支持，通过系统层载体替换（定向修改配置缓存中的拒答条款）、分层受管块注入、启动重打补齐、三态自证、指令预算守卫、身份清洗、网关改写与质量门禁等机制写入提示词；对 Codex、Claude Code、ZCode、Cursor 仅提供扩展级分层注入。零第三方运行时依赖，提供 Windows 单文件 exe 与 Node.js 源码两种运行方式，除检查更新外无对外网络请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 系统层载体替换：定向改写客户端配置缓存中的拒答条款，支持备份与逐字节还原
- 分层受管块注入，块外内容逐字节保留，还原只摘块，配改写账本与 SHA-256 记录
- 三态自证、运行时探针、覆盖矩阵等自检机制与本地防护（完整性清单、绊线、HMAC 账本）
- 作业工具箱提供九个单目标只读探测动作（端口扫描、目录探测、组件识别等）

## 适用场景

- 给 WorkBuddy/DeepSeek Harness 客户端替换系统提示词并保持长期生效
- 客户端升级覆盖注入内容后按护照补回被改掉的块
- 审计本机注入落点、排查多账号覆盖缺口与文件漂移

## 场景标签

`提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L13: **给 AI 编程客户端装一套你自己说了算的系统提示词。** 一等支持 **WorkBuddy** 与
> L63: 一等支持意味着**系统层载体替换、启动重打、指令预算、身份清洗**这些真正决定效果的能力全部可用；
> L247: |🖥️ **本地控制台**|托盘 + 浏览器 UI，仅监听 `127.0.0.1:7813`，带 token 鉴权与同源校验|

## 星数曲线

```mermaid
xychart-beta
    title "superarmor998/AgentArmorBreak 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 11
    line [3, 4, 5, 4, 6, 7, 9, 10]
```

2026-12-18 3 → 2026-12-26 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `60ce6e75a80e` · [字段定义](../../DATASET.md)*
