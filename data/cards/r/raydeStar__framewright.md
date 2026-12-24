# raydeStar/framewright

⭐ 14 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/raydeStar/framewright) · [官网](https://github.com/raydeStar/framewright/releases/latest) · 组织维护

**面向导演团队的本地分镜与电影前期制作工作室**

Framewright 是运行于 Windows 工作站的本地优先分镜与前期制作软件，围绕镜头（shot）组织工作流：镜头清单与看板、角色/服装/场景参考管理、参考引导的图像生成、不可变版本与审批门控、3D 场景排布与绑定、动态镜头渲染和声音剪辑时间线。生成能力通过 ComfyUI、Codex ImageGen、GPT Image 等适配器接入，默认关闭需手动启用；项目、媒体与凭据全部保留本地，核心操作不依赖 AI 代理也可完成。3D 建模与绑定由本地运行的 Reference Asset Compiler 配合 Blender 完成，动画镜头编码使用 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 镜头优先的分镜工作流：从一句话到动画镜头，含版本比较与审批门控
- 参考图按生产角色组织（构图帧、钉选参考、风格槽），生成记录实际附加的约束
- 3D previs：参考图生成道具、UE5 Manny 骨架人形绑定、场景排布与精确帧动画渲染
- 本地优先：SQLite 加内容寻址媒体，可验证备份与离线恢复工具

## 适用场景

- 为短片或独立影片逐镜头规划分镜并保持角色视觉一致
- 在本地工作站上迭代生成画面，比较版本后批准进入剪辑
- 用生成的道具与绑定角色排布 3D 场景并渲染动态镜头
- 在时间线上组装画面与声音并导出带混音的 MP4

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L31: Framewright is storyboarding and pre-production software for directors, visual storytellers, and small production t
> L35: Everything runs on your machine. Projects, media, approvals, and credentials stay local, and every core creative ac
> L33: It is not another prompt box, and it is not a ComfyUI graph editor. You describe the shot; Framewright freezes the 

## 星数曲线

```mermaid
xychart-beta
    title "raydeStar/framewright 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-10 11 → 2026-12-24 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 low · 依据 README sha `10c1e72a1513` · [字段定义](../../DATASET.md)*
