# anstapnever/blackout

⭐ 10 · JavaScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/anstapnever/blackout) · 个人维护 · 中文 README

**用代码逐帧渲染的 79 秒动画短片及其 WebGL 渲染工程**

一个 79 秒（1,906 帧，1920×1080/24fps）动画短片项目：全片由 three.js (WebGL2) 代码渲染，经 cel 阴影、Kuwahara 背景、描边、泛光等多通道管线模拟赛璐璐动画风格，宣称不使用视频模型、图像模型或手绘帧。制作过程使用 Claude Code 中的 agent 团队按共享契约分工完成。仓库内含可在浏览器中拖动浏览的工作台、QA 检查工具（BVH 几何检查、镜头抖动/穿帮检测）、Python 配乐合成脚本与完整渲染命令；运行需 Node 18+、Chrome、ffmpeg 与 Python 3.11+。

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

- three.js WebGL2 多通道渲染管线模拟 cel 动画（阴影/上色/Kuwahara/描边/泛光）
- QA 工具链：BVH 几何检查、镜头抖动与穿帮检测
- 34 个镜头由共享地图与时间轴（layout.js/shots.js）保持连续
- 配乐由真实管弦乐 CC0 采样经 Python 代码混音生成

## 适用场景

- 在浏览器工作台中逐帧浏览这部短片
- 用仓库工具自行渲染全部 1,906 帧并合成成片
- 参考其代码化动画制作管线与 QA 流程

## 场景标签

 · 领域:动画/创意编程

## 证据(README 行号)

> L23: Made with Claude Fable 5.2 in Claude Code.
> L59: One director session and parallel agent teams in Claude Code, working from a shared contract
> L65: Requirements: Node 18+, Google Chrome (set `CHROME` if it is not in the default place), `ffmpeg` on `PATH`, and

## 星数曲线

```mermaid
xychart-beta
    title "anstapnever/blackout 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a6da8fcb370d` · [字段定义](../../DATASET.md)*
