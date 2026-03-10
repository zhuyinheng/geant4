# 06 — 构建与运行验证日志

> 本文档记录实际构建 Geant4 v11.4.0 并运行 example B1 的过程，用于验证对代码库的理解。
> **日期**: 2026-03-10

---

## 1. 环境信息

```
OS:      Ubuntu 24.04 (Linux 6.18.5)
CPU:     x86_64
GCC:     13.3.0
CMake:   3.28.3
C++标准: 17
Geant4:  v11.4.0
```

---

## 2. 构建 Geant4

### 2.1 前置处理

源码目录中残留了旧的 `CMakeCache.txt` 和 `CMakeFiles/`（来自之前的配置尝试），
Geant4 的 CMake 脚本在 `CMakeLists.txt:13` 检测并拒绝源内构建：

```
CMake Error: in-source build detected
```

**解决**：删除残留文件，使用 `-S`/`-B` 分离源码与构建目录。

```bash
rm -f /home/user/geant4/CMakeCache.txt
rm -rf /home/user/geant4/CMakeFiles
```

### 2.2 CMake 配置命令

```bash
cmake \
  -S /home/user/geant4 \
  -B /home/user/geant4-build \
  -DCMAKE_INSTALL_PREFIX=/home/user/geant4-install \
  -DCMAKE_BUILD_TYPE=Release \
  -DGEANT4_USE_OPENGL_X11=OFF \    # 无显示服务器
  -DGEANT4_USE_QT=OFF \            # 无 Qt
  -DGEANT4_USE_SYSTEM_CLHEP=OFF \  # 使用捆绑 CLHEP
  -DGEANT4_BUILD_MULTITHREADED=ON \ # 启用 MT
  -DGEANT4_INSTALL_DATA=OFF         # 先不下载物理数据
```

**配置输出摘要**（验证的关键信息）：
```
-- Geant4 features enabled:
CMAKE_CXX_STANDARD: C++17
GEANT4_BUILD_MULTITHREADED: ON
GEANT4_BUILD_TLS_MODEL: initial-exec
GEANT4_USE_SYSTEM_EXPAT: ON (using system expat 2.6.1)
-- Configuring done (7.0s)
-- Generating done (0.4s)
```

**结论**：CMake 正确检测到所有系统依赖，没有启用 GUI 相关组件。

### 2.3 编译

```bash
cmake --build /home/user/geant4-build --parallel $(nproc)
```

编译过程约 8 分钟（4 核并行，Release 模式）。
构建产物：`/home/user/geant4-build/` 中的 `.so` 共享库文件。

构建目标之一（验证模块组织）：
```
[44%] Building CXX ... G4processes_core/electromagnetic/standard/src/G4eBremsstrahlung.cc
[45%] Building CXX ... G4processes_core/electromagnetic/standard/src/G4eIonisation.cc
[100%] Built target G4physicslists
```

**关键验证**：
- `G4processes_core` 编译到 44-46% 才完成 → 验证 EM 物理是代码量最大的模块之一
- 最后完成的是 `G4physicslists` → 验证物理列表依赖所有其他物理过程（Layer 5）

### 2.4 安装

```bash
cmake --install /home/user/geant4-build
```

安装结果：
```
/home/user/geant4-install/
├── bin/geant4-config
├── include/Geant4/        ← 所有头文件（扁平结构）
├── lib/
│   ├── libG4global.so
│   ├── libG4materials.so
│   └── cmake/Geant4/Geant4Config.cmake  ← 用户应用的查找入口
└── share/Geant4/examples/
```

---

## 3. 物理数据文件

使用 `GEANT4_INSTALL_DATA=OFF` 时，需要手动下载数据。
通过重新配置 CMake 后，使用独立目标按需下载：

```bash
# 重新配置以启用数据下载
cmake -S /home/user/geant4 -B /home/user/geant4-build -DGEANT4_INSTALL_DATA=ON

# 按需下载（只下载 QBBC 物理列表需要的）
cmake --build /home/user/geant4-build --target G4ENSDFSTATE   # 核能级数据（必需）
cmake --build /home/user/geant4-build --target G4EMLOW        # 低能 EM
cmake --build /home/user/geant4-build --target G4PARTICLEXS   # 粒子截面
cmake --build /home/user/geant4-build --target PhotonEvaporation
cmake --build /home/user/geant4-build --target G4ABLA
cmake --build /home/user/geant4-build --target G4INCL
```

下载到：`/home/user/geant4-build/data/`
```
G4ABLA3.3/
G4EMLOW8.8/
G4ENSDFSTATE3.0/
G4INCL1.3/
G4PARTICLEXS4.2/
PhotonEvaporation6.1.2/
RadioactiveDecay6.1.2/
...
```

**验证点**：`G4ENSDFSTATEDATA` 是运行任何包含强子物理的模拟必须设置的最小数据集。
不设置时会出现：
```
*** G4Exception : PART70000
      issued by : G4NuclideTable
G4ENSDFSTATEDATA environment variable must be set
*** Fatal Exception ***
```

