# sofiakholina/sofiakholina-3D-Texturing

⭐ 4 · Python · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/sofiakholina/sofiakholina-3D-Texturing) · [官网](https://sofiakholina.taplink.ws/) · 个人维护

**在 ComfyUI 中用照片为自有 3D 模型生成纹理的工作流集**

为 ComfyUI 提供的 4 个纹理生成工作流与配套安装器：从单张或多视角（1-4 张，前/后/侧）照片为用户的 3D 模型生成纹理。针对低显存环境提供 GGUF 轻量版本（6-8 GB VRAM），标准版建议 12 GB 以上。仅支持 Windows 与 NVIDIA GPU，需 ComfyUI 0.45.0+，通过 Install.bat 自动安装、Uninstall.bat 卸载、Check.bat 诊断。纹理来自 FLUX 模型，受其非商业许可约束：纹理成果可商用，但不得将模型运行用于收费服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个工作流：单照片、多视角（1-4 照片）及对应 GGUF 低显存版本
- 提供 Install.bat 自动安装器、Uninstall.bat 卸载与 Check.bat 诊断脚本
- GGUF 版本面向 6-8 GB VRAM 显卡，标准版需 12 GB 以上
- 附带第三方节点/模型许可说明文件 THIRD_PARTY_NOTICES.md

## 适用场景

- 用实拍照片给自己的 3D 模型贴纹理
- 显存有限的 Windows 机器上跑轻量化纹理生成流程
- 在 ComfyUI 中一键安装即用的纹理工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Текстурирование своей 3D-модели по фото в ComfyUI: 4 workflow + установщик.**
> L20: **Только для Windows, видеокарт NVIDIA с актуальным драйвером (от 6 GB VRAM для GGUF-версий, от 12 GB для остальных
> L58: **Texture your own 3D model from photos in ComfyUI. Includes four workflows and an installer.**

## 星数曲线

```mermaid
xychart-beta
    title "sofiakholina/sofiakholina-3D-Texturing 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-16"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-16 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0054dea01f91` · [字段定义](../../DATASET.md)*
