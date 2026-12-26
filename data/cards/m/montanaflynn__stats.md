# montanaflynn/stats

⭐ 3,043 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/montanaflynn/stats) · [官网](https://pkg.go.dev/github.com/montanaflynn/stats) · 个人维护

**零依赖 Go 语言统计函数库，供开发者做统计分析**

Go 语言统计库，提供相关系数、百分位数等统计函数，无第三方依赖。通过 go get 安装，API 文档发布在 pkg.go.dev，也可用 go doc 离线查阅。导出函数以示例文件展示用法。测试方面提供 reference_test.go，将每个导出函数的输出与由 numpy、scipy、mpmath 及精确算术生成的参考数据比对，并有专门的脚本重新生成参考数据。采用 Conventional Commits 规范，通过 GoReleaser 与 GitHub Actions 自动化发布，MIT 许可。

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

- 无第三方依赖的 Go 统计函数库
- 参考测试比对 numpy/scipy/mpmath 生成的期望值
- pkg.go.dev 在线文档与 go doc 离线文档
- GoReleaser 自动化发布流程

## 适用场景

- 在 Go 项目中计算相关性、百分位数等统计量
- 作为机器学习或数据分析流程中的统计基础组件
- 需要零依赖统计库的场景

## 场景标签

 · 领域:软件开发/统计计算

## 证据(README 行号)

> L1: # Stats - Golang Statistics Package
> L5: A well tested and comprehensive Golang statistics library / package / module with no dependencies.

## 星数曲线

```mermaid
xychart-beta
    title "montanaflynn/stats 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3030 --> 3045
    line [3031, 3032, 3035, 3038, 3039, 3041, 3044, 3043, 3042, 3041, 3042, 3043, 3043]
```

2026-11-27 3,031 → 2026-12-26 3,043（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4814526a6914` · [字段定义](../../DATASET.md)*