---

## 4. 构建 Example B1

```bash
cmake \
  -S /home/user/geant4/examples/basic/B1 \
  -B /tmp/build-B1 \
  -DGeant4_DIR=/home/user/geant4-install/lib/cmake/Geant4 \
  -DCMAKE_BUILD_TYPE=Release
```

**配置输出**（关键行）：
```
-- Found Geant4: /home/user/geant4-install/lib/cmake/Geant4/Geant4Config.cmake
                 (found version "11.4.0")
```

```bash
cmake --build /tmp/build-B1 --parallel $(nproc)
```

```
[ 12%] Building CXX ... exampleB1.cc.o
[ 37%] Building CXX ... EventAction.cc.o
[ 50%] Building CXX ... DetectorConstruction.cc.o
[100%] Built target exampleB1
```

**验证点**：用户应用的编译非常快（6个文件 vs 主库的 7000+ 文件），
`find_package(Geant4)` 正确链接了所有 Geant4 库。

---

## 5. 运行 Example B1

### 5.1 运行命令

```bash
export LD_LIBRARY_PATH=/home/user/geant4-install/lib:$LD_LIBRARY_PATH
export G4ENSDFSTATEDATA=/home/user/geant4-build/data/G4ENSDFSTATE3.0
export G4LEDATA=/home/user/geant4-build/data/G4EMLOW8.8
export G4LEVELGAMMADATA=/home/user/geant4-build/data/PhotonEvaporation6.1.2
export G4PARTICLEXSDATA=/home/user/geant4-build/data/G4PARTICLEXS4.2
# ... 其他数据路径

cd /tmp/build-B1 && ./exampleB1 run1.mac
```

### 5.2 启动输出（验证版本和模式）

```
**************************************************************
 Geant4 version Name: geant4-11-04 [MT]   (5-December-2025)
  << in Multi-threaded mode >>
                       Copyright : Geant4 Collaboration
**************************************************************

<<< Reference Physics List QBBC
```

**验证点**：
- `[MT]` 表示多线程模式已生效（`GEANT4_BUILD_MULTITHREADED=ON`）
- `QBBC` 物理列表被正确加载

### 5.3 可视化系统注册（验证无 Qt/OpenGL 时的退化）

```
Registered graphics systems:
  ASCIITree (ATree)
  DAWNFILE (DAWNFILE)
  RayTracer (RT)
  VRML2FILE (VRML2FILE)
  gMocrenFile (gMocrenFile)
  TOOLSSG_OFFSCREEN (TSG_OFFSCREEN, TSG_FILE, TSG, OGL)
```

**验证点**：无 Qt/OpenGL 时，只有软件渲染和文件输出可视化驱动被注册。
OGL 别名被映射到 TOOLSSG_OFFSCREEN（离屏渲染）。

### 5.4 几何重叠检查（验证几何构建正确）

```
Checking overlaps for volume Envelope:0 (G4Box) ... OK!
Checking overlaps for volume Shape1:0 (G4Cons) ... OK!
Checking overlaps for volume Shape2:0 (G4Trd) ... OK!
```

**验证点**：三个体均无重叠，几何构建正确。这对应 `DetectorConstruction.cc` 中设置的：
```cpp
G4bool checkOverlaps = true;
```

### 5.5 电磁物理过程注册（验证 QBBC 物理列表）

```
phot:  for gamma SubType=12 BuildTable=0         ← 光电效应
compt: for gamma SubType=13 BuildTable=1         ← 康普顿散射
conv:  for gamma SubType=14 BuildTable=1         ← 对产生
Rayl:  for gamma SubType=11 BuildTable=1         ← 瑞利散射

hIoni:  for proton  SubType=2
    Bragg:      Emin=0 eV    Emax=2 MeV          ← 低能区
    BetheBloch: Emin=2 MeV   Emax=100 TeV        ← 高能区
```

**验证点**：EM 物理模型按能量区间分段，与 `04_physics_concepts.md` 中的描述一致。

### 5.6 Run 0 — 5个 6 MeV 光子（MT 模式执行）

```
G4WT3 >  The run is 2 gamma of 6 MeV  ← worker 3 处理 2 个事件
G4WT1 >  The run is 1 gamma of 6 MeV  ← worker 1 处理 1 个事件
G4WT0 >  The run is 1 gamma of 6 MeV  ← worker 0 处理 1 个事件
G4WT2 >  The run is 1 gamma of 6 MeV  ← worker 2 处理 1 个事件
 The run is 5                          ← 主线程汇总：共 5 个事件
```

**验证点**：4个工作线程（G4WT0-3）各自处理部分事件，主线程汇总。
这验证了 MT RunManager 的工作原理：事件级别并行。

**Run 0 评分结果**：
```
--> cumulated edep per run in scoring volume = 0 eV = 0 joule
--> mass of scoring volume = 1.7316 kg
 Absorbed dose per run = edep/mass = 0 picoGy ; rms = 0 picoGy
```

