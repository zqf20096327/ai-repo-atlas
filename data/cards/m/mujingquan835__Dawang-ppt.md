# mujingquan835/Dawang-ppt

⭐ 195 · JavaScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/mujingquan835/Dawang-ppt) · 个人维护 · 中文 README

**面向中文汇报场景的纯 Node PPT 组版引擎，AI 驱动直出可编辑 PPTX**

以 agent skill 形式安装的确定性纯 Node 引擎：将多源文档、Excel、照片与口述要求交给 AI 客户端后，经 ingest 摄取（去重、Excel 健壮解析、隐私脱敏）→ outline:lint 规则拦截 → 三档制作深度，直出单文件离线可编辑 HTML 工作台。接收者在 Chrome/Edge 中离线改字改数、切换 4 套零丢内容版式与 3 套配色，可导出原生可编辑 PPTX/PDF/PNG。要求 Node.js 22+，主要在 macOS + Chrome 验证，Windows/Linux 全链路尚未全量验收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多源摄取含中文企业 Excel 健壮解析与隐私自动脱敏
- 确定性规则拦截占比不等于 100%、漏斗非递减、必讲证据缺失
- 交付单文件 HTML 离线工作台，4 类数据组件双击改数并跨版式同步
- 导出 PPTX 将文字/形状/SVG 映射为 PowerPoint/WPS 原生可编辑对象

## 适用场景

- 把季度材料快速整理成面向经营负责人的复盘汇报
- 团队交接离线可继续精修的演示文件
- 按口述要求先出大纲评审表再制稿的汇报流程

## 场景标签

 · 领域:办公效率/演示文稿制作

## 证据(README 行号)

> L7: 把多源文档、Excel 明细、现场照片与汇报要求交给 AI，通过确定性纯 Node 引擎默认直出**单文件离线可编辑 HTML 工作台**——内置汇报规则开箱即用，无需云端服务。交付后同事可在 Chrome / Edge 中离线双击
> L24: - **内置汇报规则，开箱即用**：规则随 skill 内置在 `skills/dawang-ppt/references/rules/`，无需额外下载外部规则目录即可直接制稿。
> L88: 确认输出 `"ready": true` 后，在 AI 客户端（Codex / Claude Code / WorkBuddy / Antigravity / Cursor 等）中直接附上素材并说明需求即可，例如：

## 星数曲线

```mermaid
xychart-beta
    title "mujingquan835/Dawang-ppt 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-04", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-26", "2026-12-27"]
    y-axis "stars" 188 --> 197
    line [190, 189, 190, 192, 194, 195, 196, 195, 195]
```

2026-11-28 190 → 2026-12-27 195（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5323c510c3a6` · [字段定义](../../DATASET.md)*
