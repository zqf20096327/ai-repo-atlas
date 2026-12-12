# HumanjavaEnterprises/comfyui-lsdub

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-22 · [GitHub](https://github.com/HumanjavaEnterprises/comfyui-lsdub) · [官网](https://lsdub.vidbnch.app) · 个人维护

**音乐视频口型同步的 ComfyUI 自定义节点包**

以 ComfyUI 自定义节点形式提供的开源权重口型同步工具：不重新生成整段视频，而是将歌手真实的唇、齿、舌形变对齐到新歌词，其余画面保持原样。内部分为 VIDEO（镜头切分与角色识别、逐镜头标注是否可配音）、AUDIO（人声分离、逐词对齐）、MOUTH（构建 13 个口型组成的 lip kit 并执行配音）、QA（逐镜头同步打分与修复清单）四条处理线，提供 4 个示例工作流，其中演示工作流可在 CPU 上运行，生成类工作流需 GPU 或 Comfy Cloud。面向制作音乐视频、需要让角色演唱指定歌曲的创作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅重绘嘴部：形变歌手真实唇齿舌而非生成新帧，并逐镜头输出 PASS/REVIEW/FAIL 同步评分
- 构建歌手 13 个口型的 lip kit（mouth LoRA）并支持多种口型叠加配方
- 提供 4 个内置工作流，工作流 2 仅用捆绑 lip kit 即可在 CPU 上运行
- 生成槽位可选本地 GPU 或 Comfy Cloud 后端，配音与 QA 始终本地运行

## 适用场景

- 让已生成的音乐视频演员口型对上我自己的歌
- 先用 Triage/工作流 3 预估哪些镜头能配音再投入生成
- 为角色图加歌生成演唱表演视频（工作流 4）
- 对已完成的配音镜头跑同步 QA 并按修复清单重跑指定镜头

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Lip-sync for music videos.** LSDub re-animates the singers' mouths in a finished video so they sing *your* song,
> L33: - **VIDEO** finds the cuts, names who sings in each shot, and labels every shot DUB, DUB-MEDIUM or NO, with the rea
> L35: - **MOUTH** builds a kit of the singer's 13 mouth shapes, then dubs the close-ups and mediums. The rest stays untou
> L36: - **QA** grades every shot, measures the sync, and hands you a fix-it list.

## 星数曲线

```mermaid
xychart-beta
    title "HumanjavaEnterprises/comfyui-lsdub 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `67d16326774f` · [字段定义](../../DATASET.md)*
