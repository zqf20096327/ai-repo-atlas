# qrcode-ai-com/qrcode-barcode-scanner-comfyui

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/qrcode-ai-com/qrcode-barcode-scanner-comfyui) · [官网](https://qrcode-ai.com/en-US/qr-code-scanner/integrations/comfyui) · 组织维护

**ComfyUI 节点：本地批量读取图像中的二维码与条形码**

为 ComfyUI 提供的图像分析节点，放在生成或图像编辑流程之后，读取图像批次中的所有二维码与条形码，返回解码文本、逐图 JSON 报告、与预期文本的匹配结果及计数。扫描引擎以 PyPI wheel 形式在 ComfyUI 的 Python 进程内本地运行，图像不外发，扫描在 CPU 上执行。支持 fast/frame/full 三种扫描档位与每图时限参数；图像超过 10,000 像素边长或 6400 万像素则报错。仓库由脚本从引擎仓库自动生成并发布到 Comfy Registry。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 批量读取 QR、Data Matrix、EAN-13、Code 128 等多族编码格式
- expected_text 输入校验生成图像是否仍编码指定文本
- 引擎在 ComfyUI 进程内本地运行，图像不离开本机
- 三档扫描 profile（fast/frame/full）与 per-image 时间预算参数

## 适用场景

- 生成二维码图像后校验其仍能解码出原文本
- 在 ComfyUI 工作流中批量提取图像里的码内容
- 配合 QR/条码生成器做已知值的回归测试

## 场景标签

`图像生成` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L31: A ComfyUI node that reads every QR code and barcode in an image batch. Put it after a generation or an image edit t
> L108: - The scan runs on the CPU, in ComfyUI's process. The node fetches nothing and never opens what a

## 星数曲线

```mermaid
xychart-beta
    title "qrcode-ai-com/qrcode-barcode-scanner-comfyui 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `43b9938c89f4` · [字段定义](../../DATASET.md)*
