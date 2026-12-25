# anstapnever/dynamo

⭐ 5 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/anstapnever/dynamo) · 个人维护

**用代码逐帧绘制的 50 秒动画短片及复现管线**

DYNAMO 是一部 50 秒、1,193 帧逐帧生成的绘画风格动画短片，作者声明不使用图像/视频模型或素材。帧生成管线为：Blender (Python, EEVEE) 渲染角色为透明层，headless Chrome 中的 three.js 与 numpy 生成环境与特效，Python (numpy/OpenCV) 合成，paint.py 做各向异性 Kuwahara 笔触绘画化处理，assemble.py 用 ffmpeg 组装。制作过程记录为在 Claude Code 中以一个导演会话加六个并行 agent 部门按 CONTRACT.md 帧契约分工。仓库可复现渲染，音乐与动画分镜帧不含在内，代码为 MIT 许可，项目声明非商业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,193 帧全部由代码生成，声明不用图像/视频模型与素材
- 五阶段管线：Blender 渲染、three.js/numpy 环境、Python 合成、Kuwahara 绘画化、ffmpeg 组装
- Claude Code 中一个导演会话加六个并行 agent 部门按共享帧契约分工
- 剪辑节奏与音乐对拍，含明度反转等复现的剪辑手法

## 适用场景

- 复现或改造这部短片的逐帧渲染管线
- 借鉴代码生成动画帧的制作流程
- 参考多 agent 分工的帧契约制作方式

## 场景标签

 · 领域:动画/创意编程

## 证据(README 行号)

> L3: DYNAMO is a 50-second painted short about Professor Dynamo, made frame by frame from scratch. Every one of its 1,193
> L23: Every frame goes through the same chain:
> L59: One director session and six parallel agent departments in Claude Code worked from a shared frame contract (CONTRAC

## 星数曲线

```mermaid
xychart-beta
    title "anstapnever/dynamo 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-24 5 → 2026-12-25 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c49bb4b4c30f` · [字段定义](../../DATASET.md)*
