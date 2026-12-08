# xjyzs/Operator-on-Android

⭐ 35 · Kotlin · MIT · 推送 2026-12-06 · [GitHub](https://github.com/xjyzs/Operator-on-Android) · [官网](https://self.xjyzs.tech/Operator-on-Android/) · 个人维护 · 中文 README

**Android 上的 AI GUI Agent：写 JS 代码后台操作手机**

运行在 Android 设备上的 AI Agent 应用，通过无障碍服务与虚拟屏让视觉语言模型编写 JavaScript 调用 ui 对象来操作手机界面，单轮推理可完成滚动查找、文本校验、点击等组合操作，并支持以 JS 算法求精确解减少幻觉。AI 操作在虚拟屏后台运行不占用主屏，提供截图落点标注、界面树 diff 增量、灵动岛状态提醒与远程管理。需 Root 或 Shizuku 授权，从 Releases 下载 APK 安装，模型侧要求支持识图的 chat/completions API。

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

- AI 编写 JS 脚本操作界面，单次推理完成多步操作，降低交互轮次与 Token 消耗
- 虚拟屏后台运行，不占用主屏
- 截图自动标注 AI 上次点击落点，界面变化生成 diff 增量
- 支持 Shizuku 与 Root 两种授权方式

## 适用场景

- 让 AI 代为执行应用内的界面操作流程
- 在虚拟屏后台跑自动化任务同时正常使用手机
- 比价凑单、日期推算等需要精确计算的场景下让 AI 先算再操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: ## 让 AI 以写代码的方式操作手机，充分释放 AI 的执行能力
> L32: - AI 通过编写 JavaScript 调用 `ui` 对象，单次推理即可完成"滚动查找 -> 文本校验 -> 点击 -> 等待加载", 大幅减少大模型交互轮次
> L89: A: 本工具支持 绝大多数 **chat/completions**的 API, 只要模型支持 **视觉**(识图)即可

## 星数曲线

```mermaid
xychart-beta
    title "xjyzs/Operator-on-Android 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-29", "2026-12-08"]
    y-axis "stars" 32 --> 37
    line [33, 35, 36, 35, 35]
```

2026-11-08 33 → 2026-12-08 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `63585ae9077c` · [字段定义](../../DATASET.md)*
