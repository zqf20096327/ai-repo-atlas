# wonseokjung/connect-ai-blender

⭐ 4 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wonseokjung/connect-ai-blender) · [官网](https://wonseokjung.github.io/connect-ai-blender/) · 组织维护

**AI agent 从一句话生成 Blender 渲染视频的工具包**

该仓库提供一套围绕 Blender 的 agent 工具包：根据一句话先检索基础素材（内置示例、122 个经许可核查的社区作品或 GitHub 搜索结果），以 60 个场景配方生成 shot.json 描述文件，通过 blender -b 后台渲染或经 MCP 连接已打开的 Blender，输出 16:9 与 9:16 的 H.264 视频，并对渲染结果做逐帧检查和作者署名。面向内容创作者与 AI 教育场景，提供 npx 与源码两种运行方式。依赖用户自行安装的 Blender 与 Node.js；无 ffmpeg 时仅输出 PNG 帧。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个配方（灯光、相机、材质、几何节点、物理等）统一为 shot.json 格式
- 122 个社区作品的许可核查目录，按 adapt/install/assets/inspired 四类分道，含 117 条排除记录
- 逐帧自检与来源署名机制
- find 命令将句子（含韩语）转为 Blender 词汇并排序示例、库与 GitHub 仓库

## 适用场景

- 为频道或店铺一句话生成 3D 片头与产品展示视频
- 在现有实拍视频中合成 3D 物体（camera match）
- 借助 coding agent（Claude Code 等）驱动 Blender 生成场景
- 查找并按许可分类获取可复用的 Blender 代码与素材

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L6: **Say one sentence, get a finished Blender video.** The AI Blender Agent starts from the best base it can find for t
> L33: Like mixed martial arts took the best moves of every style and made them work together, this kit does not invent a 
> L53: With a coding agent (Claude Code, Codex, Antigravity, Cursor, Gemini CLI): `npx github:wonseokjung/connect-ai-blend

## 星数曲线

```mermaid
xychart-beta
    title "wonseokjung/connect-ai-blender 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c0885d269a20` · [字段定义](../../DATASET.md)*
