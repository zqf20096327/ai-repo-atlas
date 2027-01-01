# orailnoor/private-image-studio

⭐ 13 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/orailnoor/private-image-studio) · 个人维护

**本地网页应用：在自己电脑上运行 Ideogram 4.6 生成与编辑图像**

非官方社区项目，通过 ComfyUI 在本地运行 Ideogram 4.6 dev 图像模型，提供浏览器界面。支持文生图、笔刷遮罩局部编辑（遮罩外像素保持原样）与最多 3 张参考图合成，全部计算在本机完成。自带一键安装/启动/更新/卸载脚本，将 Python 与 ComfyUI 安装在自包含文件夹内；模型文件（约 16 GB）不含在内，需用户在 Hugging Face 接受许可后下载。提供 HTTP API、密码保护与队列管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文生图、笔刷遮罩编辑、最多 3 张参考图合成三种模式
- 自包含文件夹安装：Python 与 ComfyUI 装在项目目录内，删除文件夹即卸载
- 支持 Apple Silicon、NVIDIA GPU 与纯 CPU 三类硬件，自动检测并提示
- 安全机制：密码认证、同源检查、CSP、请求校验与队列限制

## 适用场景

- 在本地电脑上生成带文字的图像
- 用遮罩和指令对现有图片做局部修改
- 用参考图替换画面中的指定元素

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Run the **Ideogram 4.6 dev** image model on your own computer, with a clean browser UI.
> L4: Create images from text, edit them with a brush mask, and combine them with reference images. Nothing leaves your ma
> L66: |**Windows or Linux with an NVIDIA GPU (8 GB+ VRAM)**|Setup installs the CUDA build of PyTorch. Ran on Linux with a

## 星数曲线

```mermaid
xychart-beta
    title "orailnoor/private-image-studio 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 14
    line [4, 6, 7, 8, 10, 11, 12, 13, 13]
```

2026-12-16 4 → 2027-01-01 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ad876136239c` · [字段定义](../../DATASET.md)*
