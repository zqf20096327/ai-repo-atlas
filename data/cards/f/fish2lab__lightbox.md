# fish2lab/lightbox

⭐ 8 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fish2lab/lightbox) · 个人维护 · 中文 README

**把照片文件夹渲染成灯箱胶片风格 4K 视频的 CLI 工具**

开源命令行工具，将照片文件夹渲染为置于摄影师灯箱上的 4K 视频，支持 35mm、中画幅、4x5 页片、彩色负片（自动去橙色色罩并反相）与装框幻灯片等呈现形式，由虚拟轨上相机拍摄。内置 look/sheet/render/grid/reel/invert 等子命令，plan.json 每个字段均有默认值。设计为由 Claude Code 或 Codex 等 agent 驱动：程序负责测量（EXIF、人脸、锐度、节拍），agent 负责选片与排序编辑；无 GUI、无时间线、本地渲染不上传。macOS Apple silicon 上开发测试，Windows/Linux 安装器已包含但未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 照片渲染为灯箱上的 35mm/中画幅/4x5 胶片视频，负片自动去色罩反相
- CLI 提供 look/sheet/render/invert 等子命令，plan.json 全字段有默认值
- 设计为由 Claude Code/Codex agent 驱动：程序测量、agent 编辑排序
- GPU 帧直通硬件编码器，无可用 GPU 时回退 CPU；输出 H.264 mp4 至 4K

## 适用场景

- 把旅行照片做成胶片灯箱风格的短片
- 批量将扫描的彩色负片转正片
- 通过 agent 一句话把文件夹照片剪成带配乐的视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Lightbox is an open-source command-line tool that turns a folder of photographs into a finished 4K video, staged on 
> L17: Without an agent:
> L68: - **The agent** looks: story and order, which pictures belong together, where the eye should go. It edits one small

## 星数曲线

```mermaid
xychart-beta
    title "fish2lab/lightbox 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 9
    line [4, 5, 6, 7, 8, 8]
```

2026-12-26 4 → 2027-01-02 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `04e580eb7898` · [字段定义](../../DATASET.md)*
