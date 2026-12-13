# ribbiteer/irisecho

⭐ 10 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/ribbiteer/irisecho) · 个人维护

**消费级 GPU 上的本地多媒体生成桌面应用：图/视频/语音/音乐/音效**

一个 Windows/Debian 桌面应用，用开源模型在本机显卡上生成与编辑图像、视频、3D 模型、语音（含克隆）、音乐和音效；首次选用模型时下载，GPU 上同一时间只保留一个模型。提供手机浏览器访问（本机 HTTP 服务+二维码配对）与 CLI/API（--json 输出、AGENTS.md 指南），供编码代理调用生成能力。标注各内置模型的开源/非商用/研究等许可并引导确认。Windows 提供 exe 安装包，需 NVIDIA RTX 20 系以上显卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖图像、编辑、放大、视频、3D、语音、克隆、音乐、音效九类工作台
- 本地 Qwen3-VL 小模型改写/生成提示词的 Improve 功能
- 手机经二维码配对在浏览器中操作本机 GPU
- CLI 与 API 供编码代理（Claude Code/Codex）调用，附带 AGENTS.md 指南

## 适用场景

- 在自己的显卡上本地生成游戏素材图与音效
- 为脚本批量生成旁白与配乐
- 让编码代理通过 CLI 产出美术、配音和音乐资产

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: IrisEcho is one desktop app for making images, edits, video, voices, music,
> L12: model on the GPU at a time, so one consumer card runs all of it. Nothing leaves
> L163: irisecho image "a brass compass, game inventory icon, centered, flat background" --count 4 --json --out assets/ico

## 星数曲线

```mermaid
xychart-beta
    title "ribbiteer/irisecho 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-11-11", "2026-12-12", "2026-12-13"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 10]
```

2026-10-18 8 → 2026-12-13 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e0cfd7854a4f` · [字段定义](../../DATASET.md)*
