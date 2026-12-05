# DavidLearning1023/bilibili-info-gathering

⭐ 3 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/DavidLearning1023/bilibili-info-gathering) · 个人维护 · 中文 README

**基于 MCP 的 B站议题取证工具：产出可核对的信源地图**

以 MCP server（14 个工具，stdio）加方法论 SKILL.md 构成：MCP 层提供搜索、字幕、评论、弹幕、抽帧、ASR 转写等取数工具，skill 层实现双轴信源评级（来源 A–F × 可用度 1–4）、冲突单列、三类缺口声明与检索协议落盘，结论可被账本复核。三档力度（L1 速览/L2 深挖/L3 攻坚）按措辞与议题复杂度自动判档，产出 md/HTML/PDF 报告。面向要拿结论去争论或写入第三方材料的研究者，不做单视频总结、不绕过登录与付费限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双轴信源评级（来源 A–F × 可用度 1–4）与冗余度/冲突标记
- 三类缺口声明与检索协议、调用账本落盘，数字可复算
- 14 个 MCP 工具覆盖搜索、字幕、评论、弹幕、图片判读、本地 ASR 转写
- 交付前自检脚本对照基线只报新增问题

## 适用场景

- 就一个争议议题在 B站收集可核对的证据并形成报告
- 写调研材料时声明样本偏差与未覆盖缺口
- 识别搬运视频、扫描评论区提示词注入风险

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L27:  Topic-level evidence gathering from Bilibili: dual-axis source grading, conflicts listed side by side, gaps declar
> L105: ## 架构：MCP 做手，skill 做脑
> L99: 分工上，MCP 只负责「拿到干净的数据」，判断全部留给方法论 skill——


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `46340e7a44c0` · [字段定义](../../DATASET.md)*
