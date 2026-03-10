# Geant4 代码库学习记录

> **版本**: Geant4 v11.4.0
> **学习日期**: 2026-03-10
> **目标**: 理解 Geant4 粒子物理模拟工具包的架构、组织方式和使用模式

---

## 目录

| 文件 | 内容 |
|------|------|
| [01_architecture.md](01_architecture.md) | 高层架构、模块依赖层次、核心设计模式 |
| [02_source_modules.md](02_source_modules.md) | 24个源码模块逐一解析 |
| [03_build_system.md](03_build_system.md) | CMake 构建体系详解 |
| [04_physics_concepts.md](04_physics_concepts.md) | 物理模型体系：EM、强子、粒子列表 |
| [05_example_B1_walkthrough.md](05_example_B1_walkthrough.md) | 最小示例 B1 逐行代码导读 |
| [06_build_and_run_log.md](06_build_and_run_log.md) | 实际构建与运行验证日志 |

---

## 快速地图

```
geant4/
├── source/          ← 核心 C++ 代码（24 个模块）
├── examples/        ← 参考实现（basic / extended / advanced 三级）
├── cmake/           ← CMake 构建基础设施（~60 个自定义模块）
├── config/          ← 遗留 GNU Make 配置
├── ReleaseNotes/    ← 版本历史 v4.9.3 → v11.4.0
├── learning/        ← 本学习记录（自添加）
└── CMakeLists.txt   ← 根构建配置
```

## 关键设计原则

1. **所有类以 `G4` 为前缀** — 例如 `G4Event`, `G4RunManager`, `G4VPhysicsList`
2. **头文件/实现分离** — `.hh` 在 `include/`，`.cc` 在 `src/`
3. **强制外构建（out-of-source build）** — CMake 在源目录内检测并报错
4. **模块化物理列表** — 可组合的构建器 + 构造器 → 预定义物理列表
5. **用户动作钩子系统** — 通过重写虚函数注入用户逻辑（无需修改框架代码）

## 学习路径建议

```
新手: examples/basic/B1 → 01_architecture.md → 05_example_B1_walkthrough.md
进阶: 02_source_modules.md → 04_physics_concepts.md → extended examples
深入: 03_build_system.md → source/processes/ → source/run/
```
