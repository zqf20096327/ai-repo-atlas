# kayas881/WanGP-Kaggle

⭐ 24 · Jupyter Notebook · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kayas881/WanGP-Kaggle) · 个人维护

**在 Kaggle 免费 T4 上运行 WanGP 生成视频/图片/语音/音乐的笔记本**

一个 Kaggle 笔记本：在免费的 T4 GPU 上安装并运行 WanGP（一个用开源模型生成视频、图片、语音与音乐的网页界面），针对 T4 内存做了配置，运行后提供带密码的访问链接。支持通过 START_MODEL 选择适合 T4 的模型（如 Kandinsky 6 Lite、Z-Image Turbo），通过 JOBS 列表后台批量执行任务。限制包括：仅适配 T4 的模型子集、Kaggle 每周 30 GPU 小时、模型磁盘每会话清空需重新下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 适配 T4 的模型选择：k6_lite_distill、ti2v_2_2_fastwan、z_image 等 5 个 START_MODEL
- JOBS 列表后台批量生成，支持 Save & Run All 关闭浏览器运行
- 密码保护的网页界面，结果保存于 /kaggle/working/outputs
- 常见问题排查：attention 模式覆盖、内存不足处理、HF_TOKEN 许可接受流程

## 适用场景

- 没有本地 GPU 时在 Kaggle 免费额度上生成视频和图片
- 用 JOBS 后台批量跑一批提示词任务
- 体验 WanGP 的 39 个菜单模型中的 T4 兼容子集

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: This notebook runs WanGP on Kaggle's free T4 GPU. WanGP is a web page for making videos, pictures, speech and music 
> L29: **WanGP 24.01 has 39 entries in its menu, with 197 models behind them:** 91 for video, 48 for pictures, 26 for musi
> L58: Put jobs into `JOBS` in the first cell, and the notebook makes them one after the other, shows the results and stop

## 星数曲线

```mermaid
xychart-beta
    title "kayas881/WanGP-Kaggle 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-03 21 → 2027-01-02 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f730c0042a4e` · [字段定义](../../DATASET.md)*
