# TianyuCodings/NanoSkydive

⭐ 254 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/TianyuCodings/NanoSkydive) · 个人维护 · 中文 README

**用视觉模型驱动桌面/网页/机械臂的开源 computer-use 小循环**

NanoSkydive 是一个约 900 行 Python 的 computer-use 框架：两个现成视觉模型经一个 OpenAI 兼容流式端点，读取截图后输出 click/type/drag 等命令行，由环境类 act() 执行，可驱动 macOS/Linux 桌面、headless Chrome 页面和 MuJoCo 机械臂。面向想理解或扩展 computer-use 循环的开发者。默认经 OpenRouter 调云端模型，也可指向 Ollama 等本地服务器。限制：Wayland 会话不能直接驱动；无 --live 时为 dry run；需要 uv 与 Chrome/Chromium。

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

- 双模型分工：决策模型写坐标命令，指令模型复核或规划
- 同一循环驱动 macOS/Linux 桌面、headless Chrome、MuJoCo 机械臂
- 默认 dry run，--live 才实际操控，带鼠标急停与输入 tripwire
- 模型一行字符串可换，支持任意 OpenAI 兼容服务器

## 适用场景

- 让视觉模型代我在桌面应用里点按、输入、完成操作
- 在 headless 浏览器页面跑 computer-use 基准任务
- 驱动 MuJoCo 机械臂做视觉抓取与堆叠实验
- 改造环境类接入自己的界面或仿真世界

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: NanoSkydive: one tiny loop driving macOS apps, a browser page, and a MuJoCo robot
> L87: |**Decision model**|Gets one screenshot and one instruction; writes `click X Y`, `double X Y`, `right X Y`, `move X

## 星数曲线

```mermaid
xychart-beta
    title "TianyuCodings/NanoSkydive 星数(近 16 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 92 --> 250
    line [105, 140, 149, 150, 164, 182, 195, 119, 137, 149, 159, 171, 201, 224, 237, 237]
```

2026-12-17 105 → 2027-01-02 237（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1a6303d65abc` · [字段定义](../../DATASET.md)*