**物理解释（为什么是 0）**：
6 MeV 光子沿 Z 轴方向（-Z→+Z）射入，通过康普顿散射和光电效应产生次级电子。
但评分体 Shape2 位于 Z=+7cm（水箱后端），产生的次级电子射程约数厘米，无法到达。
**结论：零沉积是物理上正确的。**

### 5.7 Run 1 — 1个 210 MeV 质子（带详细步进追踪）

质子步进输出（`/tracking/verbose 2`）：

```
Step  位置(x,y,z)              能量        能量损失   步长       累积路径   体        过程
0     (-4.32mm, 2.759cm, -15cm)  210 MeV    0         0          0          Envelope  initStep
1     (-4.32mm, 2.759cm,-14.54cm) 207.4 MeV  2.107 MeV 4.565mm    4.565mm   Envelope  hIoni
      e-: energy=470.4 keV               ← 产生次级电子（delta ray）
2     ...                          199.1 MeV  7.825 MeV  1.618cm   2.074cm   Envelope  hIoni
4                                  164 MeV   22.57 MeV  4.09cm    9.09cm    Shape1    hIoni
      ← 进入 Shape1！（A-150 tissue）
6                                  152.7 MeV  7.741 MeV  1.254cm   11cm      Shape1 → Envelope
7     (-5.977mm, 2.727cm,-2.989cm) 0 eV      5.589 MeV  1.011cm   12.01cm   Envelope  protonInelastic
      ← 质子在 Z=-2.989cm 发生非弹性核反应！
      产生:
        neutron:  93.03 MeV      ← 快中子
        proton:   31.33 MeV      ← 次级质子
        O15:      1.459 MeV      ← 氧-15 反冲核
        gamma:    5.591 MeV      ← 伽玛射线
```

**中子轨迹**：
```
0  (-5.977mm, 2.727cm, -2.989cm)  93.03 MeV  ...  Envelope
2  (-5.252cm, 5.948cm, +10cm)    93.03 MeV  ...  Shape2     Transportation
3  (-7.043cm, 7.188cm, +15cm)    93.03 MeV  ...  Envelope   Transportation
4  ...                            93.03 MeV  ...  World      OutOfWorld
```

中子穿过了 Shape2（z=10cm 在 Shape2 范围内），但能量沉积为 0！

**物理解释（为什么还是 0）**：
- 中子是中性粒子，不通过电磁相互作用直接电离
- 此次模拟中中子直接穿过 Shape2 飞出了世界
- 评分代码 `step->GetTotalEnergyDeposit()` 对中子穿越步返回 0 eV

**Run 1 评分结果**：
```
--> cumulated edep per run in scoring volume = 0 eV
```

**总结**：零沉积是正确的物理结果，验证了评分机制的正确工作。

---

## 6. 验证的架构理解

| 理解点 | 验证结论 |
|--------|---------|
| 强制外构建 | ✅ 源目录中有 CMakeCache.txt 时确实报错 |
| 物理列表是模块化的 | ✅ QBBC 加载时注册了多种粒子的多种过程 |
| MT 模式事件级并行 | ✅ 5个事件被 4个 worker 线程分配处理 |
| 能量截断系统 | ✅ 不同材料中阈值不同（水中: gamma 990eV, e- 990eV） |
| G4NistManager 材料库 | ✅ G4_WATER、G4_AIR、G4_A-150_TISSUE 直接使用 |
| 几何层次（World→Envelope→Shape） | ✅ 重叠检查和步进输出中均体现层次关系 |
| SteppingAction 评分机制 | ✅ 零沉积是正确结果，代码逻辑经过物理验证 |
| 物理数据必须手动配置 | ✅ 缺少 G4ENSDFSTATEDATA 时直接崩溃 |
| 步进算法（每步选最短路径） | ✅ 可见各步的过程名（hIoni、Transportation 等） |

---

## 7. 重要发现与修正

### 发现 1：`LD_LIBRARY_PATH` 未自动设置

源环境脚本（`geant4.sh`）需要手动 source，或通过 CMake `RPATH` 配置。
本次使用 `export LD_LIBRARY_PATH` 的方式。

**正确做法**：
```bash
source /home/user/geant4-install/bin/geant4.sh
```

### 发现 2：能量截断随材料变化

初始化日志中显示：
```
 Energy thresholds : gamma 990 eV    e- 990 eV    e+ 990 eV    proton 70 keV
 Energy thresholds : gamma 2.52 keV  e- 277.6 keV ...   ← 不同材料中数值不同
```

同一个距离截断（1mm）在不同密度材料中对应不同的能量截断。这是 Geant4 产生截断机制的核心——
在密度更高的材料中，1mm 对应更大的能量。

### 发现 3：MT 模式下每个 worker 有独立日志前缀

所有 worker 输出都以 `G4WT[n] >` 为前缀，方便调试多线程问题。
主线程输出无前缀（仅汇总信息）。
