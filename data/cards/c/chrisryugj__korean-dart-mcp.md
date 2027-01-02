# chrisryugj/korean-dart-mcp

⭐ 139 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/chrisryugj/korean-dart-mcp) · [官网](https://www.npmjs.com/package/korean-dart-mcp) · 个人维护

**韩国 DART 公示数据的 MCP 服务器：让 AI 助手查询公示、财务、股权与 XBRL**

基于韩国金融监督院 OpenDART 电子公示系统的 MCP 服务器与 CLI，将 83 个 DART API 封装为 MCP 工具（v0.9 起为 18 个），覆盖公示检索、财务报表、股权变动、XBRL 解析；附带内幕交易信号、会计风险评分、质量检查清单等分析框架，以及 HWP/PDF 附件转 Markdown 功能。面向韩国个人投资者与开发者，通过 Claude Desktop、Cursor 等客户端调用，需 OpenDART 免费 API key（每日 20,000 次）。README 自述定位为研究辅助，不含行情图表与实时股价。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 83 个 DART API 封装为 MCP 工具，覆盖公示/财务/股权/XBRL
- XBRL presentation/calculation linkbase 解析并自动做合计校验，输出 Markdown
- HWP/HWPX/PDF/DOCX/XLSX 附件经 kordoc 引擎转 Markdown
- 提供 insider_signal 聚类、disclosure_anomaly 0-100 评分、5 指标质量对比等分析工具

## 适用场景

- 让 AI 助手汇总持仓公司高管和大股东的买卖公示
- 检索近 30 天决定回购自家股票的上市公司名单
- 把年报附件转成 Markdown 后让 AI 摘要风险因素章节

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **OpenDART를 조회하고 분석하는 MCP 도구 18개** 공시·재무·지분·XBRL + **버핏급 애널리스트 프레임(내부자 시그널·회계 리스크·퀄리티 체크리스트)** + **HWP/PDF 첨부 마크다운화*
> L9: > 금융감독원 OpenDART 전자공시 기반 MCP 서버 + CLI. Claude Desktop, Cursor, Windsurf, Claude Code 등에서 바로 사용 가능.
> L390: - **LLM 네이티브용** — 이 프로젝트. raw 테이블을 **전문가가 쓰는 각도**(버핏 체크리스트·내부자 시그널·회계 리스크 스코어·공시 타임라인·마크다운 원문)로 한 번 더 정제해, AI 어시스턴

## 星数曲线

```mermaid
xychart-beta
    title "chrisryugj/korean-dart-mcp 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 128 --> 140
    line [129, 130, 131, 132, 133, 134, 135, 138, 139, 139]
```

2026-12-04 129 → 2027-01-02 139（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fc597f87363d` · [字段定义](../../DATASET.md)*
