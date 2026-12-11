# igorls/comfyui-h3-editor

⭐ 129 · Python · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/igorls/comfyui-h3-editor) · [官网](https://igorls.github.io/comfyui-h3-editor/) · 个人维护

**ComfyUI 内的 MiniMax H3 时间线视频剪辑编辑器**

运行在 ComfyUI 内的自定义节点包，为 MiniMax H3 视频生成提供时间线编辑器：用户写分镜文本，由本机 GPU 渲染视频片段，支持角色一致性（@Name 引用带图片与语音的成员）、片段延长/桥接/合并、剪辑分割变速转场、音乐与旁白混音导出。内置多个 H3 系模型选择，可挂 LoRA 与加速节点，也支持语言模型代写分镜（OpenAI 兼容端点/Anthropic/Gemini/Ollama）。通过 Comfy Registry 或 git clone 安装，首套模型约 54 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写分镜即生成：编辑器自动构建并排队 ComfyUI 图，边采样边预览
- 角色一致性：成员最多 8 张参考图，@Name 或拖入文本引用
- 无可见切点的片段延长/桥接，从真实帧与声音延续
- 全部功能以 HTTP 调用暴露，附 agent skill 供 agent 生成视频

## 适用场景

- 在 ComfyUI 里写分镜并用自己的 GPU 渲染短片
- 保持角色与场景一致地生成多镜头成片
- 让 agent 通过 HTTP 接口自动产出视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A timeline video editor for MiniMax H3, inside ComfyUI. Write your shots,
> L53: - **Let an agent make the video.** Everything the editor does is an HTTP call,
> L69: You need a recent ComfyUI with its built-in MiniMax H3 support: 0.43 or newer.

## 星数曲线

```mermaid
xychart-beta
    title "igorls/comfyui-h3-editor 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 27 --> 139
    line [36, 40, 42, 50, 89, 97, 103, 106, 110, 111, 115, 116, 120, 122, 123, 124, 127, 128, 129, 130, 129, 129]
```

2026-11-12 36 → 2026-12-11 129（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e4b8c8e03458` · [字段定义](../../DATASET.md)*
