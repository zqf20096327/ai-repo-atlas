# shk4065/HYU-AI-Credit-Analysis

⭐ 14 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/shk4065/HYU-AI-Credit-Analysis) · [官网](https://hyu-ai-credit-analysis.streamlit.app/) · 组织维护

**面向企业信贷审查人员的 PDF 企业信用分析 AI Web 应用**

由首尔大学团队构建的基于 Streamlit 的 Web 应用，用于辅助韩国信用担保审查工作：审查人员上传企业材料（PDF/DOCX/HWPX/TXT）或获取 DART 公示信息，计算四个财务比率并与韩国央行行业平均值进行对比，随后 Gemini 从五个维度分析业务，提出实地调查问题，并生成可编辑的报告草案（支持 PDF/Word/HWPX/TXT 格式）。当 Gemini 失败时，工具会切换至 Groq 的 gpt-oss-120b。分析获取到韩国央行 128 个行业的内置统计数据。不支持扫描图像的 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Gemini 主分析，配以自动备用切换至 Groq
- PDF 财务金额提取，配有人工验证与修正
- 四大财务比率与韩国央行官方行业平均值的对比
- 报告草案支持四种格式导出；通过 DART API 获取公示信息

## 适用场景

- 准备非上市中小企业的信用审查材料
- 计算财务比率并与行业平均值进行对比
- 起草实地调查问题及审查报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: ### 기업심사 담당자의 자료 검토부터 보고서 작성까지 돕는 인간·AI 협업 웹서비스
> L85: |3|AI 기업분석|제품·서비스, 사업모델, 기술 및 시장 경쟁력 분석|
> L113:  🔄 장애 대응 Gemini 장애 시 독립 무료 예비 AI(Groq)로 조건부 전환

## 星数曲线

```mermaid
xychart-beta
    title "shk4065/HYU-AI-Credit-Analysis 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-29"]
    y-axis "stars" 3 --> 15
    line [4, 7, 10, 14, 14]
```

2026-12-05 4 → 2026-12-29 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5a82e3fe8bc2` · [字段定义](../../DATASET.md)*
