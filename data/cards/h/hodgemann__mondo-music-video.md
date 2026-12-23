# hodgemann/mondo-music-video

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/hodgemann/mondo-music-video) · 组织维护

**把歌曲渲染成音乐视频的分镜与组装工作室**

读取上传的歌曲，检测节拍、下拍、能量与段落，由种子规划器生成蒙太奇段落与镜头时序；LLM 写手据导演指示撰写视觉提示词，Laya 逐段审核后交渲染器出片，最后按精确帧裁剪拼接并还原原曲音频。渲染支持本地模型或托管 API（用户自备 key），一次仅运行一个生产任务，含取消、日志与中断恢复；提供 CLI 引导的 Agent 安装访谈、MCP 工具与 OAP/OPP 协议。模型权重与第三方商业软件不随包分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节拍感知的四套蒙太奇语法（按段落能量选择视觉结构）
- OAP/OPP 协议实现参考图一致的角色与道具，含签名导入审核
- 分层创作控制：自定义视觉词表、Strict Director 模式、Laya 与语义导演评审、prompts-only 工作流
- 像素级出片检查：静帧/边框回写、本地渲染免费重投，付费渲染不自动重投

## 适用场景

- 把自己的歌曲做成带节拍剪辑的音乐视频
- 用参考图角色生成会跳舞、演奏乐器的演员画面
- 只生成并手工打磨提示词，再决定是否付费渲染
- 在 RunPod GPU 实例上部署并验证首条视频

## 场景标签

`提示工程` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L52: Turn your song into a complete music video. Mondo listens to the track, detects
> L55: shots. An LLM writer develops the visuals from your direction, style and cast;
> L75: Use local models or supported API providers. One production runs at a time,

## 星数曲线

```mermaid
xychart-beta
    title "hodgemann/mondo-music-video 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 19 --> 24
    line [20, 21, 20, 21, 22, 23, 23]
```

2026-11-24 20 → 2026-12-23 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1dd88397d35d` · [字段定义](../../DATASET.md)*
