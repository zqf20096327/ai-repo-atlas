# droidrun/mobilerun-agents

⭐ 494 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/droidrun/mobilerun-agents) · 组织维护

**Mobilerun 本地 agent 运行时：自然语言目标驱动安卓/iOS 手机操作**

为 Mobilerun 设备提供本地 agent 运行时的插件包：以选择器模型或规划器/执行器架构将自然语言任务转为手机动作，支持宏回放失败时的 agent 接管修复、CAPTCHA 转交人工、凭证按引用输入与屏幕遮蔽、外部操作器插件注册。默认 25 步预算、进度守卫与防循环检测；运行记录、遥测可关闭，遥测设 DO_NOT_TRACK=1 退出。以 PyPI 包分发，供开发者在本地运行与基准对比 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言任务执行：直接选择器、planner/executor 及宏回放带 agent 接管
- CAPTCHA 人工转交与凭证按引用输入，密码不进入模型上下文
- 屏幕/录制遮蔽（mask_screens/mask_recordings）与进度守卫、步数预算
- 外部操作器插件入口（PLUGIN_API_VERSION）与记忆块扩展

## 适用场景

- 在本地模拟器上让 agent 完成登录、查单等手机操作任务
- 录制宏回放失败时由 agent 自动修复继续执行
- 在基准测试上运行并对比不同 agent 实现或模型配置

## 场景标签

`GUI 自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L3: Run model-guided tasks and guarded macro replay on Mobilerun devices.
> L34: The Mobilerun Framework provides `mobilerun agent run`. The add-on supplies the default `agent` operator, its optio
> L7: Use a default agent setup, an open emulator, and an existing mailbox. Install this add-on with Framework 2.0 and Cor

## 星数曲线

```mermaid
xychart-beta
    title "droidrun/mobilerun-agents 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 484 --> 495
    line [485, 486, 490, 491, 492, 491, 492, 494, 494]
```

2026-12-13 485 → 2027-01-02 494（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7f46088c4219` · [字段定义](../../DATASET.md)*
