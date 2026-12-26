# 7owel/ZX-Codec

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/7owel/ZX-Codec) · [官网](https://zxcodec.com) · 个人维护 · 中文 README

**给摄影/HDR/3D 影像工作流提供离线无损编解码与桌面套件**

面向高比特深度影像的离线无损编解码家族：覆盖 16-bit 多层图层、32-bit float HDR、相机 RAW、16-bit 直通 alpha 视频与 3D CT 体数据，所有通道位级往返一致（含 alpha=0 下的隐藏 RGB）。提供格式规范、C99 参考解码器、Windows 桌面套件、7 个创作软件官方插件、Python SDK 及零安装离线导出器；ComfyUI 自定义节点与 zx-mcp 适配器以开源组件形式随仓库分发。桌面套件与 SIMD wheel 为闭源 Freeware。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 5 种格式（.zxi/.zxil/.zxf/.zxraw/.zxv1/.z3）位级无损往返
- 提供 Photoshop/DaVinci Resolve/Premiere/Blender 等 7 个第一方宿主插件
- 单文件 3D 体数据切片读取，无需全卷解压
- Python SDK 支持 Windows x64 / Linux x86-64，附 ComfyUI 节点

## 适用场景

- 归档相机 RAW 与 HDR 素材并保持字节级可还原
- 在 Blender/Photoshop 等软件间无损传递多层 16-bit 图像
- 医学/工业 3D CT 卷数据的单文件存储与快速切片浏览
- 视频后期流程中保留 16-bit 直通 alpha 通道

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L17: > **License boundary:** Format specifications, test vectors, the C99 reference decoder (`reference/zxi_c99`), and e
> L19: **Offline lossless codec family and desktop suite for high-bit-depth imaging, straight-alpha video, and 3D volumes.
> L58: - **Python SDK (`zxcodec`)** — Supports **Windows x64 / Linux x86-64** with multi-core APIs for arrays, layers, flo

## 星数曲线

```mermaid
xychart-beta
    title "7owel/ZX-Codec 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `10c1b5fb4f16` · [字段定义](../../DATASET.md)*
