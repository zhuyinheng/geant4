# 03 — CMake 构建体系

## 1. 构建系统概览

Geant4 使用 **CMake ≥ 3.16** 作为唯一官方构建系统（GNU Make 支持已被废弃，仅 `config/` 目录保留历史文件）。

```
cmake/
└── Modules/    ← 60+ 自定义 CMake 模块
    ├── G4CMakeMain.cmake          ← 主入口，引导整个配置过程
    ├── G4CMakeSettings.cmake      ← 核心构建设置
    ├── G4BuildSettings.cmake      ← 编译器/平台配置
    ├── G4CMakeUtilities.cmake     ← 工具函数
    ├── G4DeveloperAPI.cmake       ← 模块定义 API（最重要，58KB）
    ├── G4DatasetDefinitions.cmake ← 物理数据文件管理
    ├── G4InstallDirs.cmake        ← 安装路径规则
    ├── G4CTest.cmake              ← CTest 集成
    ├── FindTBB.cmake              ← Intel TBB 查找器
    ├── FindHepMC.cmake            ← HepMC 查找器
    ├── FindPythia8.cmake          ← Pythia8 查找器
    └── ...（其他 Find*.cmake）
```

---

## 2. 强制外构建（Out-of-Source Build）

Geant4 在 `CMakeLists.txt:13` 处**强制检测**并拒绝源内构建：

```cmake
# CMakeLists.txt (简化)
if(CMAKE_SOURCE_DIR STREQUAL CMAKE_BINARY_DIR)
  message(FATAL_ERROR "in-source build detected")
endif()
```

**正确的构建方式**：

```bash
# 方式 1：-S/-B 分离
cmake -S /path/to/geant4 -B /path/to/build [选项]

# 方式 2：在 build 目录内运行
mkdir build && cd build
cmake /path/to/geant4 [选项]
```

---

## 3. 常用 CMake 选项

### 必选
```cmake
CMAKE_INSTALL_PREFIX    ← 安装路径（默认 /usr/local）
CMAKE_BUILD_TYPE        ← Debug | Release | RelWithDebInfo
```

### 功能开关（本次构建使用的选项）
```cmake
GEANT4_BUILD_MULTITHREADED=ON   ← 启用多线程支持（推荐）
GEANT4_USE_OPENGL_X11=OFF       ← 关闭 OpenGL（无 X11 时必须关）
GEANT4_USE_QT=OFF               ← 关闭 Qt GUI
GEANT4_USE_SYSTEM_CLHEP=OFF     ← 使用捆绑的 CLHEP（避免版本冲突）
GEANT4_INSTALL_DATA=OFF         ← 不自动下载物理数据（需手动管理）
```

### 可选功能
```cmake
GEANT4_USE_VTK=ON               ← VTK 可视化
GEANT4_USE_SYSTEM_EXPAT=ON      ← 使用系统 expat（默认 ON）
GEANT4_BUILD_TLS_MODEL          ← 线程本地存储模型（默认 initial-exec）
```

---

## 4. 模块定义 API

每个源码模块通过 `G4DeveloperAPI.cmake` 中定义的函数进行注册：

```cmake
# 典型的 sources.cmake 结构（以 geometry/volumes 为例）
geant4_add_module(G4volumes
  PUBLIC_HEADERS
    G4LogicalVolume.hh
    G4VPhysicalVolume.hh
    G4PVPlacement.hh
    ...
  SOURCES
    G4LogicalVolume.cc
    G4VPhysicalVolume.cc
    G4PVPlacement.cc
    ...
)
```

然后在 `CMakeLists.txt` 中将模块聚合成库：

```cmake
# 典型的模块 CMakeLists.txt（简化）
geant4_add_category(G4geometry
  MODULES
    G4geomBiasing
    G4volumes
    G4navigation
    G4solids
    ...
)
```

---

## 5. 构建产物结构

```
geant4-install/
├── bin/
│   └── geant4-config      ← 查询 Geant4 编译/链接参数的工具
├── include/
│   └── Geant4/            ← 所有头文件（扁平结构）
├── lib/
│   ├── libG4global.so
│   ├── libG4materials.so
│   ├── libG4geometry.so
│   ├── libG4processes.so
│   ├── ...
│   └── cmake/
│       └── Geant4/
│           ├── Geant4Config.cmake         ← 用户应用查找 Geant4 的入口
│           ├── Geant4ConfigVersion.cmake
│           └── Geant4LibraryDepends.cmake
└── share/
    └── Geant4/
        ├── data/          ← 物理数据文件（若 GEANT4_INSTALL_DATA=ON）
        └── examples/      ← 示例副本
```

---

## 6. 用户应用的 CMakeLists.txt 模板

```cmake
cmake_minimum_required(VERSION 3.16)
project(MySimulation)

# 查找 Geant4（指定需要的组件）
find_package(Geant4 REQUIRED ui_all vis_all)
# 组件说明：
#   ui_all  = 所有 UI 驱动（Qt、Xm、tcsh…）
#   vis_all = 所有可视化驱动
# 最小化构建可以省略这些组件

# 包含 Geant4 CMake 工具（处理 USE_FILE）
include(${Geant4_USE_FILE})

# 收集源文件
file(GLOB sources src/*.cc)
file(GLOB headers include/*.hh)

# 构建可执行文件
add_executable(myApp myApp.cc ${sources} ${headers})
target_include_directories(myApp PRIVATE include)
target_link_libraries(myApp PRIVATE ${Geant4_LIBRARIES})
```

**关键点**：`find_package(Geant4)` 会设置 `Geant4_LIBRARIES`、`Geant4_INCLUDE_DIRS`、`Geant4_USE_FILE` 等变量。

---

## 7. 本次构建命令记录

```bash
# 配置（无 Qt/OpenGL，启用多线程）
cmake \
  -S /home/user/geant4 \
  -B /home/user/geant4-build \
  -DCMAKE_INSTALL_PREFIX=/home/user/geant4-install \
  -DCMAKE_BUILD_TYPE=Release \
  -DGEANT4_USE_OPENGL_X11=OFF \
  -DGEANT4_USE_QT=OFF \
  -DGEANT4_USE_SYSTEM_CLHEP=OFF \
  -DGEANT4_BUILD_MULTITHREADED=ON \
  -DGEANT4_INSTALL_DATA=OFF

# 构建（并行）
cmake --build /home/user/geant4-build --parallel $(nproc)

# 安装
cmake --install /home/user/geant4-build
```

---

## 8. 构建后配置环境

Geant4 安装后提供两种方式配置 shell 环境：

```bash
# 方式 1：source 环境脚本
source /home/user/geant4-install/bin/geant4.sh   # bash
source /home/user/geant4-install/bin/geant4.csh  # csh/tcsh

# 方式 2：在 CMake 中直接指定 Geant4_DIR
cmake -DGeant4_DIR=/home/user/geant4-install/lib/cmake/Geant4 ...
```

环境脚本主要设置：
- `G4...DATA` 环境变量 → 指向各物理数据文件目录
- `PATH` → 添加 Geant4 工具

---

## 9. 构建时间参考

| 配置 | 约需时间 |
|------|---------|
| 调试构建（Debug），单核 | ~60 分钟 |
| 发布构建（Release），单核 | ~40 分钟 |
| 发布构建，`$(nproc)` 并行 | ~10-20 分钟 |
| 仅重新编译修改的文件 | ~1-5 分钟 |
