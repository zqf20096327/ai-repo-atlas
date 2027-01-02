# blixvip/BlendClone

⭐ 65 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/blixvip/BlendClone) · [官网](https://discord.gg/grokbot) · 组织维护

**把参考视频转成可编辑 Blender 工程的本地工具**

本地 FastAPI 应用：导入 YouTube/Vimeo/X 链接或本地视频并截取片段，AI 规划器分析帧后输出场景 JSON，编译为原生 Blender 对象、关键帧与灯光；提供参考/重制同步对比与逐帧保真度评分（SSIM、ΔE、光流、时序），支持英文自然语言修正迭代，最终导出可编辑 .blend、MP4 与含独立编译器的项目 ZIP。模型只输出数据不执行代码；README 自述为实验性重建工具，不能恢复原始工程文件，渲染成功不保证接近匹配。目前仅测试 Windows，需 ChatGPT 账号登录 Codex CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- AI 规划器输出经验证的场景 JSON，编译为完全可编辑的 .blend
- 逐帧保真度评分与同步对比视图使差距可见
- 模型只产出数据，仓库拥有的 Python 才可执行；服务器仅绑定本机回环
- 169 项 pytest 测试与渲染/浏览器/导出自检脚本

## 适用场景

- 把一段参考视频重建成可在 Blender 中继续编辑的工程
- 对照原片逐帧检查重建结果的保真度
- 用自然语言对场景做修正并重新渲染对比

## 场景标签

 · 领域:3D/计算机视觉工具

## 证据(README 行号)

> L28: |**Analyse**|Samples timestamped frames (extra samples around big visual changes) and asks the planner model for ge
> L29: |**Compile**|Validated scene JSON → native Blender objects, keyframes, shape keys, cameras and lights. Model-writte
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b4916dfbe827` · [字段定义](../../DATASET.md)*
