# rekursiv-ai/configgle

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/rekursiv-ai/configgle) · [官网](https://rekursiv.ai) · 组织维护

**为 ML 实验提供类型安全的层级配置与依赖注入的 Python 库**

基于纯 Python dataclass 工厂方法实现实验配置的层级化组织：嵌套 Config 类经 `make()` 实例化为对象，支持 finalize 前后两阶段的子配置级联、update 批量变更、copy_tree 半深拷贝、serialize/deserialize 往返（保留 DAG 共享与循环）、CLI 覆盖与 argparse 启动器，以及面向 ty/basedpyright/pyrefly 的类型推断适配。面向写深度学习/机器学习实验代码的开发者，Apache-2.0 许可，要求 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌套 dataclass Config + make() 工厂的类型安全层级配置
- serialize/deserialize 保留嵌套类、多态槽位与 DAG 共享结构
- PATH=VALUE 形式的 CLI 覆盖，字段校验与类型转换
- @autofig 从 __init__ 自动生成 Config

## 适用场景

- 管理深度学习实验的多层级超参配置
- 让实验脚本以函数微调基线配置的方式复用
- 把配置序列化后写入 JSON/YAML/W&B 等记录
- 通过命令行 --override 修改嵌套字段运行实验

## 场景标签

 · 领域:机器学习工程/开发工具

## 证据(README 行号)

> L9: Type-safe hierarchical experiment configuration using pure Python dataclass factories and dependency injection.
> L19: Hierarchical experiment configuration using pure Python dataclasses with typed
> L20: factory methods, covariant protocols, inheritance support, and tooling for

## 星数曲线

```mermaid
xychart-beta
    title "rekursiv-ai/configgle 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bd6dc16a9389` · [字段定义](../../DATASET.md)*
