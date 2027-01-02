# official-imvoiid/ComfyUI-H3-LongVideo

⭐ 9 · Python · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/official-imvoiid/ComfyUI-H3-LongVideo) · 个人维护

**ComfyUI 节点：分段渲染拼接生成最长 1 分钟的 MiniMax H3 视频**

一个 ComfyUI 自定义节点，通过将长视频拆为 2-15 秒的分段逐一渲染、逐段保存再拼接的方式生成最长 1 分钟的 MiniMax H3 视频。支持 0-9 张参考图、0-3 个参考视频、0-3 个参考音频或纯文本输入，可选首尾帧，支持横/竖/方/自定义尺寸。运行中断后已完成分段可复用以续跑，输出分段 mp4 与完整拼接文件及续跑状态文件。依赖较新的 ComfyUI 及 MiniMax H3 相关模型文件（HuggingFace 提供下载），节点本身无需额外 pip 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分段渲染+自动拼接实现任意长度（2-15 秒/段）长视频
- 支持 Ref2Video（图/视频/音频参考）与文本输入，可选首尾帧
- 中断后复用已完成分段续跑（state.json/.last.pt）
- 提供 safetensors 与 GGUF 两套示例工作流

## 适用场景

- 在 ComfyUI 中用参考图/视频/音频生成超过模型单次时长的视频
- 需要竖屏/横屏/方形等自定义尺寸的长视频生成
- 长时间渲染任务中断后续跑而不浪费已生成分段

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: One ComfyUI node that makes long MiniMax H3 videos by rendering short parts, saving each, and joining them.
> L12: - A recent ComfyUI with the MiniMax H3 nodes (`MiniMaxH3ReferenceToVideo`, `MiniMaxH3AddGuide`)

## 星数曲线

```mermaid
xychart-beta
    title "official-imvoiid/ComfyUI-H3-LongVideo 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 11
    line [5, 6, 7, 8, 10, 9, 9]
```

2026-12-10 5 → 2027-01-02 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `df62e4b7399b` · [字段定义](../../DATASET.md)*
