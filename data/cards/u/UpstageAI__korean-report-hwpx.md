# UpstageAI/korean-report-hwpx

⭐ 28 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/UpstageAI/korean-report-hwpx) · [官网](https://upstageai.github.io/korean-tax-mcp/) · 组织维护

**给韩国公务员的公文 MCP 服务器：生成机构格式 HWPX 文件**

以 MCP 服务器形式运行的工具：用户现有的 AI 客户端（如 Claude、ChatGPT）将备忘录或草稿整理为公文结构 JSON，本服务器提供写作规范、结构校验，并按 52 个韩国中央行政机构的格式规则值生成 HWPX（한글）文件，覆盖报告书、新闻报道资料、起案文、会议纪要、民愿回信文、法定书式等文档类型。全部处理在本地完成，不发送外部数据、无需 API key。输出为草稿，需在 한글 中确认后使用；起案文金额需韩文汉字并记。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 52 个中央行政机构的格式规则生成 HWPX 公文（规则值基于 2,670 件新闻报道资料调查）
- 提供结构校验、页数预测检查、已有 HWPX 表格空格读取与填写、指定文字替换等 MCP 工具
- 本地运行，无外部传输、无需 API key
- 可通过 UTF-8 JSON 文件追加机构自定义书式

## 适用场景

- 把会议备忘录整理成科长汇报用的 1 页报告书
- 生成附内部决算起案文（별지 제1호서식）
- 填写已有 한글 表格文件中的空白栏
- 对收到的 HWPX 文件仅替换指定文字

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: **공무원 공문서(보고서·보도자료·기안문 등)를 기관 서식 HWPX로.** 쓰고 있는 AI(Claude·ChatGPT 등)가 메모·초안을 공문서 구조로 정리하면, 이 서버가 작성 규칙을 알려 주고 구조를 점검
> L19: **Claude Code** — 한 줄: `claude mcp add korean-report-hwpx -- uvx korean-report-hwpx`
> L111: |`build_document`|구조 JSON → 기관 서식 HWPX(보고서·보도자료·기안문·민원 회신문·회의록·법정 서식(별표 4)·추가 공문형 서식). 입력 정규화(기호·대시·앞 공백 제거) + 고칠 

## 星数曲线

```mermaid
xychart-beta
    title "UpstageAI/korean-report-hwpx 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-15", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 25 --> 29
    line [26, 27, 26, 27, 28, 28]
```

2026-11-28 26 → 2026-12-27 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e924f13550df` · [字段定义](../../DATASET.md)*
