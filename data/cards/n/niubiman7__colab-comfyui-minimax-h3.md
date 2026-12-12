# niubiman7/colab-comfyui-minimax-h3

⭐ 3 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/niubiman7/colab-comfyui-minimax-h3) · 个人维护 · 中文 README

**给 AI 编程智能体用的 Colab 云端 2K 音视频制片技能**

以 Agent Skill 形式分发的制片流水线：通过 colab-mcp 操控 Google Colab 云端 GPU，部署 ComfyUI 与 MiniMax-H3 模型及 realesr-general-x4v3 2K 超分引擎，支持本地零 GPU 参考视频拆解、分层导演记忆库、声明式 shots.json 批跑与鉴权 gradio 文件桥回传。安装方式为克隆仓库到智能体技能目录并配置 mcp_config.json，前置依赖 git、uv 与已登录的 Chrome。附 L4/A100/T4 GPU 选型矩阵与额度消耗说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 0 GPU 参考视频拆解脚本（OpenCV + ffmpeg，输出运动曲线与关键帧条）
- 声明式 shots.json 云端批跑与 --only 单镜精准重拍
- gradio.live + FastAPI 鉴权文件桥，X-Bridge-Token 校验与 WORK_ROOT 路径沙箱
- 支持 Antigravity / Claude Code / Cursor / Codex / Gemini CLI 五类技能目录

## 适用场景

- 让编程智能体操控 Colab GPU 批量生成 2K 短剧分镜视频
- 用参考视频拆解规律沉淀到记忆库供后续拍片复用
- 低额度环境下压缩大模型交互轮次完成整集制片

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # Colab + ComfyUI + MiniMax-H3 自动化 AI 视频制片技能 (`colab-comfyui-minimax-h3`)
> L9: > **一句话简介**：面向 **AI 编程智能体（Agent Skills）** 与云端 GPU 的全题材低额度 2K 音视频制片流水线：内置**本地 0 GPU 参考视频量化拆解引擎 + 分层外挂导演技法记忆库**（同步赋能 M
> L27: - **低额度云端批跑引擎（v1.1+）**：通过声明式 `shots.json` + scripts/batch_produce.py 在云端后台无人值守跑完全集分镜、自动抽连戏帧并拼成 1 张清晰总览质检图（默认 `<= 70

## 星数曲线

```mermaid
xychart-beta
    title "niubiman7/colab-comfyui-minimax-h3 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `26290ee10e61` · [字段定义](../../DATASET.md)*
