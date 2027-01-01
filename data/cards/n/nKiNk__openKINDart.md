# nKiNk/openKINDart

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/nKiNk/openKINDart) · [官网](https://nkink.github.io/openKINDart/) · 个人维护

**韩国上市公司披露从业者：本地编写 DART/KIND 公告并核验财报的 AI 工具**

面向韩国上市公司公告负责人与会计/财务实务人员的 PC 端本地程序，支持 DART 编辑器文件(.dsd)与韩国交易所 KIND 公告文件(.ksd)的编辑、Excel 往来转换、财报与底稿的自动核对、公告案例检索以及基于公告的企业分析。设计原则包括本地执行、编辑/转换功能在无 LLM 时也能运行、数据保存在本地目录、LLM 连接方式可替换（订阅 CLI/API key/本地 Ollama）。提供 Windows/macOS/Linux 可执行文件，代码采用 Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DSD/KSD 公告文件编辑与 Excel 格式无损往返转换
- 文档数字与底稿单一正本（SSOT）自动比对并双向批量整理
- AI 研究流程输出回答、出处与产出物，并按完成标准评分
- 支持自动任务注册、技能沉淀与 MCP 服务器接入

## 适用场景

- 用上期报告与本期 Excel 结算表生成公告草稿并核对附注
- 按期间/类型/公司统计公告并对比公告前后股价反应
- 检索公告格式与相似案例，引用出处核对披露要求
- 将重复性公告查询注册为定时自动任务

## 场景标签

 · 领域:金融/会计与公司披露

## 证据(README 行号)

> L3: KINDart는 DART와 KIND 공시파일 작성, 엑셀 연동, 재무제표 검증, 공시 사례 조사, 공시를 기반으로 한 기업분석을 하나의 로컬 작업 환경에서 지원하는 오픈소스 AI 업무 도구입니다.
> L141: - **AI 에이전트 선택**: LLM이 없어도 변환과 수동 편집은 동작합니다. LLM
> L156: |AI 에이전트 실행|✅ 구독 CLI(Claude Code·Codex·Antigravity) · API(Claude·Gemini·GPT·Solar) · Ollama · 사용 안 함(대기 큐)|

## 星数曲线

```mermaid
xychart-beta
    title "nKiNk/openKINDart 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 10
    line [3, 5, 6, 7, 9, 9]
```

2026-12-14 3 → 2027-01-01 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `e254297d7a3c` · [字段定义](../../DATASET.md)*
