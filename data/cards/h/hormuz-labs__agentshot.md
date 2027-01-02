# hormuz-labs/agentshot

⭐ 84 · TypeScript · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/hormuz-labs/agentshot) · [官网](https://agentshot.si) · 组织维护

**本地运行的对话式 AI 视频剪辑器，说出改动即可出前后对比**

开源 AI 视频编辑器：用户导入素材后用自然语言或框选画面下达指令，编辑在本地完成并逐条给出 Before/After 结果，原始素材不被改动，接受的版本保留在项目中。工作原理是先在本地测量素材（转写、说话人、镜头切点、人脸、节拍），模型读取测量数据生成剪辑时间线，时间线仍可手工修改。提供 Mac/Windows/Linux 桌面端，需在设置中配置 AI 模型（已有订阅、API key 或积分三种方式）；不能发布到 YouTube、不能生成镜头画面，手机端仍在测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言与框选画面两种下达编辑指令的方式，每条改动附 Before/After
- 转写、分析与渲染在本地完成，视频文件不离机，模型只收到笔记、转写、测量与帧
- 生成的剪辑是可手工修改的时间线（剪辑、标题、声音）
- 支持从 Claude Code 或 Codex 让 agent 编辑打开的项目，并提供 Claude Code 插件

## 适用场景

- 把口播视频里的语气词和停顿剪掉
- 从播客中挑出片段生成带字幕的竖屏 Short
- 按音乐节拍剪切旅行素材
- 用文字描述生成自己网页应用的操作演示

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L4:  Drop in your footage and say what should change.
> L76: A language model can't watch a video. So AgentShot measures your footage first, on your computer: every word and wh

## 星数曲线

```mermaid
xychart-beta
    title "hormuz-labs/agentshot 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 87
    line [25, 26, 27, 32, 34, 36, 38, 42, 50, 54, 57, 58, 59, 80, 82, 82]
```

2026-12-03 25 → 2027-01-02 82（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5201d8da939f` · [字段定义](../../DATASET.md)*
