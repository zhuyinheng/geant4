# 02 — Source 模块逐一解析

> **路径**: `geant4/source/`
> 每个模块遵循相同的目录结构：`include/`（头文件）+ `src/`（实现）+ `sources.cmake`（文件列表）

---

## 模块一览

```
source/
├── analysis/           ← 数据输出（CSV/ROOT/HDF5/XML）
├── digits_hits/        ← 探测器响应
├── error_propagation/  ← 误差分析（Geant4e）
├── event/              ← 事件管理
├── externals/          ← 捆绑外部库
├── g3tog4/             ← Geant3 兼容转换器
├── geometry/           ← 3D 几何体系
├── global/             ← 基础设施
├── graphics_reps/      ← 可视化几何表示
├── intercoms/          ← UI 命令系统
├── interfaces/         ← UI 驱动实现
├── materials/          ← 材料定义
├── parameterisations/  ← 快速模拟参数化
├── particles/          ← 粒子定义
├── persistency/        ← 几何 I/O
├── physics_lists/      ← 预定义物理配置
├── processes/          ← 物理过程（最大模块）
├── readout/            ← 读出电子学模拟
├── run/                ← 运行管理
├── track/              ← 径迹表示
├── tracking/           ← 径迹传播算法
└── visualization/      ← 图形输出
```

---

## 详细解析

### `global/` — 基础设施

Geant4 的最底层，所有其他模块都依赖它。

```
global/
├── HEPGeometry/    ← G4ThreeVector, G4RotationMatrix（来自 CLHEP）
├── HEPNumerics/    ← 数值积分、多项式求解、统计分析
├── HEPRandom/      ← 随机数引擎（Ranlux, MersenneTwister 等）
└── management/     ← 全局常量、单位系统、G4Exception
```

**关键类**:
- `G4SystemOfUnits` — 单位宏（`MeV`, `cm`, `deg` 等）
- `G4PhysicalConstants` — 物理常量（`c_light`, `Avogadro` 等）
- `G4Exception` — 统一的异常/错误处理机制

---

### `externals/` — 捆绑第三方库

| 子目录 | 库 | 用途 |
|--------|-----|------|
| `clhep/` | CLHEP | HEP 数学：向量、矩阵、旋转 |
| `expat/` | expat | XML 解析（GDML 几何描述） |
| `g4tools/` | g4tools | 直方图分析 + 可视化工具 |
| `ptl/` | PTL | 并行任务库（线程池） |
| `zlib/` | zlib | 数据压缩 |

---

### `geometry/` — 3D 几何体系

最复杂的模块之一，分为 7 个子模块：

```
geometry/
├── biasing/       ← 几何重要性偏置
├── divisions/     ← 参数化几何（G4PVDivision）
├── magneticfield/ ← 磁场集成（RungeKutta 步进）
├── management/    ← 几何注册与管理
├── navigation/    ← 几何导航算法（核心：G4Navigator）
├── solids/
│   ├── Boolean/   ← 布尔运算体（并、交、差）
│   ├── CSG/       ← 基本几何体（Box、Sphere、Tubs、Cons 等）
│   └── specific/  ← 特殊形状（TRD、Polycone、Polyhedra 等）
└── volumes/       ← 逻辑体 + 物理体 + 装配体
```

**三层几何抽象**（必须理解）:

```
G4VSolid          ← 纯几何形状（有无材料均可）
    ↓ 绑定材料
G4LogicalVolume   ← 逻辑体 = 形状 + 材料 + 物理过程
    ↓ 放置到空间
G4VPhysicalVolume ← 物理体 = 逻辑体 + 位置 + 旋转（可多次放置同一逻辑体）
```

---

### `materials/` — 材料定义

```cpp
// 典型用法：使用 NIST 数据库
G4NistManager* nist = G4NistManager::Instance();
G4Material* water = nist->FindOrBuildMaterial("G4_WATER");
G4Material* air   = nist->FindOrBuildMaterial("G4_AIR");
G4Material* tissue = nist->FindOrBuildMaterial("G4_A-150_TISSUE");
```

内置材料库包含 300+ 种 NIST 标准材料。也可手动定义自定义材料（指定元素组成、密度、温度）。

---

### `particles/` — 粒子定义

```
particles/
├── adjoint/     ← 伴随粒子（逆 Monte Carlo 用）
├── bosons/      ← 规范玻色子（光子、W±、Z、Higgs、胶子）
├── hadrons/
│   ├── mesons/  ← 介子（π、K、η 等）
│   └── baryons/ ← 重子（质子、中子、Λ 等）
├── leptons/     ← 轻子（e、μ、τ 及各代中微子）
├── shortlived/  ← 短寿命共振态
└── management/  ← G4ParticleTable（粒子注册中心）
```

每种粒子是一个**单例**（`G4ParticleDefinition`），包含质量、电荷、自旋、寿命等属性。

---

### `processes/` — 物理过程（最大模块）

#### 电磁过程 (`electromagnetic/`)

```
electromagnetic/
├── standard/     ← 标准 EM（电子、正电子、光子）
├── lowenergy/    ← 低能 EM（Livermore、Penelope 模型）
├── muons/        ← μ 子专用过程
├── highenergy/   ← 高能 EM
├── xrays/        ← X 射线（过渡辐射、同步辐射）
├── dna/          ← Geant4-DNA（细胞级损伤模拟）
├── adjoint/      ← 伴随 EM
├── polarisation/ ← 极化粒子过程
├── pii/          ← 光子探测器界面
└── utils/        ← 共享工具
```

#### 强子过程 (`hadronic/`)

23 个独立物理模型，按能量区间和反应类型选择：

