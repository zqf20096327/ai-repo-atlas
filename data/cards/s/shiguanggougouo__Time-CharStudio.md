# shiguanggougouo/Time-CharStudio

⭐ 15 · JavaScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/shiguanggougouo/Time-CharStudio) · [官网](https://registry.comfy.org/nodes/time-charstudio) · 个人维护 · 中文 README

**面向 ComfyUI 用户的角色参考素材工作台自定义节点**

本地优先的 ComfyUI 素材工作台节点（TimeCharStudio）：提供人物、服装、姿势、发型、场景、其它六条素材通道，支持裁剪编辑、每条通道独立随机、预设收藏、多视角素材浏览与本地缩略图缓存，输出六路图像供后续工作流连接。项目只含节点代码与前端资源，不含模型或权重文件；素材与配套工作流经夸克网盘分发，内置发型与场景依赖远程图库联网加载。安装走 ComfyUI Manager/Registry 或 git 克隆，安装后需重启 ComfyUI。采用专有个人使用许可：可自由安装使用、创作图像可商用，但不得修改源码后重新分发或打包进其他插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六条素材通道（人物/服装/姿势/发型/场景/其它）独立随机与裁剪编辑
- 远程素材缩略图本地缓存，多视角逐角度选择
- 预设收藏可保存、载入、改名整套搭配
- 输出六路图像可直接连接下游节点，支持中英双语与明暗主题

## 适用场景

- 在 ComfyUI 工作流中为角色出图准备多路参考素材
- 管理并复用本地自建的参考素材与预设搭配
- 按姿势角度、分类、关键词检索参考图库

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: 一个本地优先的 ComfyUI 素材工作台节点：六条素材通道（人物、服装、姿势、发型、场景、其它），支持裁剪编辑、每条通道独立随机、预设收藏、多视角素材浏览，并输出六路图像供后续工作流使用。
> L7: 节点类型：`TimeCharStudio`
> L31: 打开 ComfyUI Manager → **Custom Nodes Manager**，搜索 **Time CharStudio**，点击安装，并在版本下拉框中选择**最新的正式版本号**（当前为 `1.1.0`），**不要选

## 星数曲线

```mermaid
xychart-beta
    title "shiguanggougouo/Time-CharStudio 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5 --> 14
    line [6, 8, 9, 10, 11, 12, 13]
```

2026-12-06 6 → 2026-12-17 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dfc04d587154` · [字段定义](../../DATASET.md)*
