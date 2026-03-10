# 04 — 物理概念与模型体系

## 1. 核心概念：物理过程（Physics Process）

在 Geant4 中，**物理过程**（`G4VProcess`）是粒子与物质相互作用的最小单元。每个过程回答两个问题：

1. **相互作用长度是多少？**（`GetMeanFreePath()`）— 决定何时发生
2. **发生了什么？**（`DoIt()`）— 产生次级粒子、改变能量/方向

```
G4VProcess
├── G4VDiscreteProcess    ← 离散过程（突然发生，如核反应）
├── G4VContinuousProcess  ← 连续过程（持续发生，如电离能损）
└── G4VRestProcess        ← 静止过程（粒子停止后，如 μ 子俘获）
```

---

## 2. 电磁物理（EM Physics）

### 标准 EM 模型（Standard）
适用于绝大多数模拟，能量范围 1 keV ～ 100 TeV：

| 粒子 | 主要过程 |
|------|---------|
| 光子（γ） | 光电效应、康普顿散射、对产生（e+e-） |
| 电子（e-） | 电离能损（Ionisation）、轫致辐射（Bremsstrahlung） |
| 正电子（e+） | 同上 + 湮没（Annihilation） |
| μ 子 | 电离、轫致辐射、对产生、核散射 |

### 低能 EM 模型（Low Energy）
两套模型，适用于 eV 量级精确模拟：
- **Livermore 模型** — 基于 EADL/EPDL 数据库，适用于探测器效率模拟
- **Penelope 模型** — 基于蒙特卡罗代码 PENELOPE 理论，适用于剂量学

### Geant4-DNA
专为放射生物学设计，模拟到**细胞/DNA 分子尺度**的辐射损伤：
- 直接损伤（电离、激发）
- 间接损伤（自由基化学反应）
- 路径：`source/processes/electromagnetic/dna/`

---

## 3. 强子物理（Hadronic Physics）

强子物理模型按**能量区间**分段使用，不同区间有不同模型：

```
能量轴:  热核区      低能区        中能区         高能区
         (～MeV)  (MeV～1GeV)  (1GeV～10GeV)  (>10GeV)
            │         │              │               │
   放射性衰变  高精度中子   Bertini/BIC    FTF/QGS 弦模型
   ABLA 裂变  INCL++ 级联
              预平衡模型
              de-excitation
```

### 常用强子模型

#### Bertini 级联（BERT）
- 路径：`source/processes/hadronic/models/cascade/`
- 适用：< 10 GeV 的质子、中子、π 介子轰击核
- 机制：粒子-核子逐步碰撞，跟踪粒子穿越核势
- 代表物理列表：`FTFP_BERT`（FTF + Bertini）

#### FTF 模型（Fritiof 弦模型）
- 路径：`source/processes/hadronic/models/parton_string/`
- 适用：> 3 GeV
- 机制：弦激发 + 碎裂（类似 DIS 中的弦模型）

#### 高精度中子（Particle HP）
- 路径：`source/processes/hadronic/models/particle_hp/`
- 数据库：ENDF/B、JEFF、JENDL 等核数据库
- 适用：< 20 MeV 中子（反应堆屏蔽、中子探测器）
- 要求：下载对应的 `G4NDL` 数据包

#### INCL++（李日金级联）
- 路径：`source/processes/hadronic/models/inclxx/`
- 适用：< 3 GeV
- 特点：准确描述散裂反应，适用于加速器驱动核能系统

#### 放射性衰变
- 路径：`source/processes/hadronic/models/radioactive_decay/`
- 数据来源：ENSDF 核数据文件
- 支持 α、β-、β+、EC 衰变及同质异能跃迁

---

## 4. 物理列表（Physics List）

物理列表是**一组物理过程构造器的集合**，为所有粒子注册对应的物理过程。

### 预定义物理列表层次

```
G4VModularPhysicsList  （基类）
    ↑
G4VPhysicsConstructor × N  （各模块构造器）
    如：
    G4EmStandardPhysics        ← 标准 EM
    G4HadronElasticPhysics     ← 强子弹性散射
    G4HadronPhysicsFTFP_BERT   ← 强子非弹性（FTF+BERT）
    G4DecayPhysics             ← 粒子衰变
    G4IonPhysics               ← 离子过程
    G4StoppingPhysics          ← 粒子停止
```