| 模型目录 | 物理模型 | 适用能量 |
|---------|---------|---------|
| `cascade/` | BERT（Bertini 级联） | < 10 GeV |
| `binary_cascade/` | BIC（二元级联） | < 10 GeV |
| `inclxx/` | INCL++（李日金级联） | < 3 GeV |
| `parton_string/` | FTF/QGS（弦模型） | > 3 GeV |
| `de_excitation/` | 核退激（Fermi Break-up、蒸发） | 所有能量 |
| `radioactive_decay/` | 放射性衰变 | 低能 |
| `particle_hp/` | 高精度中子（ENDF/B 数据库） | < 20 MeV |
| `abla/` | ABLA07（裂变/蒸发） | 中能 |
| `qmd/` | QMD 量子分子动力学 | 中能 |

---

### `run/` — 运行管理

```
run/
├── G4RunManager.cc           ← 串行运行管理器
├── G4MTRunManager.cc         ← 多线程运行管理器
├── G4TaskRunManager.cc       ← 任务并行运行管理器
├── G4RunManagerFactory.cc    ← 工厂方法（推荐入口）
├── G4WorkerRunManager.cc     ← 工作线程管理器（MT 模式）
└── G4Run.cc                  ← 单次 Run 的数据容器
```

**MT 模式下的数据共享策略**：
- 几何、材料、物理过程定义 → **在主线程初始化后只读共享**
- 每个 worker 线程 → **独立的随机数序列 + 独立的 G4Track/G4Step**
- 用户动作对象 → **每个 worker 线程各一份**（通过 `ActionInitialization::Build()` 创建）

---

### `event/` — 事件管理

```
event/
├── G4Event.cc               ← 事件数据容器
├── G4EventManager.cc        ← 事件循环控制器
├── G4StackManager.cc        ← 粒子栈管理（优先级队列）
├── G4ParticleGun.cc         ← 简单粒子枪（单粒子、固定方向）
└── G4GeneralParticleSource/ ← GPS（通用粒子源，支持分布采样）
```

---

### `tracking/` — 径迹传播

核心是 `G4SteppingManager`，执行**步进算法**：

```
每一步（Step）：
  1. 问所有物理过程：你的相互作用长度是多少？
  2. 取最小值 → 确定步长
  3. 同时比较几何边界距离
  4. 取几何边界和物理过程中的较小值 → 实际步长
  5. 执行该步（更新位置、能量）
  6. 调用 UserSteppingAction()
  7. 产生次级粒子 → 压入粒子栈
  8. 重复直到粒子停止/离开世界
```

---

### `analysis/` — 数据输出

支持 4 种输出格式，API 完全相同（工厂模式切换）：

```cpp
auto analysisManager = G4AnalysisManager::Instance();
analysisManager->SetDefaultFileType("root"); // 或 "csv", "hdf5", "xml"
analysisManager->OpenFile("output");

// 创建直方图
G4int hId = analysisManager->CreateH1("dose", "Energy deposit", 100, 0., 100.*MeV);
// 填充
analysisManager->FillH1(hId, edep);
// 保存
analysisManager->Write();
```

---

### `physics_lists/` — 预定义物理配置

```
physics_lists/
├── builders/      ← 单一过程构建器（如 G4EmStandardPhysics）
├── constructors/  ← 过程组构造器（如 PhysicsConstructorEM）
│   ├── decay/
│   ├── electromagnetic/
│   ├── hadron_elastic/
│   ├── hadron_inelastic/
│   ├── ions/
│   └── ...
└── lists/         ← 完整物理列表（组合多个构造器）
    ├── FTFP_BERT  ← FTF 弦模型 + Bertini 级联（LHC 标准）
    ├── QBBC       ← 四种强子模型（通用）
    ├── QGSP_BERT  ← QGS 弦模型 + Bertini（高能）
    └── ...
```

**选择物理列表的原则**：
- `FTFP_BERT` → LHC 实验标准选择
- `QBBC` → 通用医学/工业应用
- `QGSP_BERT` → 强子物理研究

---

### `visualization/` — 图形后端

12 种可视化驱动，编译时按需开启：

| 驱动 | 编译选项 | 特点 |
|------|---------|------|
| OpenGL | `GEANT4_USE_OPENGL_X11` 或 Qt | 实时 3D 显示 |
| Qt/OpenGL | `GEANT4_USE_QT` | 带 GUI 控制面板 |
| VTK | `GEANT4_USE_VTK` | 高质量科学可视化 |
| RayTracer | 始终可用 | 软件光线追踪 |
| VRML | 始终可用 | 输出 VRML 文件 |
| ToolsSG | 始终可用 | 基于 g4tools 的场景图 |

---

### `persistency/` — 几何 I/O

```
persistency/
├── gdml/    ← GDML（Geometry Description Markup Language）
│             读写 XML 格式的几何描述文件
├── ascii/   ← 纯文本几何导出
└── mctruth/ ← MC truth 信息存储接口
```

**GDML** 是最重要的子模块，允许将几何定义存储为 XML 并在不同应用间共享：
```xml
<!-- 典型 GDML 文件片段 -->
<box name="WorldBox" x="100" y="100" z="100" lunit="cm"/>
```

---

### `intercoms/` — UI 命令系统

Geant4 的宏（`.mac`）语言基础：

```
G4UImanager::GetUIpointer()->ApplyCommand("/run/beamOn 100")
                                           ↑
                             这就是宏文件中的一行命令
```

每个命令都是一个 `G4UIcommand` 对象，通过 `G4UImessenger` 注册到命令树。
用户可以用 `G4GenericMessenger` 快速为自己的类添加 UI 命令。
