# realchendahuang/cleanyourdroid

⭐ 5 · CSS · MIT · 推送 2026-12-22 · [GitHub](https://github.com/realchendahuang/cleanyourdroid) · [官网](https://realchendahuang.github.io/cleanyourdroid/) · 个人维护 · 中文 README

**免 Root Android 设备的 AI 引导 ADB 精简优化工作台**

基于 ADB 的 Android 设备优化工具，覆盖手机、折叠屏、平板与 Android TV。内置 17 组共 314 个精选包与 122 项防砖红线，自动识别 ColorOS/HyperOS/One UI/OriginOS/MagicOS 等品牌系统家族并做分层处理。使用方式分两条路径：交给 AI 助手（读取内置 AGENTS.md/SKILL.md/PROMPT.md）自动装 ADB、连设备并引导操作；或不用 AI 直接运行脚本启动本地网页工作台。仅依赖 Python 3 标准库，100% 可逆并生成原子回滚点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 17 组共 314 个精选包 + 122 项防砖红线，100% 可逆并生成原子回滚点
- 自动识别 ColorOS/HyperOS/One UI/OriginOS/MagicOS/Flyme 等品牌并分层展示已装包
- 内置 AGENTS.md/CLAUDE.md/GEMINI.md/SKILL.md，多 AI 助手零配置自动发现
- 本地服务仅绑 127.0.0.1，校验 Host/Origin 与 CSRF Token

## 适用场景

- 免 Root 精简手机/平板/电视的预装系统包
- 拦截各品牌快应用广告强跳弹窗
- 冷门机型用未知包审计器比对红线与广告特征
- ColorOS 17 隐藏隐私与性能开关的跨品牌可逆调优

## 场景标签

 · 领域:Android 设备工具/系统优化

## 证据(README 行号)

> L12: 面向 **全品牌 Android 手机、折叠屏、平板与 Android TV** 的 **AI-Native 免 Root ADB 优化助手与本地可视化工作台**。
> L26: |**不用 AI，想直接双击启动**|Windows 双击 `start.bat` · macOS 双击 `start.command` · Linux 运行 `./start.sh`|
> L46:  方式二：不用 AI？直接本地双击启动（Windows / macOS / Linux）

## 星数曲线

```mermaid
xychart-beta
    title "realchendahuang/cleanyourdroid 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-18 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bbe79fc663f4` · [字段定义](../../DATASET.md)*
