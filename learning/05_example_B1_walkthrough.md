# 05 — 示例 B1 逐行导读

> **路径**: `geant4/examples/basic/B1/`
> B1 是 Geant4 官方推荐的入门示例，也是最小完整模拟应用的模板。

---

## 1. 示例概述

B1 模拟一束粒子（默认为质子）射入包含两种几何体的水箱，统计能量沉积。

**物理场景**：
```
[粒子枪] → [水箱（envelope）]
               ├── 锥形体 Shape1（A-150 tissue 材料）
               └── 梯形体 Shape2（骨骼材料）← 评分体积
                    统计每个事件的能量沉积
```

---

## 2. 文件结构

```
examples/basic/B1/
├── exampleB1.cc              ← main() 入口
├── include/
│   ├── ActionInitialization.hh
│   ├── DetectorConstruction.hh
│   ├── EventAction.hh
│   ├── PrimaryGeneratorAction.hh
│   ├── RunAction.hh
│   └── SteppingAction.hh
├── src/
│   ├── ActionInitialization.cc
│   ├── DetectorConstruction.cc
│   ├── EventAction.cc
│   ├── PrimaryGeneratorAction.cc
│   ├── RunAction.cc
│   └── SteppingAction.cc
├── CMakeLists.txt
├── run1.mac     ← 批处理宏（6 MeV γ × 5 + 210 MeV 质子 × 1）
├── run2.mac     ← 另一批处理宏
└── init_vis.mac ← 交互模式初始化（含可视化）
```

---

## 3. `exampleB1.cc` — main() 解读

```cpp
int main(int argc, char** argv)
{
  // ① 检测是否交互模式（无参数 = 交互，有参数 = 批处理）
  G4UIExecutive* ui = nullptr;
  if (argc == 1) ui = new G4UIExecutive(argc, argv);

  // ② 创建 RunManager（Default = 有多线程支持则多线程，否则串行）
  auto runManager = G4RunManagerFactory::CreateRunManager(G4RunManagerType::Default);

  // ③ 注册三大强制初始化类（顺序不重要，RunManager 内部有依赖处理）
  runManager->SetUserInitialization(new DetectorConstruction());  // 几何
  runManager->SetUserInitialization(new QBBC);                    // 物理列表
  runManager->SetUserInitialization(new ActionInitialization());  // 用户动作

  // ④ 可视化管理器（即使不用可视化也可以初始化，不影响性能）
  auto visManager = new G4VisExecutive(argc, argv);
  visManager->Initialize();

  // ⑤ UI 管理器
  auto UImanager = G4UImanager::GetUIpointer();

  // ⑥ 批处理 vs 交互模式
  if (!ui) {
    // 批处理：执行宏文件
    UImanager->ApplyCommand("/control/execute " + G4String(argv[1]));
  } else {
    // 交互：初始化可视化 + 启动 UI
    UImanager->ApplyCommand("/control/execute init_vis.mac");
    ui->SessionStart();
    delete ui;
  }

  // ⑦ 清理（RunManager 会自动清理它管理的对象）
  delete visManager;
  delete runManager;
}
```

**要点**：
- `G4RunManagerType::Default` — 自动选择串行/多线程
- `QBBC` — 预定义物理列表，位于 `source/physics_lists/lists/`
- 三大初始化类通过 `SetUserInitialization()` 注册，**不需要自己 delete**

---

## 4. `DetectorConstruction.cc` — 几何构建解读

```cpp
G4VPhysicalVolume* DetectorConstruction::Construct()
{
  // ① 获取 NIST 材料管理器（单例）
  G4NistManager* nist = G4NistManager::Instance();

  // ② 定义材料（直接用 NIST 标准材料名）
  G4Material* env_mat    = nist->FindOrBuildMaterial("G4_WATER");
  G4Material* world_mat  = nist->FindOrBuildMaterial("G4_AIR");
  G4Material* shape1_mat = nist->FindOrBuildMaterial("G4_A-150_TISSUE");
  G4Material* shape2_mat = nist->FindOrBuildMaterial("G4_BONE_COMPACT_ICRU");

  // ③ 构建世界体（World）
  //    三层结构：Solid → LogicalVolume → PhysicalVolume
  auto solidWorld = new G4Box("World",
                              0.5*world_sizeXY, 0.5*world_sizeXY, 0.5*world_sizeZ);
  auto logicWorld = new G4LogicalVolume(solidWorld, world_mat, "World");
  auto physWorld  = new G4PVPlacement(
    nullptr,         // 无旋转
    G4ThreeVector(), // 位于原点
    logicWorld,
    "World",
    nullptr,         // 无母体（世界体没有母体）
    false, 0,
    checkOverlaps
  );

  // ④ 构建信封体（Envelope）并放入 World
  //    注意：母体是 logicWorld
  auto solidEnv  = new G4Box("Envelope", ...);
  auto logicEnv  = new G4LogicalVolume(solidEnv, env_mat, "Envelope");
  new G4PVPlacement(nullptr, G4ThreeVector(), logicEnv, "Envelope",
                    logicWorld, false, 0, checkOverlaps);
  //                                    ↑ 母体是 World 的逻辑体

  // ⑤ 构建 Shape1（锥形，G4Cons）并放入 Envelope
  auto solidShape1 = new G4Cons("Shape1",
    0, 2*cm,  // r_min_a, r_max_a（底面）
    0, 4*cm,  // r_min_b, r_max_b（顶面）
    3*cm,     // 半高
    0, 360*deg
  );
  auto logicShape1 = new G4LogicalVolume(solidShape1, shape1_mat, "Shape1");
  new G4PVPlacement(nullptr, G4ThreeVector(0, 2*cm, -7*cm),
                    logicShape1, "Shape1", logicEnv, ...);

  // ⑥ 构建 Shape2（梯形，G4Trd）并放入 Envelope — 这是评分体积
  auto solidShape2 = new G4Trd("Shape2", 6*cm, 6*cm, 5*cm, 8*cm, 3*cm);
  auto logicShape2 = new G4LogicalVolume(solidShape2, shape2_mat, "Shape2");
  new G4PVPlacement(nullptr, G4ThreeVector(0, -1*cm, 7*cm),
                    logicShape2, "Shape2", logicEnv, ...);

  // ⑦ 记录评分体积（供 SteppingAction 使用）
  fScoringVolume = logicShape2;

  // ⑧ 必须返回物理世界体
  return physWorld;
}
```

