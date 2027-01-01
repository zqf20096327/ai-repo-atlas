# AGS26/basalt-manager

⭐ 5 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/AGS26/basalt-manager) · 个人维护

**为 Basalt 本地 LLM 服务器提供桌面安装、模型下载与调参聊天**

非官方的 Basalt 本地推理服务器桌面管理器（Rust + egui，Windows/Linux）：一键安装 Basalt 并自动准备 Python/CUDA，从 Hugging Face 下载与显存匹配的模型，依据硬件自动推算或实测最优启动参数（drafter × KV cache 组合对比），并提供聊天窗口：支持思考控制、文档（图片/PDF/Office）、工作区文件夹内文件的读取与受控写入、Git 状态查看、上下文摘要续接与导出导入。内存占用约 35 MB，无管理员权限，全部文件置于单一文件夹，可自行更新与回退版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装 Basalt 并自动配置 Python/CUDA 与模型
- 按显存推荐可运行的模型并说明理由
- 实测各参数组合的生成速度（约 5 分钟可取消）
- 工作区聊天：模型可列/搜/读文件并写入，改动可撤销

## 适用场景

- 不想用命令行或浏览器在本机跑本地大模型
- 为 RTX 50 系显卡找到跑得动的模型和最快参数
- 让模型在指定文件夹里读写文件并对照差异

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: An unofficial, lightweight desktop app for the Basalt local inference server.
> L4: Install it, get a model that fits your computer, find its fastest settings and chat with it. No terminal, no browser
> L15: - **Installs Basalt from scratch.** It checks whether your computer can run it, suggests a model and leaves Basalt 
> L21: - **Finds good settings for you.** *Automatic settings* works them out from your hardware; *Test* measures them. Mo

## 星数曲线

```mermaid
xychart-beta
    title "AGS26/basalt-manager 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [4, 3, 4, 5, 5]
```

2026-12-21 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a1da48ca6e4b` · [字段定义](../../DATASET.md)*
