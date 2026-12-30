# httpspikuchu/technical-director-skill

⭐ 3 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/httpspikuchu/technical-director-skill) · 个人维护

**给 Claude/ChatGPT 用的技能包：逐步解决创意软件技术问题并讲解原理**

一个遵循 Agent Skills 标准的提示词技能包，把 Claude 或 ChatGPT 变成创意软件领域的技术指导：面向摄影师、剪辑师、调色师、3D/VFX 美术、游戏开发者等，解决导出、渲染、报错、设置类问题，给出带具体参数的操作步骤并解释每步原理；能校验软件版本与菜单是否存在于官方文档，在支持代码执行时检查用户上传的文件（编码、帧率、LUFS、PDF 出血、3D 打印水密性等），覆盖摄影、视频、音频、3D、平面、游戏开发等约 22 个领域及 Blender、Houdini、DaVinci Resolve、Unity 等软件。需在 Claude 设置中开启代码执行与文件创建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分步解决方案附每步原理解释，按最少破坏性顺序修复并先备份
- 对照官方文档核验菜单/设置/规格，并翻译旧教程到用户当前版本
- 支持代码执行时可检查真实文件：编解码器、帧率、LUFS、PDF 字体、3D 打印水密性
- 兼容 Agent Skills 标准，可加载到 Claude、Claude Code、ChatGPT 及其他支持该标准的工具

## 适用场景

- Blender 导出 STL 在切片软件里尺寸不对，想知道原因和正确导出设置
- 渲染出现噪点、剪辑素材离线等报错时获得分步排查
- 送印 PDF、投节展短片、播客响度等交付前检查清单
- 把旧版软件教程翻译成自己版本的菜单操作

## 场景标签

 · 领域:创意工具/AI 技能包

## 证据(README 行号)

> L3: **An AI technical director for Claude and ChatGPT that solves the technical problems in your creative software, step
> L78: ### Claude (claude.ai and desktop app)
> L89: ChatGPT supports the same Agent Skills format. See OpenAI's skills documentation to add the `technical-director/` f

## 星数曲线

```mermaid
xychart-beta
    title "httpspikuchu/technical-director-skill 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1c6683252d85` · [字段定义](../../DATASET.md)*