**几何层次结构**：
```
World (Air, 24×24×36 cm)
  └── Envelope (Water, 20×20×30 cm)
        ├── Shape1 (A-150 tissue, 锥形) @ (0, 2, -7) cm
        └── Shape2 (Bone, 梯形) @ (0, -1, 7) cm  ← 评分体积
```

---

## 5. `ActionInitialization.cc` — 用户动作注册

```cpp
// 主线程（MT 模式下只创建 RunAction）
void ActionInitialization::BuildForMaster() const {
  SetUserAction(new RunAction);
}

// 工作线程（或串行模式）：创建所有用户动作
void ActionInitialization::Build() const {
  SetUserAction(new PrimaryGeneratorAction);   // 粒子枪
  auto runAction = new RunAction;
  SetUserAction(runAction);
  auto eventAction = new EventAction(runAction); // 依赖 RunAction
  SetUserAction(eventAction);
  SetUserAction(new SteppingAction(eventAction)); // 依赖 EventAction
}
```

**对象依赖链**：`SteppingAction` → `EventAction` → `RunAction`
这样每步的能量沉积可以经过事件累加后在 Run 结束时汇总。

---

## 6. `SteppingAction.cc` — 评分逻辑（最重要的用户回调）

```cpp
void SteppingAction::UserSteppingAction(const G4Step* step)
{
  // ① 懒加载评分体积指针（只在第一步获取一次）
  if (!fScoringVolume) {
    const auto detConstruction = static_cast<const DetectorConstruction*>(
      G4RunManager::GetRunManager()->GetUserDetectorConstruction());
    fScoringVolume = detConstruction->GetScoringVolume();
  }

  // ② 获取当前步所在的逻辑体
  G4LogicalVolume* volume =
    step->GetPreStepPoint()          // 步的起点
        ->GetTouchableHandle()       // 层级几何信息
        ->GetVolume()                // 物理体
        ->GetLogicalVolume();        // 逻辑体

  // ③ 只对评分体积累加
  if (volume != fScoringVolume) return;

  // ④ 累加这一步的能量沉积
  G4double edepStep = step->GetTotalEnergyDeposit();
  fEventAction->AddEdep(edepStep);
}
```

**数据流**：
```
每一步 → SteppingAction::UserSteppingAction()
              ↓ AddEdep()
         EventAction（累加整个事件的沉积）
              ↓ EndOfEventAction()
         RunAction（打印/保存每事件能量）
```

---

## 7. `run1.mac` — 宏文件解读

```mac
# 初始化内核（触发 RunManager::Initialize()）
/run/initialize

# 设置详细程度
/control/verbose 2      # 控制流信息
/run/verbose 2          # Run 级别信息
/event/verbose 0        # 不打印每个事件
/tracking/verbose 1     # 打印每条轨迹

# 第一批：5个 6 MeV 光子
/gun/particle gamma
/gun/energy 6 MeV
/run/beamOn 5

# 第二批：1个 210 MeV 质子（详细追踪）
/gun/particle proton
/gun/energy 210 MeV
/tracking/verbose 2
/run/beamOn 1
```

---

## 8. 如何扩展 B1

| 需求 | 修改位置 |
|------|---------|
| 改变几何形状 | `DetectorConstruction::Construct()` |
| 换材料 | `nist->FindOrBuildMaterial("新材料名")` |
| 换物理列表 | `main()` 中换 `new FTFP_BERT` 等 |
| 改粒子源 | `PrimaryGeneratorAction::GeneratePrimaries()` |
| 保存到文件 | `RunAction` 中集成 `G4AnalysisManager` |
| 多体积评分 | `SteppingAction` 中扩展评分逻辑 |
| 磁场 | `DetectorConstruction::ConstructSDandField()` |

---

## 9. 学到的关键模式

1. **三层几何抽象**：`G4VSolid` → `G4LogicalVolume` → `G4PVPlacement`
2. **母子体结构**：通过 `G4PVPlacement` 的最后一个非空参数指定母体
3. **懒加载模式**：`SteppingAction` 中延迟获取 `fScoringVolume` 指针
4. **依赖注入**：用户动作间通过构造函数传递指针（`EventAction → RunAction`）
5. **宏文件驱动**：所有运行参数通过 UI 命令/宏文件控制，代码不硬编码
