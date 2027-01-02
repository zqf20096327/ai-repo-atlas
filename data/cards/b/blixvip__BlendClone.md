# blixvip/BlendClone

⭐ 65 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/blixvip/BlendClone) · [官网](https://discord.gg/grokbot) · 组织维护

**把参考视频重建为可编辑 Blender 工程的本地工具**

本地 FastAPI 应用：导入视频片段（链接或本地文件），由规划模型分析帧并输出带校验的场景 JSON，再由仓库自有编译器转为 Blender 原生对象、关键帧与灯光；提供参考/重制同步对比与逐帧保真度评分（SSIM、ΔE、光流、时序），支持自然语言修正并导出可编辑 .blend 与对比视频。模型只产出数据不执行代码；官方声明为实验性重建工具，不恢复原始工程文件，复杂场景未达逐帧保真。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只输出经 Pydantic 校验的场景 JSON，模型生成的 Python 一律不执行
- 逐帧保真度评分（最差块 SSIM、ΔE、光流、时序滞后）与可校准门槛
- 导出可编辑 .blend、重制 MP4 与含独立编译器的项目 ZIP
- 168 个 pytest 契约/API/流水线测试

## 适用场景

- 把参考视频重建为可在 Blender 中继续编辑的场景
- 对照参考与重制渲染逐帧查看差距
- 本地运行带安全边界的 AI 场景分析流水线

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Turn a reference video into an editable Blender project.**
> L28: |**Analyse**|Samples timestamped frames (extra samples around big visual changes) and asks the planner model for ge
> L79: - **Planner**: the official Codex CLI with your ChatGPT login (`BLENDREMAKE_MODEL`, default `gpt-6-astra`). No API 

## 星数曲线

```mermaid
xychart-beta
    title "blixvip/BlendClone 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-12-31", "2027-01-02"]
    y-axis "stars" 64 --> 67
    line [65, 66, 65, 65]
```

2026-11-13 65 → 2027-01-02 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `db90c64dc490` · [字段定义](../../DATASET.md)*
