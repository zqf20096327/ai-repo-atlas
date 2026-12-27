# Manina-AI/manina

⭐ 310 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护

**用自研手机操作模型控制真实 iPhone 与 Android 的 CLI**

Manina 提供一个 CLI，通过 H.264 视频流（scrcpy server，约 40 ms/帧）读取 Android 屏幕、通过 AirPlay 镜像读取 iPhone 屏幕，并用 UHID 触摸屏方式注入点击；任务由其自研 phone-use 模型（Manina-4B-Lite，账号托管）执行，用户输入一句目标即可生成操作步骤。另提供托管 Locate API（截图+文本返回点击坐标）、开放权重模型 Manina-4B-HD（ScreenSpot-v2 mobile 96.81%）、MCP 服务器与面向 Claude Code/Codex 的 skill 安装。任务按调用计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iPhone 经蓝牙配对+AirPlay 镜像、Android 经 adb/无线调试连接，无需 Developer Mode
- Locate API：发送截图与自然语言目标，返回点击坐标（100~300 ms）
- manina skill install 与 manina mcp 将手机控制接入编码代理
- 开放权重 Manina-4B-HD-1.0 模型权重发布在 Hugging Face

## 适用场景

- 让 AI 代理代替我在真机上执行手机应用操作
- 批量在多台手机上运行同一任务
- 在自动化测试框架中定位屏幕元素并点击

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control one real phone or many with Manina's own phone-use model — sign in and use it yourself, or hand it to coding
> L63: |**Manina&#8209;4B&#8209;Lite&#8209;1.0**|The model your tasks run on: Locate & Act for live phone steps, served by
> L234: `manina mcp` gives the same commands as MCP tools, Manina's model first: `run` a task, `find_tap` a thing describe

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 17 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 340
    line [3, 37, 62, 66, 69, 79, 81, 269, 281, 286, 287, 292, 296, 301, 306, 309, 310]
```

2026-12-09 3 → 2026-12-27 310（+307）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4c051e0c249f` · [字段定义](../../DATASET.md)*
