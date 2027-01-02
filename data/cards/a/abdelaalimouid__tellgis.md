# abdelaalimouid/tellgis

⭐ 77 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/abdelaalimouid/tellgis) · [官网](https://abdelaalimouid.github.io/tellgis/) · 个人维护

**QGIS agent 技能：让 AI agent 做制图并检查静默错误**

一个开源技能包（原 qgis-agent），安装到 Claude Code 或 Codex 等可执行命令的 AI agent 中，由 agent 规划并调用 QGIS 自带工具完成制图任务，每步经用户批准，结束后按 40 类已知错误清单检查坐标系、单位、计数、面积等问题并在结果可疑时中止。任务产出带报告的 QGIS 工程。卫星影像检查部分可脱离 QGIS 与 agent 单独以 Python 包运行（Python 3.10+）。需要本机安装 QGIS 3 或 4，浏览器聊天不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 40 类地理数据静默错误检查（类号重采样混类、坐标系平均、度数高程等）
- 每步生成带菜单路径的编号脚本，可人工复现
- 无需账号即可从开放目录检索并下载 Sentinel-2 影像
- 影像检查可独立运行：pip install tellgis 后用 tellgis check 检查本地波段文件夹

## 适用场景

- 用一句自然语言生成植被、坡度、流域等专题地图
- 检查 Sentinel-2/Landsat 波段文件夹的反射率公式与掩膜设置
- 给 QGIS 制图流程加一道静默错误校验
- 将 Excel/CSV 数据与行政区划图层连接制图并核对统计

## 场景标签

 · 领域:地理信息/遥感

## 证据(README 行号)

> L4: An open source skill that lets AI agents do your QGIS work, and checks the result for the mistakes that never show a
> L45: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "abdelaalimouid/tellgis 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2027-01-01 77 → 2027-01-02 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `deab2c767f4b` · [字段定义](../../DATASET.md)*
