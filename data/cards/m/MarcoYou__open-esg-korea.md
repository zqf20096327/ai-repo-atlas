# MarcoYou/open-esg-korea

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/MarcoYou/open-esg-korea) · [官网](https://github.com/MarcoYou/open-esg-korea/releases/latest) · 个人维护

**让 AI 客户端用自然语言查询韩国上市公司 ESG 数据的 MCP 服务器**

将 KRX ESG 门户、GIR 温室气体综合信息中心、KIND 公示三处来源的 5 家机构 ESG 等级、温室气体排放量、企业治理指标、可持续经营报告原文封装为 14 个 MCP 工具，供 Claude Desktop、Cursor、ChatGPT Codex 等 AI 客户端以自然语言直接调用。等级数据不落盘、每次实时抓取，响应附来源、年份与使用条件。提供 .mcpb 桌面安装包（macOS/Windows）与 uv 源码运行方式，无需 API key；图像 PDF 无法读取（无 OCR）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个 MCP 工具覆盖 ESG 等级、温室气体排放、治理指标、报告原文检索
- 三处公开数据源均无需 API key，等级不存储、实时获取
- 报告附录表格解析为行×列结构并支持 CSV/Excel 输出
- 提供 Claude Desktop .mcpb 安装包（Apple Silicon/Intel/Windows 64 位）

## 适用场景

- 用自然语言查询某公司 5 家机构的 ESG 等级与历年趋势
- 检索上市公司温室气体排放量并与报告公示值对照
- 读取可持续经营报告 PDF 中的关键词位置与附录数据表
- 按行业、产业分类筛选并比较上市公司 ESG 表现

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L26: AI 클라이언트(Claude Desktop, Cursor 등)가 자연어로 바로 물을 수 있게 하는 게이트웨이입니다.
> L35:     S["open-esg-korea<br/>MCP 서버 · 도구 14개<br/>값마다 출처 · 연도 · 이용조건"] --> D["Claude Desktop · ChatGPT<br/>「삼성전자 ESG 등급

## 星数曲线

```mermaid
xychart-beta
    title "MarcoYou/open-esg-korea 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-04 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ccf19f74851e` · [字段定义](../../DATASET.md)*
