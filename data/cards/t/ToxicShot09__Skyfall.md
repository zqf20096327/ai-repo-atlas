# ToxicShot09/Skyfall

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ToxicShot09/Skyfall) · [官网](https://skyfall-silk.vercel.app) · 个人维护

**本地运行的桌面 AI 代理：听/看屏幕并替你点击输入**

面向个人用户的屏幕操作代理应用：用户说或输入任务，应用读取屏幕后代替点击与打字直至完成。模型在本地设备运行（Mac/Windows/Linux），无账号、无 API key，屏幕画面不外发。默认用 Qwen3.5 4B（Mac 用 MLX 4-bit，其他平台 GGUF），语音转文字用 Parakeet TDT 0.6B，Windows/Linux 平台由安装脚本下载 llama.cpp。限制：README 自述处于早期，跨多页的长任务常失败，约每步 4 秒；危险操作前需确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地模型执行点击与输入，屏幕画面不外发
- 语音输入在本地转写为文字
- 危险步骤（发送/删除/购买类）先征求确认，回避密码管理器
- 简单命令（滚动、切标签页）不经模型直接执行

## 适用场景

- 让 AI 替我回复邮件等日常屏幕操作
- 不希望屏幕内容上传到云端的场景
- 语音口述任务让电脑自动执行

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5: Say or type a task. Skyfall looks at your screen, then clicks and types until it is done. The model runs on your own
> L104: |Computer use, the default|Qwen3.5 4B by Alibaba, MLX 4-bit build on a Mac, GGUF 4-bit build elsewhere|Apache-2.0|

## 星数曲线

```mermaid
xychart-beta
    title "ToxicShot09/Skyfall 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 9
    line [3, 4, 6, 7, 8, 8]
```

2026-12-18 3 → 2026-12-30 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c92e803b0dbf` · [字段定义](../../DATASET.md)*
