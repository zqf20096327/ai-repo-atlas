# Skobyn/mousekeeper

⭐ 3 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Skobyn/mousekeeper) · 个人维护

**给 Mac 用户的菜单栏 AI 代理：看屏幕后用鼠标键盘完成任务**

macOS 菜单栏应用，用户输入文字或语音请求后，由 AI 模型查看屏幕截图并控制鼠标与键盘执行操作。支持 Claude Sonnet（云端 API）与 Muse/Qwen 两个本地 Ollama 模型；Safe mode 在发送、保存、删除等步骤前暂停请求确认，移动鼠标即暂停，Option+Esc 可中止。需 Apple silicon、macOS 14+，源码构建，并授予辅助功能与屏幕录制权限。README 说明其为主要在模拟应用上测试的实验项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 屏幕截图驱动的鼠标/键盘自动化执行循环（look→act→check）
- Safe mode 在发送/保存/删除等敏感步骤前弹出 Allow/Don't Allow 确认
- 支持云端 Sonnet 与本地 Muse、Qwen3-VL（Ollama）三种模型
- 语音输入（麦克风）与费用估算显示

## 适用场景

- 用自然语言让 Mac 代为完成界面上的点击与输入操作
- 在本地模型下离线运行屏幕操作代理，屏幕数据不出本机
- 通过 Safe mode 审核每一步敏感操作后自动处理事务

## 场景标签

`GUI 自动化` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Type or say a request. An AI model looks at your screen, moves the mouse and types until it is done.
> L14: In Safe mode, Mousekeeper stops before steps such as sending, saving or deleting, and shows you what it is about to
> L45: |**Muse Glimmer 1.5**|On your Mac|Ollama, then `ollama pull muse-glimmer-1.5` (19 GB; tested on a 48 GB Mac)|Free|P

## 星数曲线

```mermaid
xychart-beta
    title "Skobyn/mousekeeper 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fb2210adb097` · [字段定义](../../DATASET.md)*
