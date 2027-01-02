# lonecatone23/ComfyUI_LC_Vision_nodes

⭐ 25 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC_Vision_nodes) · 个人维护

**为 ComfyUI 提供本地 Qwen-VL 视觉节点与工作流助手**

一套 ComfyUI 自定义节点包（9 个节点加 Vision Assistant 侧边栏）：Loader 节点加载 Qwen-VL GGUF 模型与 mmproj，模型常驻显存，支持单次多参考图、自动补下载缺失 mmproj、按 commit 锁定并校验 sha256；内置对上游解码崩溃的自恢复。依赖 JamePeng fork 的 llama-cpp-python 视觉版（PyPI 版无法加载 Qwen3-VL），NVIDIA 上由 install.py 自动选 wheel，非 NVIDIA 后端需自行编译。作者注明仅在 NVIDIA 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 Qwen3-VL/Qwen3.5 GGUF 模型做图像描述与提示词增强
- Loader 提供模型自动下载（含 abliterated 版本）与 mmproj 缺失自动补齐
- 针对复用模型的状态 bug 与 Fatal Decode Error 自行处理
- Vision Assistant 侧边栏修复工作流、找缺失模型与节点、带导览讲解工作流

## 适用场景

- 在 ComfyUI 工作流里用本地视觉语言模型生成图像描述
- 扩展提示词或引用多张参考图
- 让助手查找缺失的模型与自定义节点、讲解陌生工作流
- 离线私有环境下运行视觉 LLM

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: - **Version:** 1.6.61 · **9 nodes** + the **Vision Assistant** sidebar
> L19: LC Vision runs on the **vision build of `llama-cpp-python`** from the JamePeng fork. The one on PyPI can't load Qwe
> L121: - **Model discovery:** scans every path registered under the `LLM` folder key (`models/LLM/GGUF` by default), pair

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC_Vision_nodes 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-26 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1ade0bf2fcfa` · [字段定义](../../DATASET.md)*
