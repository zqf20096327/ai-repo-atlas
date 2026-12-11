# diginno-net/opc-vn-business-law

⭐ 120 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/diginno-net/opc-vn-business-law) · [官网](https://diginno.net) · 个人维护

**越南一人公司法律-税务-会计参考技能包，供 AI agent 检索引用**

以 agent skill 形式组织的越南个体经营/一人公司参考资料库：SKILL.md 定义回答流程与免责声明，references/ 覆盖经营主体选择、公司治理、超小企业会计、税务、户口转公司 12 步流程、劳动报告与进口商品税务等专题，并标注每份法规的生效状态与数据核查日期。附 Python 税负对比 CLI、单元测试与 eval 脚本。安装方式为将目录复制或 git clone 到 agent 的 skills 目录（Claude Code/Codex/OpenCode）。声明仅为参考资料，非法律/税务咨询，不涵盖诉讼、并购等场景。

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

- 按专题组织的 references 文件与法规生效状态来源（00-legal-status.md）
- Python CLI 税负对比脚本：默认先筛条件，数据不足时拒绝给结论
- 提供单元测试与 eval 评测集用于校验回答
- 安装目标覆盖 Claude Code、Codex、OpenCode 的 skills 目录

## 适用场景

- 让 AI agent 解答个体户转公司、税务方法选择等问题并核对现行法规
- 将企业自身运营文件交由 agent 对照生效法规做差异分析
- 用 checklist 自查新设小企业的合规义务

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: **Skill tham khảo pháp lý – thuế – kế toán cho doanh nghiệp một người tại Việt Nam.**
> L36: |`SKILL.md`|Hướng dẫn cho AI: quy trình, nguyên tắc, mẫu câu trả lời, disclaimer|

## 星数曲线

```mermaid
xychart-beta
    title "diginno-net/opc-vn-business-law 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-25", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 105 --> 121
    line [106, 107, 108, 113, 116, 120, 120]
```

2026-11-12 106 → 2026-12-11 120（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a01f40a93204` · [字段定义](../../DATASET.md)*
