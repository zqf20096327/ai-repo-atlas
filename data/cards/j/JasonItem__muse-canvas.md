# JasonItem/muse-canvas

⭐ 4 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/JasonItem/muse-canvas) · 个人维护 · 中文 README

**在 Muse Space 内运行的无边画布工作流应用，连接节点并执行**

运行于 Muse TypeScript Space 的无限画布应用：将文本、图片、图像生成、视频、技能五类节点连接为工作流，按拓扑顺序执行，结果回填到节点卡片。节点通过 `@[Node name]` 引用上游实际输出，服务端展开后派发给用户自己的 Muse 执行，图像/视频生成走 Muse 内置能力，不需要外部 API key。图像/视频回填需通过文件头校验，纯文本回填被拒绝。工作流可导出/导入 JSON，资源库默认为空，数据存放在用户自己的 Muse 存储中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类节点（文本/图片/图像生成/视频/技能）组成工作流，按拓扑顺序执行
- `@[Node name]` 引用上游实际输出，运行时展开为完整文本与图片文件
- 结果回填经媒体文件头校验，拒绝空结果
- 工作流 JSON 导出/导入，多画布管理与移动端适配

## 适用场景

- 在画布上串联提示词、参考图与生成节点完成图像/视频生成流程
- 用技能节点让 Muse 按自定义技能规格执行任务
- 导出工作流 JSON 在其他画布中恢复使用

## 场景标签

`工作流自动化` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L10: (a TypeScript Space). Connect text, image, image-generation, video, and skill
> L87: No API key needed: node execution goes through Muse's own agent task channel,

## 星数曲线

```mermaid
xychart-beta
    title "JasonItem/muse-canvas 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dd5258d1439b` · [字段定义](../../DATASET.md)*
