# vidispine/hull

⭐ 292 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/vidispine/hull) · [官网](https://hull.readthedocs.io/en/latest/) · 组织维护

**Helm 库 chart：免除模板文件，在 values.yaml 中声明 K8s 对象**

HULL 是一个 Helm library chart，核心机制是把 Kubernetes 对象的完整配置直接写入 values.yaml，从而移除每张 chart 的 /templates 自定义 YAML 模板层；通过 Helm 的 values.schema.json 提供 JSON schema 校验，并附带统一对象元数据、ConfigMap/Secret 简化引用、values 内交叉引用等特性。可作为依赖加入任何现有 Helm chart 且不破坏原有功能，全部基于原生 Helm 功能运行，不引入额外工具。版本分支与 Kubernetes 版本分支对应，1.37.0 起 default RBAC 对象改为 opt-in。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 values.yaml 中完整声明 Kubernetes 对象，免除自定义模板文件
- 基于 Helm JSON schema 校验（values.schema.json）的 IDE 实时校验
- 可作为依赖加入现有 chart，100% 使用原生 Helm 功能，无额外工具
- 版本与 Kubernetes API schema 对齐，兼容 Helm 3 与 Helm 4

## 适用场景

- 为常见应用打包 Helm chart 时省去编写 Go 模板
- 统一管理来自多张 chart 的配置规范
- 用 values 覆盖文件在部署时切换 debug/生产配置

## 场景标签

 · 领域:云原生/部署工具

## 证据(README 行号)

> L34: The primary feature of the HULL library is the ability to remove customized YAML template files entirely from Helm 
> L208: - `hull_validate.py` checks a chart and reports schema problems in the same format, and the Claude Code plugin and

## 星数曲线

```mermaid
xychart-beta
    title "vidispine/hull 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-02", "2026-12-10", "2026-12-17"]
    y-axis "stars" 291 --> 296
    line [295, 293, 292, 292]
```

2026-11-18 295 → 2026-12-17 292（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `b7b02f77c541` · [字段定义](../../DATASET.md)*
