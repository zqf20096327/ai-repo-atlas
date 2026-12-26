# ko-itbuddy/anchorwiki

⭐ 3 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ko-itbuddy/anchorwiki) · [官网](https://ko-itbuddy.github.io/anchorwiki/) · 个人维护 · 中文 README

**为 Claude Code 等 AI 代理提供答案锚定源码的本地知识库**

将多个仓库的代码与团队文档汇总为本地知识库，每条回答附带文件名、行号与提交记录，未确认内容标记为「미확인」（未确认）。检索由静态分析工具完成（answer.py/query.py/map.py/check.py 不调用 AI），AI 代理仅按指令格式化输出。知识以 SQL 文本文件存于 Git，供团队共享；本地运行，无服务器、无向量数据库、无 API key。依赖 Git 与 uv，绘制代码地图需对应语言的 language server。许可证为 Elastic License 2.0，禁止以托管/管理服务形式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条回答附文件、行号、提交哈希，未确认内容标注 미확인
- 本地运行：无向量 DB、无 API key，知识以 SQL 文本文件存于 Git
- 检索不调用 AI（answer.py/query.py/map.py/check.py），AI 仅负责按格式作答
- 支持 Claude Code、Codex CLI、Antigravity、Gemini CLI 提问，并可从 Figma/Confluence/Jira 导入

## 适用场景

- 询问某功能改动会影响哪个数据库表并核查原始代码出处
- 团队共享带出处的代码与文档知识库
- 从 Figma、Confluence、Jira 汇集资料并保留来源链接

## 场景标签

 · 领域:开发者工具/知识管理

## 证据(README 行号)

> L14: - **내 컴퓨터에서 돕니다.** 따로 띄울 서버도, 벡터 DB도, API 키도 없습니다. 지식은 SQL 텍스트 파일로 Git에 저장해 팀이 함께 씁니다.
> L17: Claude Code, Codex CLI, Antigravity, Gemini CLI에서 평소 말로 물어도 되고, 명령으로 직접 물어도 됩니다. 팀에 이미 지식 베이스가 있고 묻기만 한다면 기존 팀 지식 베

## 星数曲线

```mermaid
xychart-beta
    title "ko-itbuddy/anchorwiki 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `38134788477b` · [字段定义](../../DATASET.md)*