### 常用物理列表选择指南

| 物理列表 | 推荐场景 | 说明 |
|---------|---------|------|
| `FTFP_BERT` | LHC 探测器模拟 | FTF(>4 GeV) + Bertini(<5 GeV)，Geant4 官方推荐 |
| `QBBC` | 通用医学/工业 | 多模型组合，较快 |
| `QGSP_BERT` | 高能强子物理 | QGS 弦模型，能量最高 |
| `FTFP_BERT_HP` | 含中子的低能模拟 | 同 FTFP_BERT + 高精度中子 |
| `Shielding` | 辐射防护 | 针对屏蔽计算优化 |

### 自定义物理列表示例

```cpp
class MyPhysicsList : public G4VModularPhysicsList {
public:
  MyPhysicsList() {
    // EM
    RegisterPhysics(new G4EmStandardPhysics());
    // 衰变
    RegisterPhysics(new G4DecayPhysics());
    // 强子弹性
    RegisterPhysics(new G4HadronElasticPhysics());
    // 强子非弹性
    RegisterPhysics(new G4HadronPhysicsFTFP_BERT());
    // 光子核
    RegisterPhysics(new G4GammaNuclearPhysics());
  }
};
```

---

## 5. 能量截断（Production Cuts）

Geant4 通过**产生截断（Production Cut）**而非能量阈值来控制次级粒子生成：

```
Production cut（距离） →（材料中）→ 转换为能量阈值
例如：1 mm cut in water → ~350 keV for electrons
                        → ~990 eV  for photons
```

```cpp
// 设置全局截断（默认 1 mm）
physicsList->SetDefaultCutValue(1.0*mm);

// 针对特定体设置截断
G4Region* region = new G4Region("HighPrecision");
G4ProductionCuts* cuts = new G4ProductionCuts();
cuts->SetProductionCut(0.01*mm);
region->SetProductionCuts(cuts);
```

---

## 6. 磁场处理

Geant4 使用**步进积分器**在磁场中传播带电粒子：

```
G4MagIntegratorStepper（基类）
├── G4ClassicalRK4          ← 经典 4 阶 Runge-Kutta（通用）
├── G4DormandPrince745      ← 自适应步长（精度/速度平衡）
├── G4HelixExplicitEuler    ← 螺旋线近似（均匀场最快）
└── G4NystromRK4            ← Nystrom 方法（适合弱场）
```

```cpp
// 典型磁场设置
auto field = new G4UniformMagField(G4ThreeVector(0., 0., 1.5*tesla));
auto equation = new G4Mag_UsualEqRhs(field);
auto stepper = new G4DormandPrince745(equation);
auto chordFinder = new G4ChordFinder(field, 1.0e-2*mm, stepper);
G4TransportationManager::GetTransportationManager()
  ->GetFieldManager()->SetDetectorField(field);
```

---

## 7. 方差减小（Variance Reduction / Biasing）

用于提高稀有过程的统计效率：

| 技术 | 类 | 用途 |
|------|-----|------|
| 重要性采样 | `G4ImportanceProcess` | 几何区域重要性权重 |
| 分裂/俄罗斯轮盘 | `G4GeometrySampler` | 边界穿越时分裂/终止轨迹 |
| 截面增强 | `G4BOptn_MultiplicityKilling` | 人工提高截面 |
| 权重窗口 | `G4WeightWindowProcess` | 自动权重管理 |

---

## 8. 关键数据文件

许多物理模型需要外部数据文件（`GEANT4_INSTALL_DATA=ON` 时自动下载）：

| 数据包 | 环境变量 | 用途 |
|--------|---------|------|
| G4NDL | `G4NEUTRONHPDATA` | 高精度中子（~1 GB） |
| G4EMLOW | `G4LEDATA` | 低能 EM |
| G4PhotonEvaporation | `G4LEVELGAMMADATA` | 光子蒸发 |
| G4RadioactiveDecay | `G4RADIOACTIVEDATA` | 放射性衰变 |
| G4ENSDFSTATE | `G4ENSDFSTATEDATA` | 核能级数据 |
| G4SAIDDATA | `G4SAIDXSDATA` | 核截面 |
