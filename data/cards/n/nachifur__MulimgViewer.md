# nachifur/MulimgViewer

⭐ 1,414 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/nachifur/MulimgViewer) · [官网](https://mulimgviewer.readthedocs.io/zh-cn/latest/) · 个人维护 · 中文 README

**给研究者和工程师做多图并排对比与同步播放的查看器**

基于 Python 的桌面图像查看器，支持多路图像与视频的并排对比、同步播放、放大镜细节查看和图像拼接。提供五层网格布局（算法/页面/来源/图像单元/放大框逐层设置）、索引表双向定位、选中样本批量保存、Custom Functions 应用自定义算法并与原图对照。Windows 提供免安装 ZIP 或 Setup 安装器，含桌面版与网页版，均无需另装 Python；其他平台按源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五层网格布局，一页排列多算法、多来源、多帧、多局部
- 视频 Parallel auto 模式两路同步播放
- 放大镜框选在多来源间同步检查同一细节
- Custom Functions 支持对照原图与自定义算法结果

## 适用场景

- 对比深度学习模型输出与原图差异
- 多路视频逐帧同步检查
- 超分辨率/插值算法的像素级对比
- 从大样本集中成组挑选对应图像并导出

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: **MulimgViewer 是一款多图像与视频查看器，支持并排对比、同步播放、细节查看和图像拼接。**
> L53: 在 **Custom Functions** 选择 **Gaussian Blur**，勾选 **Selected** 和 **Show original panel**，将 **Algorithms** 设为 `1,2` 后刷新
> L13: **双重授权 / Dual licensing** · GPLv3 · 商业许可（另签协议）/ Separate commercial license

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e8f4fecc958d` · [字段定义](../../DATASET.md)*
