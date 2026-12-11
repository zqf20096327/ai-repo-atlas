# Students-of-Local/smoothstone

⭐ 88 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/Students-of-Local/smoothstone) · 个人维护

**让本地小模型生成可打印 3D 零件的技能与 CLI**

smoothstone 由技能（skill）与命令行工具 stone 组成：小模型不直接写 OpenSCAD 几何代码，而是从预置配方中挑选并按请求或图片填写尺寸，stone 负责调用 OpenSCAD 构建、按切片器口径检查 STL（水密、壁厚、悬垂角等），并把每步状态写盘，使模型上下文被压缩后仍可通过 stone status 继续任务。按模型规模分 S/M/L 三档卡片。人物手办流程在 Apple silicon Mac 上串联 LFM3-VL-2B、FLUX.2 klein 4B 与 Hunyuan3D-2mini。安装需 uv、OpenSCAD 与 potrace。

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

- 配方驱动：模型只选配方填尺寸，不写几何代码
- 构建后按切片器口径检查 STL 并给出修改命令
- 支持图片描边、带参照物测距与多色 3MF 上色
- 每条消息以 NEXT 行标记下一步，支持上下文压缩后恢复

## 适用场景

- 用本地小模型从一句话生成可打印零件
- 从宠物照片生成钥匙扣等描边类物件
- 生成带分色上色的人偶并导出 3MF

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: I wanted a small model running on my own computer to make 3D printable parts that actually look good, so I tested LF
> L119: The skill is the `skill` folder. Link it where your agent looks for skills:
> L127: For a local model on llama.cpp, give it one tool named `stone` that runs a stone command line, and put `skill/tier

## 星数曲线

```mermaid
xychart-beta
    title "Students-of-Local/smoothstone 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 81 --> 89
    line [82, 83, 84, 85, 88, 88]
```

2026-11-26 82 → 2026-12-11 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `99481ac0f2ce` · [字段定义](../../DATASET.md)*
