# gorkemio/izlek

⭐ 4 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/gorkemio/izlek) · 个人维护

**给土耳其语招标团队解析技术规格书并与投标文件做可追溯比对**

本地运行的土耳其语投标审查工具：将技术规格书（PDF/图片/Markdown/纯文本）逐条解析为条款，为每条提取义务等级、标准、证书要求与风险分；再将投标文件与条款逐条比对，给出满足/部分/缺失/不符判定与原文引用，人工确认后生成可追溯性矩阵（CSV/Markdown）。OCR、分类、比对、嵌入、重排各阶段调用 EVREN LLM Gateway 的模型完成，条款数据存于本地 SQLite；无认证机制，默认仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐条解析规格书并按页提取文本与 SVG 图表（OCR 用 dots-ocr/deepseek-ocr-2）
- 每条比对结果附带投标原文逐字引用与人工确认流程
- 基于嵌入与重排的机构记忆：相似历史条款检索与问答
- 6 类领域审计配置文件，机构自有评分标准可 JSON 导入导出

## 适用场景

- 逐条核对投标文件是否满足技术规格书要求
- 生成招标评标的可追溯性矩阵与风险报告
- 检索历史项目中对相似条款的处理先例

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L4:  Teknik şartnameleri ayrıştıran, tekliflerle kanıt alıntılarıyla karşılaştıran ve izlenebilirlik matrisi (RTM) ile r
> L29:  Teknik şartnameyi PDF, görsel (PNG, JPEG, WebP), Markdown ya da düz metin olarak yükle. Metin sayfa sayfa çıkarılı
> L92: Model çıktıları şemayla doğrulanır ve yalnızca o anki batch'teki maddelere yazılır; model başka bir maddenin kararı

## 星数曲线

```mermaid
xychart-beta
    title "gorkemio/izlek 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-02 4 → 2026-12-04 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `672dbe7ebd46` · [字段定义](../../DATASET.md)*
