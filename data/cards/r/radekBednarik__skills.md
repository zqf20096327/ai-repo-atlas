# radekBednarik/skills

⭐ 3 · Shell · MIT · 推送 2026-11-20 · [GitHub](https://github.com/radekBednarik/skills) · 个人维护

**给 Claude Code 等 agent 用的组合测试设计技能集**

以 SKILL.md 格式发布的 agent 技能集合，目前包含 pict-pairwise-testing 一个技能：将需求、规格、API、表单或配置矩阵转化为 Microsoft PICT 模型，调用真实 PICT 引擎运行，返回带正/负标记的测试用例表、模型文件、行数对比与建模假设。技能通过 npx skills CLI 安装或手动复制到 agent 的 skills 目录；运行依赖 PICT 可执行文件（≥3.7.4），缺失时仅提示获取途径并需用户明确同意，仓库另附 eval 提示与脚本测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将需求/配置矩阵转化为 PICT 模型并运行真实 PICT 引擎
- 输出 .pict 模型文件、.tsv 结果、正/负用例表与建模假设
- 缺失 PICT 时不擅自安装/下载，需用户明确同意
- 支持 PICT_BIN 环境变量、PATH、用户缓存目录三级查找

## 适用场景

- 为多浏览器/多系统/多语言组合场景生成 pairwise 测试用例
- 功能开关数量多时筛选需要测试的组合
- 为表单类功能设计负向组合测试

## 场景标签

 · 领域:软件工程/测试设计

## 证据(README 行号)

> L3: Agent skills for free use. Each skill lives in its own folder under
> L11: |`pict-pairwise-testing`|Designs pairwise (all-pairs) and n-way combinatorial test cases with Microsoft PICT. It tu

## 星数曲线

```mermaid
xychart-beta
    title "radekBednarik/skills 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6cfacfcae8b6` · [字段定义](../../DATASET.md)*
