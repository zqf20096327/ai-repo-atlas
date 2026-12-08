# HaD0Yun/CozyClay

⭐ 1,920 · JavaScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/HaD0Yun/CozyClay) · [官网](https://cozyclay.org) · 个人维护

**浏览器内 3D 预演（previs）工具，把分镜导出给 AI 视频模型**

在浏览器中按影视剧组流程做预演：用 agent 或手动搭建场景（Stage）、把一句话转成动作并检查脚部接触与平衡（Move）、在时间线上布机位与运镜并剪辑（Shoot），最后经 File › Export 导出参考视频、prompt、深度视频、mp4、故事板与 OTIO 剪辑单。场景与动作可由 agent 通过面板、MCP server 或终端驱动，支持自带 ChatGPT/Claude/API key。运行需 Node.js 22.19+ 与 Chromium，无需 GPU、Python 或模型下载。AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stage/Move/Shoot/Export 四步工作流，导出 AI 视频参考 zip、深度视频与 OTIO 剪辑单
- 三种 agent 接入面：工作室面板、MCP server（npx -y cozyclay mcp）、终端 cclay live
- 动作由确定性引擎逐帧生成并校验脚滑动、接触与平衡
- 提供 macOS/Windows 桌面安装包及 .agents 插件市场

## 适用场景

- 在付费生成前用 3D 阻挡确定走位、机位与剪辑点
- 把同一相机与剪辑方案批量交给 AI 视频模型出片
- 让 agent 在打开的工作室里代为搭建和修改场景

## 场景标签

 · 领域:影视/3D 创作工具

## 证据(README 行号)

> L16:  Free, open source previs. Tell the agent the scene, set the camera and cuts,
> L103: The same scene can be driven from three places, live in the viewport. Bring ChatGPT, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "HaD0Yun/CozyClay 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1522 --> 2154
    line [1574, 1716, 1721, 1749, 1766, 1822, 1844, 1848, 1951, 2016, 2023, 2065, 2089, 2102, 2037, 2070, 2074, 1904, 1855, 1868, 1887, 1906, 1912, 1916, 1920, 1920]
```

2026-11-08 1,574 → 2026-12-08 1,920（+346）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `28366570c994` · [字段定义](../../DATASET.md)*
