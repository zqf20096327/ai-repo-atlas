# itswenxin/mome-flow

⭐ 4 · JavaScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/itswenxin/mome-flow) · [官网](https://wenxinin.com) · 个人维护 · 中文 README

**让 Claude Code/Codex 通过本地桥驱动 After Effects 做动效**

Motion Agent 由 AE 面板、本地命令桥、agent 技能集和分析工具组成：Claude Code/Codex 通过文件队列向 AE 面板发送 JSX 脚本，面板在 AE 内执行，用于搭建 rig、写入带贝塞尔缓动的真实关键帧、渲染帧并逐帧与参考对比验证。所有产出保持为原生 AE 图层与可编辑关键帧。macOS 提供 dist 安装包，安装后需在 AE 偏好设置中允许脚本写文件与访问网络。作者为品牌动效设计师，最终创意决策保留给设计师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地文件队列桥：Claude Code/Codex 发送 JSX，AE 面板执行并返回结果
- 真实关键帧输出，支持 Penner/Material 3/IBM Carbon 缓动曲线转换
- 逐帧采样、截图对比与整片偏差排序的数值验证
- 从链接抓取参考视频并重建动效

## 适用场景

- 用自然语言指挥 agent 在 AE 中搭 rig 和写关键帧
- 从 Pinterest/Vimeo 链接重建参考动效
- 对生成的动效做逐帧数值校验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > Let Claude Code or Codex drive Adobe After Effects: read the project, build rigs, write
> L11: Motion Agent is an After Effects panel, a local command bridge, a set of agent skills, and the

## 星数曲线

```mermaid
xychart-beta
    title "itswenxin/mome-flow 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-21"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-21 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `7e5165fb9597` · [字段定义](../../DATASET.md)*
