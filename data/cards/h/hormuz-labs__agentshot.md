# hormuz-labs/agentshot

⭐ 58 · TypeScript · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/hormuz-labs/agentshot) · [官网](https://agentshot.si) · 组织维护

**对话式 AI 视频编辑器：说需求即在本地剪辑出对比版本**

本地优先的桌面/手机视频编辑工具，用户以导演给剪辑师提意见的方式下达指令（文字或框选画面），由 Agent 生成每次修改的前后对比版本供保留或退回。工作流程为：先用 whisper.cpp 转录、sherpa-onnx 说话人分离、YuNet/YOLOX 检测面部与物体、aubio 提取节拍，将视频转为模型可读的测量数据；语言模型读取这些数据后写编辑时间线，AgentShot 只重渲染变化部分。剪辑历史以项目内 git 仓库保存，可导出 FCPXML/Premiere XML/OpenTimelineIO。模型调用需用户自备 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音/画面/节拍本地测量后交由用户自选的 Claude、Gemini、GPT 或兼容端点决策
- whisper.cpp 内置转录并用 DTW 重对齐词级时间戳，剪辑落在词间静音处
- 只重编码变化帧的增量渲染，剪辑历史以内置 isomorphic-git 保存
- 可从 Claude Code/Codex 接管编辑，并提供 MCP server 与 macOS/Linux 启动器

## 适用场景

- 给口播视频去掉语气词、停顿和废镜头
- 从长视频自动裁出跟随说话人的竖屏 Shorts 并加逐词字幕
- 描述需求生成产品演示视频并在自己的 Chrome 中录制
- 在手机上远程给电脑端的剪辑项目下指令

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L88: A language model can't watch video. So before it decides anything, AgentShot turns your film into things a model ca
> L104: 3. **It thinks, with your model.** Claude, Gemini, GPT or any OpenAI- or Anthropic-compatible endpoint, picked per
> L27: Editing video is thousands of small decisions made with a mouse. AgentShot keeps the decisions and drops the mouse 

## 星数曲线

```mermaid
xychart-beta
    title "hormuz-labs/agentshot 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 20 --> 61
    line [23, 24, 25, 26, 27, 32, 34, 36, 38, 42, 50, 54, 57, 58, 58]
```

2026-11-28 23 → 2026-12-27 58（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b489c0d965a7` · [字段定义](../../DATASET.md)*
