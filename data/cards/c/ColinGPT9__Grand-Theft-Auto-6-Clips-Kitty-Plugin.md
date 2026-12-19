# ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin

⭐ 71 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin) · 个人维护

**GTA 直播流高光片段检测插件，供 Clips Kitty 生成竖屏剪辑**

Clips Kitty 桌面应用的插件（版本 0.5.3，MIT 许可），作为 Gaming 检测器替换内置高光查找：读取 Clips Kitty 生成的直播转录文本，结合画面与声音变化，识别追逐、碰撞、特技、任务完成、角色扮演场景与对话笑点，并排除流水账与致谢内容。通过 Clips Kitty Marketplace 安装，或从 GitHub 仓库手动安装；经 Ollama 调用宿主已有的本地模型复核挑选结果并建议台词，无本地模型时回退到内置规则。插件只读取视频与转录，无网络访问；渲染与发布由 Clips Kitty 完成。GTA VI 实机画面未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于直播转录文本与画面/声音变化的高光片段挑选，保留前后语境不截断句子
- 通过 Ollama 使用宿主已有本地模型复核挑选并建议台词，可配置指定模型名
- 无本地模型时回退到内置规则运行，无需额外下载模型
- 可调参数：分数阈值、片段数上限、启用类别、角色扮演开关等

## 适用场景

- 把 GTA 直播 VOD 自动切出高光竖屏片段
- 给直播录像中的追逐、任务、角色扮演场景配台词建议
- 开发者通过 Clips Kitty SDK 本地测试自定义检测插件

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Finds the best moments in your GTA 6 (and GTA 5) streams and turns them into
> L53: - **AI model:** nothing extra. The plugin uses the local AI model you already

## 星数曲线

```mermaid
xychart-beta
    title "ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 78
    line [6, 18, 32, 42, 46, 51, 56, 58, 63, 65, 67, 68, 69, 70, 72, 71, 72, 71, 71]
```

2026-11-19 6 → 2026-12-19 71（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `269dba164f60` · [字段定义](../../DATASET.md)*
