# ausboss/ComfyUI-AusBoss

⭐ 223 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ausboss/ComfyUI-AusBoss) · [官网](https://registry.comfy.org/nodes/ausboss-nodes) · 个人维护

**为 ComfyUI 用户提供图像/视频工作流的自定义节点包**

作者为自己 ComfyUI 工作流编写的节点集合，随版本持续新增：点击或文字生成物体遮罩、拖拽手柄裁剪/旋转/补边、修补与外绘后把未改动区域还原为原始像素（Stitch Inpaint）、平铺放大至目标百万像素、视频时间线裁剪、文件夹批量处理、版面框、LoRA 堆叠加载器，以及工作流书签与开关。通过 ComfyUI-Manager、comfy CLI 或 git clone 安装；依赖 ComfyUI 自带的 Pillow/NumPy/Torch/PyAV，权重不自动下载。2.0 版移除了 LM Studio Chat 等节点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mask by Touch 点击取遮罩，Mask by Name 按文字描述取遮罩与抠图
- Stitch Inpaint 在修补/外绘后保留未请求改动区域的原始像素
- 支持 SeedVR2、Kandinsky SR 或放大模型的一次运行内对比与平铺放大
- 提供 npx skills add 的技能文件，供 Claude Code/Codex/Cursor 等 agent 学习视频工作流

## 适用场景

- 在 ComfyUI 中做 inpaint/outpaint 并保留原图未改区域
- 对文件夹中的多张图批量运行同一工作流
- 为满足模型尺寸要求做 8/16/32 整除的裁剪与补边
- 让本地 AI agent 帮助编写和运行视频工作流

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L2:  ComfyUI nodes for image and video work.
> L15: Most of them are for image and video work. ComfyUI's core nodes already cover the basics, like seeds, sizes and pro
> L40: In **ComfyUI-Manager**, open the Custom Nodes Manager, search for **AusBoss** and install it. From the command line

## 星数曲线

```mermaid
xychart-beta
    title "ausboss/ComfyUI-AusBoss 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 156 --> 210
    line [160, 161, 163, 164, 169, 170, 172, 173, 174, 175, 176, 177, 178, 182, 188, 191, 194, 195, 197, 198, 205, 206, 206]
```

2026-12-03 160 → 2027-01-02 206（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `b581fb5aceda` · [字段定义](../../DATASET.md)*
