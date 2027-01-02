# wisdomlayer/wisdom

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/wisdomlayer/wisdom) · [官网](https://wisdomlayer.github.io/wisdom-docs/) · 个人维护

**记录 agent 会话并关联到 commit，留存改动原因供回查**

Wisdom 通过 Claude Code、Codex、Pi 自身的 hooks 记录每个请求与工具调用，在 commit 时按精确内容匹配，把提交的每部分对应到产生它的会话步骤，全部保存在本机 .wisdom/ 目录。提供终端命令（glance/open/view）与浏览器查看界面，并为 agent 提供 skill 使其能检索历史会话（含跨 agent 读取）。录制与搜索不调用模型；可经 git remote 在团队间共享（默认关闭）。需 Node.js 24+，仅支持上述三个 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 agent 自身 hooks 记录请求与步骤，按精确内容匹配到 commit
- 跨 agent 读取：Codex 可读 Claude Code 的会话记录
- 录制与搜索不调用模型，数据默认留在本机
- 团队模式经 git remote 以 hidden refs 共享会话

## 适用场景

- 回查某行/某提交背后的原始需求与决策过程
- 代码评审时核对提交内容与最初请求是否一致
- 把会话交接给另一个 agent，免去重复解释
- 团队共享 agent 工作历史以减少重复踩坑

## 场景标签

 · 领域:开发者工具/AI 编程辅助

## 证据(README 行号)

> L9: Wisdom keeps the reason for a change with the commit that made it. It records your sessions with Claude Code, Codex 
> L64:  1, Record: the hooks of Claude Code, Codex or Pi report each request and step as it happens, into .wisdom/. 2, Con
> L87: Recording and search use no model. When your agent reads a session, that counts toward its usual usage. One option,

## 星数曲线

```mermaid
xychart-beta
    title "wisdomlayer/wisdom 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-02"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-04 35 → 2027-01-02 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `155bb9830a78` · [字段定义](../../DATASET.md)*
