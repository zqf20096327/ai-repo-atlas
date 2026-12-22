# neel542/glide

⭐ 3 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/neel542/glide) · 个人维护

**Mac 本地模型驱动的语音/文字电脑操作代理，替代 Skydive**

一款 macOS 应用：按 Alt+7 唤出语音或文字输入，模型规划后由 Glide 读取屏幕文本并代替用户点击、打字、滚动、开关标签页，结果写在屏幕顶部。日常请求由 LM Studio 中本地加载的 MLX 模型规划，屏幕内容不出本机；也可按已有计划接 Claude（经 Claude Code 命令或 API key）或 ChatGPT（经 Codex 命令）。提供内存分档模型配置表、安全开关、Activity 记录，及 Windows 版（仅打字输入）。未过 Apple 公证，需手动清除隔离标记；作者声明为早期构建，仅在一台 Mac 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 MLX 模型（Holo-3.1 / Qwen4）经 LM Studio 规划请求，This Mac only 模式下数据不出机
- 可选接入 Claude（Claude Code 命令 / API key）与 ChatGPT（Codex 命令）处理较难任务
- 一次演示过的手工任务可保存并在无模型情况下重复执行
- 代码级安全规则开关，view-only/blocked 应用内容不外发

## 适用场景

- 用一句话让电脑打开应用、并排排布窗口、切换标签页
- 不便动手时用语音口述要输入的文本（不自动发送）
- 离线环境下让本地模型完成日常电脑操作
- 把 Glide 作为工具集嵌入 Claude Code 等 AI 应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Say or type what you want done. Glide clicks and types it for you, with a model that runs on your own Mac.
> L30: Glide is a Mac app that works your computer for you. Press Alt+7 (Option+7) in any app and say what you want, or ty
> L34: - **It runs on your Mac.** Everyday requests are planned by a model in LM Studio on your own Mac. Your screen stays

## 星数曲线

```mermaid
xychart-beta
    title "neel542/glide 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cd70a4c5a8a9` · [字段定义](../../DATASET.md)*
