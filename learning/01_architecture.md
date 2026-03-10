# 01 — Geant4 高层架构

## 1. 什么是 Geant4

Geant4 是一套用 C++17 编写的 **Monte Carlo 粒子物理模拟工具包**，由 CERN 等机构联合维护。
核心用途：模拟粒子（质子、光子、电子、中子…）在物质中传播时发生的所有物理过程。

应用领域：
- 高能物理探测器（LHC 实验）
- 医学物理（放疗剂量、PET 扫描器）
- 空间辐射防护
- 核工业

---

## 2. 顶层目录结构

```
geant4/
├── source/          ← 24 个核心模块（约 7100 个源文件）
├── examples/        ← 三级示例（basic 5个 / extended 24类 / advanced 38+个）
├── cmake/           ← 构建基础设施（60+ CMake 模块）
├── config/          ← 遗留 GNU Make 支持
├── environments/    ← 外部环境说明文档
├── packaging/       ← 打包脚本
├── ReleaseNotes/    ← 完整版本历史
├── CMakeLists.txt   ← 根构建入口（要求 CMake ≥ 3.16）
├── README.rst
├── CONTRIBUTING.rst
└── CITATION.cff
```

---

## 3. 依赖层次（5层）

Geant4 的 24 个模块按依赖关系分为 5 层，**高层依赖低层，反向不允许**。

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 5 — 用户界面 & 输出                                    │
│  intercoms  interfaces  visualization  analysis  persistency │
│  physics_lists                                               │
├─────────────────────────────────────────────────────────────┤
│  Layer 4 — 模拟管理                                          │
│  run  event  tracking  digits_hits  readout                  │
├─────────────────────────────────────────────────────────────┤
│  Layer 3 — 物理过程                                          │
│  processes/electromagnetic  processes/hadronic               │
│  processes/optical  processes/decay  processes/transportation│
│  processes/biasing  processes/scoring  parameterisations     │
├─────────────────────────────────────────────────────────────┤
│  Layer 2 — 核心物理对象                                      │
│  materials  particles  geometry  track  graphics_reps        │
├─────────────────────────────────────────────────────────────┤
│  Layer 1 — 基础设施                                          │
│  global  externals                                            │
└─────────────────────────────────────────────────────────────┘
```

### Layer 1 — 基础设施

| 模块 | 关键类 / 功能 |
|------|--------------|
| `global/` | 基础类型定义、物理常量、HEP 数学库、随机数引擎 |
| `externals/` | 捆绑的第三方库：CLHEP、expat、g4tools、PTL、zlib |

### Layer 2 — 核心物理对象

| 模块 | 关键类 |
|------|--------|
| `materials/` | `G4Material`, `G4Element`, `G4NistManager` |
| `particles/` | `G4ParticleDefinition`, `G4ParticleTable` |
| `geometry/` | `G4Box`, `G4LogicalVolume`, `G4PVPlacement`, `G4Navigator` |
| `track/` | `G4Track`, `G4DynamicParticle` |

### Layer 3 — 物理过程

| 子模块 | 说明 |
|--------|------|
| `electromagnetic/` | 电离、轫致辐射、对产生、康普顿散射 |
| `hadronic/` | 核反应，包含 **23 个独立物理模型** |
| `optical/` | 切伦科夫辐射、闪烁、光子传输 |
| `decay/` | 粒子衰变链 |
| `transportation/` | 粒子在几何体中的穿越 |
| `biasing/` | 方差减小（重要性权重） |

### Layer 4 — 模拟管理

| 模块 | 关键类 |
|------|--------|
| `run/` | `G4RunManager`, `G4MTRunManager`, `G4TaskRunManager` |
| `event/` | `G4EventManager`, `G4Event`, `G4ParticleGun` |
| `tracking/` | `G4SteppingManager`（核心步进算法） |
| `digits_hits/` | 探测器响应、击中评分 |

### Layer 5 — 用户界面

| 模块 | 作用 |
|------|------|
| `intercoms/` | 命令行 UI 系统（`G4UImanager`, `G4UIcommand`） |
| `interfaces/` | UI 驱动：Qt、Motif/Xm、Win32、X11 |
| `visualization/` | 12 种图形后端：OpenGL、VTK、VRML、RayTracer… |
| `analysis/` | 输出格式：CSV、ROOT、HDF5、XML |
| `physics_lists/` | 预定义物理配置（FTFP_BERT、QBBC 等） |

---

## 4. 核心运行流程

一次 Geant4 模拟遵循固定的**初始化 → 事件循环 → 清理**流程：

```
main()
  │
  ├─ 创建 RunManager
  │   └─ G4RunManagerFactory::CreateRunManager(Default|MT|TBB)
  │
  ├─ 注册三大强制初始化类
  │   ├─ SetUserInitialization(DetectorConstruction)  ← 几何 + 材料
  │   ├─ SetUserInitialization(PhysicsList)           ← 物理过程
  │   └─ SetUserInitialization(ActionInitialization)  ← 用户动作
  │
  ├─ /run/initialize   ← 触发内核初始化（建立几何、粒子、过程表）
  │
  └─ /run/beamOn N     ← 循环 N 个事件
       │
       └─ 每个事件:
           ├─ PrimaryGeneratorAction::GeneratePrimaries()  ← 生成初始粒子
           └─ 步进循环 (G4SteppingManager):
               ├─ 找到下一步的边界或物理过程
               ├─ 调用相关物理过程
               ├─ 调用 UserSteppingAction() (用户钩子)
               └─ 重复直到粒子停止/离开世界
```

---

## 5. 三类 RunManager

用户可根据需要在运行时选择：

| 类型 | 类名 | 特点 |
|------|------|------|
| 串行 | `G4RunManager` | 单线程，调试首选 |
| 多线程 | `G4MTRunManager` | 共享几何/材料，worker 线程并行运行事件 |
| 任务并行 | `G4TaskRunManager` | 基于任务队列（PTL），动态负载均衡，TBB 可选 |

```cpp
// 自动选择最佳模式
auto rm = G4RunManagerFactory::CreateRunManager(G4RunManagerType::Default);
```

---

## 6. 用户钩子体系

Geant4 通过**虚函数重写**允许用户注入逻辑，而不修改任何框架代码：

```
G4VUserDetectorConstruction   → 定义几何/材料
G4VUserPhysicsList            → 选择物理过程
G4VUserActionInitialization   → 注册所有用户动作
  ├─ G4VUserPrimaryGeneratorAction  → 生成初始粒子
  ├─ G4UserRunAction               → Run 开始/结束回调
  ├─ G4UserEventAction             → Event 开始/结束回调
  ├─ G4UserSteppingAction          → 每步回调（最常用于评分）
  └─ G4UserTrackingAction          → Track 开始/结束回调
```

**这是 Geant4 最重要的扩展机制**：用户只需继承相应虚基类并重写回调方法。

---

## 7. 命名规范

| 前缀/模式 | 含义 |
|-----------|------|
| `G4` | 所有 Geant4 公开类 |
| `G4V...` | 虚（抽象）基类，用户必须继承（Virtual） |
| `G4VUser...` | 用户必须提供的虚基类 |
| `.hh` | C++ 头文件（非 `.h`） |
| `.cc` | C++ 实现文件（非 `.cpp`） |
| `//....oooOO0OOooo...` | 代码分隔符（Geant4 代码风格标识） |
