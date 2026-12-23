# Manina-AI/manina

⭐ 296 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护 · 中文 README

**用自研手机操作模型控制真实 iPhone 与 Android 的 CLI**

提供 CLI 与托管 API：将手机屏幕以视频流（iPhone 走 AirPlay、Android 走 adb/scrcpy）接入，由自研 Manina-4B 模型定位屏幕元素并执行点击/滑动等操作，任务按自然语言下达。模型经账户计费（托管 locate API 约 $0.30/千次），也可使用开源权重的 Manina-4B-HD。面向开发者与 coding agent 提供 skill/MCP 集成（Claude Code、Codex、Cursor 等）。限制：iPhone 需 Mac 或带蓝牙的 Windows PC，需登录 Manina 账户；Skydive 为实验性功能且依赖 ChatGPT 账户权限。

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

- 屏幕以约 40 ms/帧的 H.264 视频流接入，而非截图
- 自研 phone-use 模型 Manina-4B-Lite/HD，ScreenSpot-v2 mobile 96.81%
- 支持 manina skill install / manina mcp 接入 Claude Code、Codex、Cursor 等代理
- iPhone 经蓝牙配对一次后由 AirPlay 镜像，无需 Developer Mode

## 适用场景

- 用一句自然语言让真实手机执行操作（打开设置、下单比价等）
- 让 Claude Code/Codex 等编码代理远程操控 iPhone 或 Android
- 通过 locate API 从截图获取元素点击坐标
- 同时驱动多台手机执行批量自动化任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control one real phone or many with Manina's own phone-use model — sign in and use it yourself, or hand it to coding
> L63: |**Manina&#8209;4B&#8209;Lite&#8209;1.0**|The model your tasks run on: Locate & Act for live phone steps, served by
> L230: `manina mcp` gives the same commands as MCP tools, Manina's model first: `run` a task, `find_tap` a thing describe

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 13 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 325
    line [3, 37, 62, 66, 69, 79, 81, 269, 281, 286, 287, 292, 296]
```

2026-12-09 3 → 2026-12-23 296（+293）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a140576012d9` · [字段定义](../../DATASET.md)*
