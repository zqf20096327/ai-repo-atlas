# MattiAstedrone/vlm-retagger

⭐ 5 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/MattiAstedrone/vlm-retagger) · 个人维护

**用本地视觉语言模型为 PhotoPrism 图库重新打标签与写描述**

一个针对 PhotoPrism 图库的重打标脚本：调用自建模型服务器上的视觉语言模型，为照片与视频生成标签、caption、Subject 和 Notes，并通过 PhotoPrism API 写回，不覆盖文件元数据与用户手改内容，每次写入有日志且可逐张或按次撤销。流程分 list/frames/infer/plan/apply/undo 六步，标签映射到统一词表并按置信度过滤；需要 PhotoPrism、Python、OpenAI 兼容模型服务器与 Docker。仅在 PhotoPrism 261029 与 261007（SQLite）上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成标签、caption、Subject 与 Notes 四类内容并通过 API 写回，全部可撤销
- 视频按画面变化选取关键帧（普通 8 帧，超 5 分钟 16 帧）
- 标签映射统一词表，低于置信度阈值的标签被丢弃
- 写入使用 vision source 标记，重新扫描不会覆盖

## 适用场景

- 为 PhotoPrism 图库批量生成比内置分类器更具体的标签和描述
- 让 PhotoPrism 261029 的 MCP 助手能按 AI 标签检索照片
- 在本地 GPU 上离线处理照片视频，内容不出内网

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: Re-tags a PhotoPrism library with a local vision-language model. PhotoPrism's built-in
> L87: 3. **infer** sends each photo's 1280 px thumbnail (or a video's frames), with the month and place it was taken, to 
> L171: Which model and server is up to you: anything that serves `/v1/chat/completions` with image input and

## 星数曲线

```mermaid
xychart-beta
    title "MattiAstedrone/vlm-retagger 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-18 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6017cbe804a7` · [字段定义](../../DATASET.md)*
