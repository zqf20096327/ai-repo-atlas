# waazy-w/explain-like-im-5

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/waazy-w/explain-like-im-5) · 个人维护

**让 Claude 把技术术语改写为平实英文并保留事实的技能包**

一个 Claude 技能（skill），由 SKILL.md 指令、替换词参考、示例、评测集和打包脚本组成，不含工具或网络调用。功能包括：一句话定义术语并举例说明、改写术语密集文本且保留全部数字/条件/期限/警告、解释报错与代码但不改动原始错误信息、保留并首次定义必要术语。通过 skills CLI 安装或克隆到 ~/.claude/skills 目录，新会话自动加载或按名称调用，可用 Python 3 脚本打包为 .skill 文件上传 Claude.ai。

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

- 改写术语密集文本时保留全部数字、条件、期限与警告
- 解释报错和代码时不改动错误文本、路径或命令
- 由指令与参考文件组成，不添加工具或发起网络调用
- 自带评测集与校验/打包脚本，可用 make 或 Python 3 验证

## 适用场景

- 让新加入团队的成员读懂 PR 描述
- 向非母语或新手读者解释技术文档
- 弄懂 429 Too Many Requests 等报错的含义与排查方向

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: A Claude skill that turns jargon into plain technical English — without dropping the facts.
> L31: npx skills add waazy-w/explain-like-im-5 -g

## 星数曲线

```mermaid
xychart-beta
    title "waazy-w/explain-like-im-5 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `03f2772ff5ff` · [字段定义](../../DATASET.md)*
