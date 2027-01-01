# kayas881/comfyui-kaggle

⭐ 18 · Jupyter Notebook · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kayas881/comfyui-kaggle) · 个人维护

**在 Kaggle 免费 T4 GPU 上运行 ComfyUI 的笔记本**

一个 Kaggle 笔记本，在平台的免费双 T4 GPU 上安装并运行 ComfyUI：用户从官方工作流列表中选择（文生图、图像编辑、带音频的文生视频等），笔记本自动下载所需模型并通过带密钥的私有链接打开 ComfyUI 界面。额外机制包括把第二块 GPU 用于文本编码器、可选 INT8 attention、内置 ComfyUI Manager、支持自定义工作流与节点包、RUN 模式在后台批量执行 API 格式工作流。结果存于 /kaggle/working/output，会话结束需自行下载。受 Kaggle 每周 30 GPU 小时等配额限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按名称加载 ComfyUI 官方工作流并自动下载缺失模型
- 第二块 GPU 承载文本编码器，避免模型反复换入换出
- 带密钥的访问链接，防止他人使用你的会话
- RUN 模式后台依次执行 API 导出的工作流，支持 Save & Run All

## 适用场景

- 无本地 GPU 时在 Kaggle 免费额度上跑 ComfyUI 生图
- 尝试多种官方图像/视频工作流而不用手动下载模型
- 关闭浏览器后让笔记本在后台批量出图

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: This notebook runs ComfyUI on Kaggle's two free T4 GPUs. You name one of ComfyUI's official workflows, and the noteb
> L62: `RUN` takes workflow files saved with *Export (API)* in ComfyUI. The notebook runs them one after the other, shows 
> L66: - **A key in the link.** ComfyUI has no login. Without the key, anyone who finds the address could use your session

## 星数曲线

```mermaid
xychart-beta
    title "kayas881/comfyui-kaggle 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 17, 18, 18]
```

2026-12-02 14 → 2027-01-01 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `de4724603bd9` · [字段定义](../../DATASET.md)*
