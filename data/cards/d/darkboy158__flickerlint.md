# darkboy158/flickerlint

⭐ 3 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/darkboy158/flickerlint) · [官网](https://youtu.be/dvqG8lzDKNE) · 个人维护

**检查 AI 生成视频的闪烁、卡帧、漂移与拼接问题并出示帧证据**

命令行/Python 库/ComfyUI 节点/MCP 服务器四形态的视频质检工具，检测运动画面中才可见的缺陷：闪烁、卡帧、亮度/色彩漂移、剪辑拼接与循环不连贯。先做运动估计与镜头切换识别，再在去运动后的小块瓦片上测量残差，输出 PASS/FAIL/REVIEW 三级判定与带证据帧的 HTML 报告。纯本地运行，无显卡、无 AI 模型、无网络依赖；README 详述已知漏检与误报场景，明确声明不能替代人工审看。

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

- check/join/loop 三类检查，输出 PASS/FAIL/REVIEW 判定与 HTML 证据帧报告
- 先做运动估计与切点识别，避免把镜头切换/淡入淡出误判为故障
- ComfyUI 节点与 MCP 服务器（check_clip/show_finding/compare_join 三工具）
- bench/ 目录内置 125 段合成基准与 holdout 复现命令

## 适用场景

- 批量筛查 AI 生成视频中的闪烁与卡帧
- 检查两段视频拼接处的连续性是否成立
- 在 CI 中对生成视频做自动质检门禁
- 在 ComfyUI 工作流中直连模型帧做即时检查

## 场景标签

 · 领域:视频生成质量检测工具

## 证据(README 行号)

> L3: flickerlint checks AI-generated video for faults you only see in motion: flicker, stuck frames, slow brightness or c
> L7: It runs on your computer and needs no graphics card, no AI model and no internet connection. Use it from the command

## 星数曲线

```mermaid
xychart-beta
    title "darkboy158/flickerlint 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `55d273f14db8` · [字段定义](../../DATASET.md)*
