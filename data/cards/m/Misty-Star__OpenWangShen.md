# Misty-Star/OpenWangShen

⭐ 6 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Misty-Star/OpenWangShen) · 个人维护 · 中文 README

**让 AI Agent 自动填写与投递校招网申表单的本地引擎**

以 npm 全局包分发的校招网申自动化 CLI：维护本地 SQLite 简历证据档案库，驱动持久化 Chromium 填写北森、Moka、飞书、Hotjob 等网申表单，支持岗位检索、停招链接剔除、跨企业字段记忆与提交前三方比对复核。通过 Skills CLI 注册为 Agent 技能后在 Claude Code、Cursor 等客户端中以自然语言调用；也向脚本开发者输出结构化 JSON 的子命令。默认停在预览页由本人提交，签名/验证码/测评等场景暂停交还用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地证据档案库：客观事实强制关联简历原文出处，缺日期精度时主动询问
- 北森 Phoenix、Moka 等网申系统的专用表单识别与控件适配规则
- 预览防篡改复核：比对本地档案、表单草稿与官网最终预览页
- 可选 SmsForwarder 短信转发实现北森首次短信登录自动化

## 适用场景

- 秋招春招批量投递时免去在北森/Moka 重复填表
- 把牛客或公众号看到的网申链接直接丢给 Agent 投递
- 管理多份简历材料并核对版本间冲突
- 在脚本中以 JSON 协议调用底层 CLI 做自动化流程

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: 相比传统浏览器填表插件或纯提示词脚本，OpenWangShen 采用**「本地证据数据库 + 确定性浏览器引擎 + Agent Skill」**架构：
> L55: 通过 Skills CLI 安装 `wangshen` 技能——终端会弹出交互式菜单，供你勾选正在使用的 AI 客户端（**Claude Code、Cursor、Codex、Antigravity、Windsurf、Cline**
> L126:  面向脚本与工具开发者的底层 CLI 说明

## 星数曲线

```mermaid
xychart-beta
    title "Misty-Star/OpenWangShen 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-18", "2026-12-23"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-09 4 → 2026-12-23 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `ae2c2062e193` · [字段定义](../../DATASET.md)*
