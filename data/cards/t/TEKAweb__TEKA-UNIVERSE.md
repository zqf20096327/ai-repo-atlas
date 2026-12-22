# TEKAweb/TEKA-UNIVERSE

⭐ 3 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/TEKAweb/TEKA-UNIVERSE) · [官网](https://teka-universe.vercel.app) · 组织维护

**AI 生成 3D/动效网站的平台：一句话或截图到可发布站点**

面向需要快速产出网站的用户与自托管开发者：输入一句话描述或截图，平台经 10 阶段生成管线（意图→需求→页面规划→设计系统→组件→代码生成→验证→编译→错误检测→修正）产出静态网站，并提供 Visual Studio 画布编辑器、AI Builder 修改、Critic 评分、Agent 审计与 Motion Lab 动效预设。前端 React 18 + TypeScript，服务端 Node 24/Express + SQLite，另附 Laravel 后端作 PHP 自托管对等 API。AI 调用经服务端网关，无网关时回退到本地确定性引擎；免费计划需 GitHub star 验证解锁月度积分制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话或截图经 10 阶段管线生成完整静态网站，每阶段记录日志、耗时与 token 数
- Visual Studio 提供画布、图层、Monaco 源码与版本差异对比
- AI Builder、Critic、Agent 三个角色分别执行修改、评分与自验证
- 支持 EN/FA 双语与 RTL，波斯语自动切换 Vazirmatn 字体

## 适用场景

- 用一句话快速生成可发布的企业或餐厅网站
- 从喜欢的网站截图读取布局与配色作为生成起点
- 自托管部署该平台并用本地引擎离线运行

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **Type one sentence — or drop a screenshot — and watch a universe build, refine and publish your website. Real AI, r
> L19: **2 · Watch** — A 10-stage pipeline runs live on a durable queue — intent → requirements → page plan → design syste
> L69: |`server/`|Node 24 · Express · `node:sqlite` · z-ai-web-dev-sdk|The live runtime: full `/api/v1` REST contract, AI 

## 星数曲线

```mermaid
xychart-beta
    title "TEKAweb/TEKA-UNIVERSE 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `52a32e483dcd` · [字段定义](../../DATASET.md)*
