# See-Sol-Lab/Picxel

⭐ 54 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/See-Sol-Lab/Picxel) · 组织维护 · 中文 README

**把参考图转成像素风游戏素材的 Codex 技能，面向独立游戏开发者**

Picxel 是一个以 Codex 技能（SKILL.md）形式分发的工作流：GPT 读取参考图并主导重绘，本地算法再将结果转换为精确的像素网格，输出带透明通道的 32/64/128 像素 PNG（每种最多 16 色）。支持单图预览或一次最多 20 张的批量处理，面板提供英文与中文界面。需要已具备图像生成工具的 Codex 会话，使用该会话的额度，无需单独 API key；本地面板可在浏览器打开或嵌入 Codex 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPT 重绘 + 本地调色板/像素网格算法的两段式管线（Oklab 色差比较、网格单元投票）
- 输出 32×32/64×64/128×128 透明 PNG，单批最多 20 张
- 无需单独 API key，复用 Codex 会话的图像生成工具与额度
- 提供可选的 ComfyUI 导入/导出节点

## 适用场景

- 把照片或概念参考图批量转成独立游戏的像素精灵
- 在 Codex 对话旁用本地面板跟进素材生成进度
- 生成后手动微调，再继续批量导出后续素材

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: Picxel helps indie game developers redraw references as recognizable game assets. GPT interprets the subject and di
> L47: You need a **Codex session with image-generation tools** and Python 3.10+. Picxel uses that session's tools and quo

## 星数曲线

```mermaid
xychart-beta
    title "See-Sol-Lab/Picxel 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 46 --> 55
    line [47, 48, 49, 50, 51, 54, 54]
```

2026-11-27 47 → 2026-12-26 54（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c2ab8bf28623` · [字段定义](../../DATASET.md)*
