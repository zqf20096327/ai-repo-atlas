# amirmushichge/blender-ltx-layout-to-render

⭐ 32 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/amirmushichge/blender-ltx-layout-to-render) · [官网](https://amirmushich.com) · 个人维护

**让 agent 把 Blender 灰盒布局渲染成成品视频镜头的技能**

以 agent 技能形式提供的视频生成流水线：在 Blender 中用灰色盒体快速搭建场景 blockout，渲染灰度布局视频后，先由图像模型重绘第一帧确定风格，再由 LTX-2.5 与 Layout to Render IC-LoRA 沿灰度视频保持形状与运动、按风格帧上色，输出 2048x1152 的成品镜头。可通过让 Claude Code、Codex 等 agent 阅读 SKILL.md 执行，也可手动运行仓库内脚本。需 Blender 4.2+、ffmpeg、Comfy Cloud 与图像模型的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 灰盒 blockout → 布局渲染 → 风格帧 → LTX 上色的四步流水线
- LTX-2.5 + Layout to Render IC-LoRA，保持原相机与运动、按风格帧换外观
- 输出 2048x1152，示例在 Comfy Cloud 上 144 秒完成
- SKILL.md 供 agent（Claude Code/Codex 等）自动执行全流程

## 适用场景

- 分钟级预览大片级场景的最终观感再决定建模
- 同一灰盒街道/城市批量生成不同风格的镜头
- 让编码 agent 代为完成搭建、渲染与生成全流程

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Block out a scene in Blender with gray boxes, paint one frame in the look you want, and LTX Layout to Render
> L6: Your agent (Claude Code, Codex or another) runs all of it from this repo: it builds the blockout, renders it,
> L51: 4. **LTX Layout to Render.** LTX-2.5 with the Layout to Render IC-LoRA follows the gray video for shape and

## 星数曲线

```mermaid
xychart-beta
    title "amirmushichge/blender-ltx-layout-to-render 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 33
    line [17, 30, 32, 32]
```

2026-12-30 17 → 2027-01-02 32（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `79ad74d6507e` · [字段定义](../../DATASET.md)*
