# bbaz123/novel-studio

⭐ 11 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bbaz123/novel-studio) · 个人维护 · 中文 README

**长篇小说作者：本地优先的 AI 小说创作与连续性管理工坊**

面向长篇连载与网文作者的本地小说创作应用：章节编辑器配合故事圣经、角色状态追踪、伏笔账本、剧情线健康检查与确定性连续性预检。AI 为可选功能，通过 OpenAI 兼容端点或 DeepSeek Harness 调用，生成内容以提案形式交作者审核。Node.js + SQLite，零 npm 依赖，服务器绑定 127.0.0.1，无账号与云同步；AI 自动驾驶流水线在当前版本未做端到端重测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 伏笔账本与剧情线健康检查，写作前检索未收束线索
- 18 层预算感知上下文组装（14 基础 + 4 门控）
- 确定性连续性预检，不调用模型即可标记冲突
- 一键成书流水线：上下文→蓝图→正文→多重门控→提交，含成本与暂停恢复控制

## 适用场景

- 写百章以上长篇连载时追踪角色状态避免前后矛盾
- 管理伏笔线索确保后期章节收束
- 在本地环境离线写作、按需接入 AI 起草
- 通过本地 HTTP API 做小说工作流自动化

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Novel Studio is an open-source, **local-first AI novel writing studio** for long-form fiction, serialized stories, a
> L24: - **Local by default.** The server binds to `127.0.0.1` and the library is a local SQLite database. AI is optional 
> L66: |**Offline-first and scriptable**|Write without AI; optionally use OpenAI-compatible endpoints or DeepSeek Harness.

## 星数曲线

```mermaid
xychart-beta
    title "bbaz123/novel-studio 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 11, 11]
```

2026-12-12 10 → 2026-12-27 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `267d2f8ee0a2` · [字段定义](../../DATASET.md)*
