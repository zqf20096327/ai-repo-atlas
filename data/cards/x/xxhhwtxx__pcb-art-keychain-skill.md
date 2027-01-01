# xxhhwtxx/pcb-art-keychain-skill

⭐ 15 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/xxhhwtxx/pcb-art-keychain-skill) · 个人维护 · 中文 README

**给 AI Agent 用的装饰 PCB 设计 Skill：参考图转可打样 EDA 工程**

一个挂载于 AI Agent 工具的 Skill（SKILL.md + Python 脚本），用户给出参考图片与尺寸/配色/结构参数后，AI 在本地执行分色、制造几何计算、沉金面积双口径检查，生成嘉立创 EDA 专业版的 create_in_eda.js 脚本与 V3 .epro2 工程归档，导入后即可下单打样。限制：下单表面处理与阻焊颜色须手动核对；第三方角色图片与衍生图案数据不在 MIT 授权范围内。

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

- 本地生成 DFM 约束下的双面装饰 PCB 几何与 V3 .epro2 工程归档，含独立回读校验器
- 沉金双口径核算：露铜比例 ≤20% 与单片 ≤20cm² 免费打样线
- 板内 CNC 镂空铣槽、无孔画卡、背面文字正向镜像等工艺选项
- 内置 5 套可运行工程验证套件（run_contest_cases.py）

## 适用场景

- 把喜欢的图案做成 PCB 挂件或艺术礼牌并送板厂打样
- 让 AI Agent 按图片自动完成装饰 PCB 的分色与工艺检查
- 在嘉立创 EDA 专业版中导入脚本或工程归档快速出图

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: 把参考图片一键转化为符合板厂 DFM 约束的 **嘉立创 EDA 专业版** 双面装饰 PCB 与艺术礼牌：**AI 在本地完成多层分色、超采样制造几何、双口径沉金面积核算、原生 `create_in_eda.js` 脚本与 V3 
> L101: 2. 将 `pcb-art-keychain/` 放入你所使用的 AI Agent 工具（Claude Code / OpenAI Codex / Google Gemini CLI & Antigravity / DeepSe
> L111: 请读取 pcb-art-keychain/SKILL.md，按工程工作流把我的参考图做成嘉立创 EDA 专业版双面装饰 PCB。

## 星数曲线

```mermaid
xychart-beta
    title "xxhhwtxx/pcb-art-keychain-skill 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-31 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ce88f0e68aa2` · [字段定义](../../DATASET.md)*
