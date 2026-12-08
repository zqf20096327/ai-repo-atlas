# diginno-net/opc-vn-business-law

⭐ 120 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/diginno-net/opc-vn-business-law) · [官网](https://diginno.net) · 组织维护

**越南一人公司法律/税务/会计参考技能，供 AI agent 读取**

一个面向 AI agent 的领域知识技能包：以 SKILL.md 为入口，配套 11+ 个专题参考文档、合规清单、注册手续对照表、章程模板，覆盖经营主体选择、个体户转公司 12 步流程、小微企业治理、会计与税务方法选择等内容。安装方式是把目录复制或 git clone 到各 agent 框架的 skills 目录，agent 按自然语言提问读取对应文档并以带 disclaimer 的模板作答。附 Python 税负比较 CLI、单元测试与 eval 集。明确声明仅为参考资料而非法律咨询，数据有时效标注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md + 专题参考文档的技能包结构，兼容 Claude Code/Codex/OpenCode 的 skills 目录
- 12 步个体户转公司流程与 85 项合规义务清单
- Python CLI 先筛条件再模拟税负，缺数据时拒绝下结论
- 自带 self-test、unittest 与 eval 评分体系

## 适用场景

- 问 agent 我该用个体户还是有限公司模式
- 让 agent 帮我生成个体户升级为公司的转换清单
- 比较按营收百分比与申报制两种纳税方式

## 场景标签

 · 领域:法律/财税知识参考

## 证据(README 行号)

> L3: **Skill tham khảo pháp lý – thuế – kế toán cho doanh nghiệp một người tại Việt Nam.**
> L19: |`SKILL.md`|Hướng dẫn cho AI: quy trình, nguyên tắc, mẫu câu trả lời, disclaimer|
> L86: Agent sẽ đọc `SKILL.md`, mở file chuyên đề tương ứng, và trả lời theo mẫu có disclaimer.

## 星数曲线

```mermaid
xychart-beta
    title "diginno-net/opc-vn-business-law 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-14", "2026-11-25", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 104 --> 117
    line [105, 106, 107, 108, 113, 116, 116]
```

2026-11-08 105 → 2026-12-08 116（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `300b74252d57` · [字段定义](../../DATASET.md)*
