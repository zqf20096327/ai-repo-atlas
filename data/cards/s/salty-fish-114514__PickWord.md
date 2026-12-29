# salty-fish-114514/PickWord

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/salty-fish-114514/PickWord) · [官网](https://github.com/salty-fish-114514/PickWord/releases/latest) · 个人维护 · 中文 README

**面向写作者的 Windows 本地写作软件：模型候选词由你选**

基于 Electron 的 Windows 本地写作软件，核心机制是「选择题」式写作：用户写正文，本地模型在光标处预测下一个 token 并展示多个候选，选择与否由作者决定。首次启动设置向导检测硬件并部署 llama-server 引擎与 .gguf 模型。功能涵盖文库管理、大纲/风格参考、章节管理、短句补全、纠错校验、双页模式与 TXT/MD/DOCX 导入。安装包不含模型与后端；Windows 10/11 x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 光标处展示本地模型的下一 token 多候选，支持键盘选择与概率随机取词
- 设置向导自动检测硬件并推荐 CPU/CUDA/HIP-ROCm/Vulkan 运行方式
- 支持正文、风格参考、大纲分离管理，可导入 TXT/MD/DOCX
- 候选请求全部发往本机 llama-server，不依赖在线服务

## 适用场景

- 在本地环境中用模型候选词辅助中文创作
- 管理长篇小说的章节、大纲、人物设定并分篇写作
- 不希望正文上传到在线服务的前提下获得补全建议

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: > 以「选择题」而不是「填空题」的方式写作：你写下正文，本地模型在光标处提供下一个 token 的候选；选哪个、改不改、什么时候继续写，始终由你决定。
> L113: 写作时，PickWord 请求本地模型预测光标后的下一个 token，并把多个候选展示在光标附近。你可以用键盘或鼠标选择，也可以完全忽略候选，继续自己写。
> L151: PickWord 使用独立的 `llama-server` 进程提供本地推理能力。向导会尝试根据检测到的硬件推荐 CPU、NVIDIA CUDA、AMD HIP/ROCm 或 Vulkan 等运行方式，并允许手动选择。

## 星数曲线

```mermaid
xychart-beta
    title "salty-fish-114514/PickWord 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-20", "2026-12-29"]
    y-axis "stars" 12 --> 17
    line [13, 14, 16, 16]
```

2026-11-30 13 → 2026-12-29 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2c7e51a91945` · [字段定义](../../DATASET.md)*
