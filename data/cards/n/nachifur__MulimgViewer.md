# nachifur/MulimgViewer

⭐ 1,414 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/nachifur/MulimgViewer) · [官网](https://mulimgviewer.readthedocs.io/zh-cn/latest/) · 个人维护 · 中文 README

**多图与视频查看器：并排对比、同步播放与拼接**

MulimgViewer 是一款多图像与视频查看器，核心机制是按 Page、Per source、Algorithms 等多层网格参数将多个来源的图像/视频帧排列在同一页面上，支持并排对比、同步播放、放大镜查看同一局部、索引表双向定位到源文件，以及选中图像保存与 Stitch 拼接导出。提供 Windows 免安装 ZIP、Setup 安装器和 macOS/Linux 软件包，桌面版与网页版均无需另装 Python；通过 Language 菜单切换多语言界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多来源图像/视频的并排对比与同步播放
- 放大镜功能在多张图上同步查看同一局部
- 索引表与主窗口双向定位、追溯源文件路径
- 五层独立网格（算法/页面/来源/图像单元/放大框）组织多维数据

## 适用场景

- 并排对比多路视频或连续帧
- 检查多张超高清图像同一区域的像素差异
- 对照原图与算法处理结果并导出对比图
- 成组挑选并保存多个来源中对应位置的图像

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: **MulimgViewer 是一款多图像与视频查看器，支持并排对比、同步播放、细节查看和图像拼接。**
> L17: 在 GitHub Releases 下载 `4.0.0b1`。Windows 可选免安装 ZIP 或 Setup 安装器：`MulimgViewer.exe` 打开桌面版，`MulimgViewer-Web.exe` 打开网页版，
> L51: 在 **Custom Functions** 选择 **Gaussian Blur**，勾选 **Selected** 和 **Show original panel**，将 **Algorithms** 设为 `1,2` 后刷新

## 星数曲线

```mermaid
xychart-beta
    title "nachifur/MulimgViewer 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1403 --> 1415
    line [1406, 1404, 1406, 1407, 1408, 1410, 1411, 1412, 1413, 1414, 1414]
```

2026-11-19 1,406 → 2026-12-18 1,414（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e5a68fbec7b6` · [字段定义](../../DATASET.md)*
