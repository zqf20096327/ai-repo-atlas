# rabeloivan/claudenette

⭐ 11 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/rabeloivan/claudenette) · 个人维护

**42 学校 Piscine 与 Common Core 项目 42 个作业的本地测试器**

面向 42 学校学生的非官方本地测试工具，在项目目录内运行，模拟 Moulinette 检查项：norminette 规范、禁用函数、提交文件与代码行为。区别于输出比对，它将 C 函数编译进自建测试程序直接调用（含边界情况、NULL 指针、分配失败与内存泄漏），Python 模块则直接导入调用。覆盖 42 个 Piscine 与 Common Core 项目，提供 --compact 摘要、详细/逐例输出、过滤参数与 Tab 补全。安装仅需 git clone 加 install.py，依赖装入独立目录，无需 sudo。多个 Milestone 项目标记为 preview，作者声明未经真实评分提交验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 42 个 Piscine 与 Common Core 项目的本地测试
- C 项目编译为自建测试程序直接调用，含内存泄漏与失败分配检查
- 支持 --compact 摘要、子串过滤、Tab 补全与三种 shell 别名
- 安装依赖隔离在 ~/claudenette/.deps/，无需 sudo

## 适用场景

- 提交作业前检查 norminette 错误、缺失文件、空字符串崩溃和 malloc 泄漏
- libft/ft_printf/get_next_line 等核心项目的逐函数测试
- Born2beroot 在 VM 内用 sudo 检查 SSH、防火墙、密码策略等配置
- Python 模块用 flake8/mypy 加直接函数调用做提交前自测

## 场景标签

 · 领域:教育/开发测试工具

## 证据(README 行号)

> L3: A local tester for 42 projects. Run it inside your project directory and it checks
> L7: Claudenette is a test harness, not just an output diff. For C projects it compiles
> L12: Made by a 42 student, for 42 students.

## 星数曲线

```mermaid
xychart-beta
    title "rabeloivan/claudenette 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6 --> 12
    line [7, 8, 9, 10, 11, 11]
```

2026-12-05 7 → 2026-12-23 11（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `c4fa461c8e24` · [字段定义](../../DATASET.md)*
