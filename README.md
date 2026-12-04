# EXPEED 7 Models & Benchmarks

**[简体中文](#zh) · [English](#en)**

---

<a id="zh"></a>

## 简体中文

本仓库收录 **EXPEED 7 原厂主体检测基准权重**、**全系优化与新增模型权重**，以及在独立未见测试集上产出的 **对比 Benchmark 数据与可视化图表**。

### 核心亮点

- **全系主检测模型零延迟升级**：覆盖 EXPEED 7 IPU 全部 5 个主力主体检测模型（人物 `700`、动物 `740`、鸟类 `744 v2 / v3`、车辆 `750`、飞机 `754`）以及 NeuPro-S 自动模式双主力检测模型（动物 `QDATA_ANI`、车辆 `QDATA_VEH`），**推理延迟增加 `0.0 ms`**。
- **全面补强四大高难拍摄工况**：重点强化 **远景小目标 (`<64px`)**、**暗光高 ISO**、**虚焦/运动模糊** 与 **杂乱遮挡/背景误报**：
  - 鸟类 `PCNNP744_V3` 将非鸟误报率降低 **14.5×**（零误报净帧率 `59.0% → 94.5%`）；
  - 飞机 `PCNNP754` 暗光 mAP 提升 **+21.8 pp**，座舱 AP 由 `0.513` 提升至 `0.649`；
  - 自动模式 `QDATA_ANI` 与 `QDATA_VEH` 小目标 F1 分别提升 **3.46×** 与 **16.1×**，同时将原厂 INT16 溢出回绕彻底清零（`4,444 / 2,529 → 0`）。
- **新增 5 款高分辨率精定位与人脸识别模型**：
  - **`BIRDNP.BIN`**：`96×64` 高分辨率鸟眼亚像素精定位 + 树枝硬负样本过滤（NPU `495 µs` / 端到端 `< 1.0 ms`），级联 `744 v2` 将小鸟眼部中位误差从 `6.50 px` 降至 **`2.40 px`**，级联 `744 v3` 将非鸟纯净帧率提升至 **`96.0%`**。
  - **`FACENP.BIN` / `FACENP_V2.BIN`**：`96×64` NeuPro-S 指定人脸识别（LFW 10-Fold 达 **`95.52% / 95.62%`**）；`v2` 在**零额外 NPU 开销**下同步输出高分辨率 5 点人眼精定位，将漂移工况下的眼部定位误差降低 **`-20.0%`**、失效率腰斩（`46.7% → 22.6%`）。
  - **`LAND5MDL.BIN` & `FACEMDL_A1A.BIN`**：超轻量 ARM64 INT8 5 点对齐（`0.32 MMACs`）与全模式通用 CPU 人脸识别（`92.03%` LFW）。

---

### 目录结构

```text
expeed7-models/
├── e7_weights/                        # EXPEED 7 原厂基准权重（7 个模型）
│   ├── ipu/                           # 5 个 IPU 主体检测原厂模型 (FP16)
│   │   ├── pcnnp_700_people.bin       # 人物（身体 / 头部 / 人脸）
│   │   ├── pcnnp_740_animal.bin       # 动物（身体 / 头部 / 眼部）
│   │   ├── pcnnp_744_bird.bin         # 鸟类（身体 / 头部 / 眼部）
│   │   ├── pcnnp_750_vehicle.bin      # 车辆（车身 / 驾驶舱 / 骑手头盔）
│   │   └── pcnnp_754_airplane.bin     # 飞机（机身 / 机头 / 座舱）
│   └── neupro_s/                      # 2 个 NeuPro-S 自动模式原厂检测模型 (INT16)
│       ├── qdata_animal.bin           # 自动模式动物/鸟类检测（30 通道）
│       └── qdata_vehicle.bin          # 自动模式车辆检测（26 通道）
├── optimized_models/                  # 优化与新增模型权重（13 个模型）
│   ├── ipu/                           # 6 个优化版 IPU 检测模型（含 744 v2 / v3 双档位）
│   │   ├── PCNNP700.BIN
│   │   ├── PCNNP740.BIN
│   │   ├── PCNNP744_V2.BIN            # 高召回档
│   │   ├── PCNNP744_V3.BIN            # 极低误报档
│   │   ├── PCNNP750.BIN
│   │   └── PCNNP754.BIN
│   ├── neupro_s/                      # 2 个自动模式优化检测 + 3 个高分辨率专用模型
│   │   ├── QDATA_ANI.BIN
│   │   ├── QDATA_VEH.BIN
│   │   ├── BIRDNP.BIN
│   │   ├── FACENP.BIN
│   │   └── FACENP_V2.BIN
│   └── arm64/                         # 2 个轻量级 CPU 辅助/通用兜底模型 (INT8)
│       ├── LAND5MDL.BIN
│       └── FACEMDL_A1A.BIN
├── benchmarks/                        # 结构化 Benchmark JSON 与对比图表
│   ├── benchmark_summary.json         # 全系核心指标汇总
│   ├── ipu_pcnnp_benchmark.json       # IPU 五大检测模型全分项评测
│   ├── neupro_s_detector_benchmark.json # NeuPro-S 动物/车辆未见测试集评测
│   ├── wave2_refiners_benchmark.json  # BIRDNP 级联 & FACENP_V2 双任务评测
│   ├── face_reid_benchmark.json       # 人脸识别与对齐 5 工况 10-Fold 评测
│   └── charts/
│       ├── ipu_5models_benchmark.png
│       ├── neupro_s_detectors_and_birdnp.png
│       └── face_reid_and_eye_benchmark.png
├── MANIFEST.json                      # 机器可读全量模型清单
└── SHA256SUMS.txt                     # 全量文件 SHA-256 校验清单
```

---

### 一、EXPEED 7 原厂模型清单

#### 1.1 原厂基准权重（7 个）

| 模型 | 文件路径 | 推理引擎 | 输入规格 | 数值精度 | 文件大小 | 检测目标 |
|---|---|---|---|---|---:|---|
| **PCNNP 700** | `e7_weights/ipu/pcnnp_700_people.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,301,216 B` | 人物（身体 / 头部 / 人脸） |
| **PCNNP 740** | `e7_weights/ipu/pcnnp_740_animal.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,165,824 B` | 动物（身体 / 头部 / 眼部） |
| **PCNNP 744** | `e7_weights/ipu/pcnnp_744_bird.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,543,904 B` | 鸟类（身体 / 头部 / 眼部） |
| **PCNNP 750** | `e7_weights/ipu/pcnnp_750_vehicle.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,130,288 B` | 车辆（车身 / 驾驶舱 / 骑手头盔） |
| **PCNNP 754** | `e7_weights/ipu/pcnnp_754_airplane.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,540,736 B` | 飞机（机身 / 机头 / 座舱） |
| **QData Animal** | `e7_weights/neupro_s/qdata_animal.bin` | EXPEED 7 NeuPro-S | `384×256 YUV` | INT16 | `1,083,248 B` | 自动模式动物/鸟类检测（30 通道） |
| **QData Vehicle** | `e7_weights/neupro_s/qdata_vehicle.bin` | EXPEED 7 NeuPro-S | `384×256 YUV` | INT16 | `1,042,864 B` | 自动模式车辆检测（26 通道） |

#### 1.2 其余未优化的辅助模型说明（4 个）

| 模型 | 约占体积 | 状态 | 说明 |
|---|---:|---|---|
| **PCNNP 770** | `~1.84 MB` | **不做（零收益）** | 常规拍摄流程中未启用，无实际推理调用，重训无实际收益。 |
| **PCNNP 720** | `~249 KB` | **不做（收益极低）** | 仅负责将 `32×32` 人脸分入 12 档粗粒度滚转角（每档 `30°` 离散角度）。原厂表现已足够稳定，不是人像对焦瓶颈，且受固定离散步长限制，难以产生额外提升。 |
| **PCNNP 760** | `~811 KB` | **暂不做（仅自动路由）** | 仅在主体侦测设为「自动（Auto）」时参与 7 类全局场景投票；手动指定人物、鸟类、动物、车辆或飞机模式时不参与推理。后续如在自动模式下出现高频跨类误判再按需评估。 |
| **PCNNP 710** | `~132 KB` | **暂缓（已被高分辨率方案替代）** | 二级 `32×32` 人眼热图定位模型，输入分辨率固定锁定在 `32×32`（中远景单眼仅占 `2–4 px`），存在明显像素上限。核心痛点当前已由 **`PCNNP700.BIN`**（改善上游人脸框紧致度与暗光/小脸召回）与 **`FACENP_V2.BIN`**（`96×64` 高分辨率 5 点眼部定位，像素面积 **6×**、零额外 NPU 开销，漂移眼部误差降 **`-20.0%`**、失效率由 `46.7%` 降至 `22.6%`）覆盖。后续仅在纯视频等无高分辨率辅路场景确有近景眼镜反光/睫毛需求时再按需补做。 |

---

### 二、优化与新增模型总览（13 个）

| 类别 | 模型 | 文件路径 | 引擎 / 精度 | 输入规格 | 文件大小 | 核心提升与定位 |
|---|---|---|---|---|---:|---|
| **IPU 检测升级** | **PCNNP 700 Opt** | `optimized_models/ipu/PCNNP700.BIN` | IPU / FP16 | `384×256` | `1,301,036 B` | 人物检测：暗光 mAP +6.0 pp、小目标 2.6×、误报降 17.3% |
| **IPU 检测升级** | **PCNNP 740 Opt** | `optimized_models/ipu/PCNNP740.BIN` | IPU / FP16 | `384×256` | `1,165,700 B` | 动物检测：Clean +8.4 pp、暗光 +15.5 pp、小目标 9.2×、误报降 2.1× |
| **IPU 检测升级** | **PCNNP 744 v2** | `optimized_models/ipu/PCNNP744_V2.BIN` | IPU / FP16 | `384×256` | `1,543,790 B` | 鸟类检测（**高召回档**）：CUB-5 Body AP `0.869`、Eye30 `0.593` |
| **IPU 检测升级** | **PCNNP 744 v3** | `optimized_models/ipu/PCNNP744_V3.BIN` | IPU / FP16 | `384×256` | `1,543,790 B` | 鸟类检测（**极低误报档**）：94.5% 零误报净帧、误报降 **14.5×**、野外精度 `0.830` |
| **IPU 检测升级** | **PCNNP 750 Opt** | `optimized_models/ipu/PCNNP750.BIN` | IPU / FP16 | `384×256` | `1,130,174 B` | 车辆检测：暗光驾驶舱 +12.1 pp、小目标 2.9×、模糊/遮挡头盔由 `0` 升至 `0.071 / 0.056` |
| **IPU 检测升级** | **PCNNP 754 Opt** | `optimized_models/ipu/PCNNP754.BIN` | IPU / FP16 | `384×256` | `1,540,614 B` | 飞机检测：Clean +9.4 pp、暗光 +21.8 pp、小目标 27×、座舱 `0.513 → 0.649` |
| **NeuPro-S 升级** | **QData Animal Opt** | `optimized_models/neupro_s/QDATA_ANI.BIN` | NeuPro-S / INT16 | `384×256` | `1,083,248 B` | 自动模式动物：小目标 F1 3.46×、暗光 27.9×、CUB 鸟眼召回 `81.3%`、0 溢出 |
| **NeuPro-S 升级** | **QData Vehicle Opt** | `optimized_models/neupro_s/QDATA_VEH.BIN` | NeuPro-S / INT16 | `384×256` | `1,042,864 B` | 自动模式车辆：Clean F1 1.82×、小目标 16.1×、暗光 40.1×、0 溢出 |
| **NeuPro-S 新增** | **BIRDNP** | `optimized_models/neupro_s/BIRDNP.BIN` | NeuPro-S / INT16 | `96×64` | `556,032 B` | 高分辨率鸟眼亚像素精定位 + 树枝硬负样本过滤（`495 µs` NPU / `< 1 ms` 总耗时） |
| **NeuPro-S 新增** | **FACENP v1** | `optimized_models/neupro_s/FACENP.BIN` | NeuPro-S / INT16 | `96×64` | `849,088 B` | 高精度指定人脸识别 VIP Re-ID（95.52% LFW 10-Fold，大侧脸 `94.77%`） |
| **NeuPro-S 新增** | **FACENP v2** | `optimized_models/neupro_s/FACENP_V2.BIN` | NeuPro-S / INT16 | `96×64` | `853,952 B` | 双任务人脸识别（95.62% LFW）+ `96×64` 5 点人眼精定位（零额外 NPU 开销） |
| **ARM64 新增** | **LAND5MDL** | `optimized_models/arm64/LAND5MDL.BIN` | ARM64 / INT8 | `48×48` | `29,984 B` | 超轻量 5 点人脸关键点对齐（`0.32 MMACs`，`< 1 ms`） |
| **ARM64 新增** | **FACEMDL A1a** | `optimized_models/arm64/FACEMDL_A1A.BIN` | ARM64 / INT8 | `64×64` | `106,592 B` | 全模式通用 CPU 人脸识别（92.03% LFW，`2.98 MMACs`） |

#### 档位选型建议
- **拍鸟模型（`PCNNP744_V2` vs `PCNNP744_V3`）**：密林枯枝、芦苇、水波反光等复杂背景优先 **`PCNNP744_V3.BIN`**（零误报净帧率 `94.5%`，叠加 `BIRDNP.BIN` 达 `96.0%`）；开阔天空与极远距离极限搜寻小鸟优先 **`PCNNP744_V2.BIN`**（`<64px` 鸟体 AP `0.620`，叠加 `BIRDNP.BIN` 后小鸟眼部召回 `52.5%`、中位误差 `2.40 px`）。
- **人脸识别（`FACENP_V2` vs `FACENP` vs `FACEMDL_A1A`）**：常规优先 **`FACENP_V2.BIN`**（兼具最高常规 Re-ID 精度与 `96×64` 眼部精定位）；仅需 v1 纯 Re-ID 兼容时使用 **`FACENP.BIN`**；无 NPU 辅路场景由 **`FACEMDL_A1A.BIN` + `LAND5MDL.BIN`** 覆盖。

---

### 三、详细 Benchmark 评测结果

所有评测均在严格隔离的未见测试集上完成（训练集与测试集零重叠），采用目标部署精度（FP16 / INT16 QAT / INT8）推理。

#### 3.1 IPU 五大主体检测模型（Stock vs Optimized）

![EXPEED 7 IPU Models Benchmark](benchmarks/charts/ipu_5models_benchmark.png)

**核心指标总览（数据来源：`benchmarks/ipu_pcnnp_benchmark.json`）**

| 模型 | 评测帧数 | 常规 Clean / CUB-5 | Hard 4 项均 mAP | 小目标 `<64px` | 暗光高 ISO | 虚焦模糊 | 杂乱遮挡 | 零误报净帧 % | 负样本 FP/img | 延迟增加 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **744 鸟类 (Stock)** | 1,315 | Body `0.076` / Head `0.453` / Eye30 `0.378` | — | Eye30 `0.006` | Eye30 `0.253` | Eye30 `0.324` | Eye30 `0.587` | `59.0%` | `0.940` | — |
| **744 鸟类 v2 (高召回)** | 1,315 | Body **`0.869`** / Head **`0.640`** / Eye30 **`0.593`** | — | Eye30 `0.269` (**42×**) | Eye30 **`0.587`** | Eye30 **`0.558`** | Eye30 **`0.730`** | `82.0%` | `0.220` | `0.0 ms` |
| **744 鸟类 v3 (低误报)** | 1,315 | Body `0.824` / Head `0.610` / Eye30 `0.574` | — | Eye30 **`0.278`** (**43×**) | Eye30 `0.568` | Eye30 `0.524` | Eye30 `0.714` | **`94.5%`** | **`0.065`** (**14.5×↓**) | `0.0 ms` |
| **754 飞机 (Stock → Opt)** | 928 | `0.441 →` **`0.535`** | `0.168 →` **`0.280`** | `0.002 →` **`0.049`** (**27×**) | `0.116 →` **`0.334`** | `0.274 →` **`0.341`** | `0.278 →` **`0.398`** | `100.0% → 99.1%` | `0.000 → 0.009` | `0.0 ms` |
| **700 人物 (Stock → Opt)** | 930 | `0.288 →` **`0.289`** | `0.128 →` **`0.154`** | `0.007 →` **`0.019`** (**2.6×**) | `0.080 →` **`0.140`** | `0.185 →` **`0.205`** | `0.239 →` **`0.253`** | `92.3% →` **`93.6%`** | `0.105 →` **`0.086`** | `0.0 ms` |
| **740 动物 (Stock → Opt)** | 930 | `0.489 →` **`0.574`** | `0.145 →` **`0.257`** | `0.010 →` **`0.093`** (**9.2×**) | `0.023 →` **`0.177`** | `0.198 →` **`0.306`** | `0.350 →` **`0.450`** | `90.0% →` **`95.5%`** | `0.114 →` **`0.055`** | `0.0 ms` |
| **750 车辆 (Stock → Opt)** | 930 | `0.161 →` **`0.173`** | `0.057 →` **`0.091`** | `0.006 →` **`0.017`** (**2.9×**) | `0.019 →` **`0.076`** | `0.105 →` **`0.151`** | `0.097 →` **`0.118`** | `98.2% → 97.3%` | `0.018 → 0.032` | `0.0 ms` |

<details>
<summary>展开查看 IPU 5 模型分场景与子类详细指标</summary>

**PCNNP 744 鸟类分场景细项（Body AP50 / Head AP50 / Eye AP30 / Eye AP50）**

| 测试子集 | Stock 744 | PCNNP744_V2 | PCNNP744_V3 |
|---|---:|---:|---:|
| Standard CUB Test (200) | `0.061 / 0.688 / 0.721 / 0.502` | **`0.959 / 0.839 / 0.819`** `/ 0.660` | `0.954 / 0.813 / 0.788 /` **`0.662`** |
| Small Bird `<64px` (200) | `0.053 / 0.011 / 0.006 / 0.000` | **`0.620 / 0.177`** `/ 0.269 /` **`0.085`** | `0.509 / 0.152 /` **`0.278`** `/ 0.076` |
| Low-Light High-ISO (200) | `0.093 / 0.450 / 0.253 / 0.114` | **`0.951 / 0.708 / 0.587 / 0.378`** | `0.906 / 0.670 / 0.568 / 0.359` |
| Defocus / Motion Blur (200) | `0.089 / 0.569 / 0.324 / 0.231` | **`0.897 / 0.720 / 0.558`** `/ 0.351` | `0.857 / 0.700 / 0.524 /` **`0.361`** |
| Cluttered / Occluded (200) | `0.083 / 0.546 / 0.587 / 0.415` | **`0.918 / 0.753 / 0.730 / 0.628`** | `0.892 / 0.714 / 0.714 / 0.612` |
| OOD COCO Wild Birds (114) | Body AP `0.074` / Prec `0.277` | Body AP **`0.170`** / Prec `0.681` | Body AP `0.163` / Prec **`0.830`** |

**PCNNP 754 / 700 / 740 / 750 关键子类突破（Clean & 暗光高 ISO）**

| 模型 | Clean 子类 AP（Stock → Opt） | 暗光高 ISO 子类 AP（Stock → Opt） |
|---|---|---|
| **754 飞机** | 机身 `0.329→0.413` · 机头 `0.482→0.542` · **座舱 `0.513→0.649`** | 机身 `0.182→0.373` · 机头 `0.165→0.394` · **座舱 `0.000→0.235`** |
| **700 人物** | 身体 `0.306→0.284` · 人脸 `0.234→0.241` · 头部 `0.325→0.341` | 身体 `0.077→0.129` · **人脸 `0.053→0.111`** · **头部 `0.110→0.179`** |
| **740 动物** | **身体 `0.175→0.411`** · 头部 `0.623→0.640` · 眼部 `0.670→0.670` | 身体 `0.007→0.056` · **头部 `0.041→0.221`** · **眼部 `0.020→0.255`** |
| **750 车辆** | 车身 `0.051→0.062` · 驾驶舱 `0.383→0.383` · **头盔 `0.050→0.075`** | 车身 `0.002→0.023` · **驾驶舱 `0.056→0.176`** · **头盔 `0.000→0.029`** |

</details>

---

#### 3.2 NeuPro-S 自动模式检测（Animal / Vehicle）与 `BIRDNP.BIN` 级联

![EXPEED 7 NeuPro-S Detectors and BIRDNP Benchmark](benchmarks/charts/neupro_s_detectors_and_birdnp.png)

**NeuPro-S 自动模式检测（独立未见测试集：COCO val2017 + CUB test + Imagenette2 val；Animal 1,400 帧 / Vehicle 1,349 帧）**

| 模型 | Clean F1 (检出率) | Small `<64px` F1 (检出率) | Low-Light F1 (检出率) | Defocus Blur F1 | Clutter Occl F1 | 零误报净帧 % (FP/img) | INT16 溢出回绕 |
|---|---:|---:|---:|---:|---:|---:|---:|
| **QData Animal (Stock)** | `44.7%` (`61.0%`) | `12.8%` (`14.0%`) | `0.7%` (`0.7%`) | `27.1%` | `31.6%` | `87.3%` (`0.137`) | `4,444` |
| **QDATA_ANI.BIN (Opt)** | **`53.7%`** (**`70.6%`**) | **`44.4%`** (**`42.7%`**, **3.46×**) | **`19.8%`** (**`28.7%`**, **27.9×**) | **`43.4%`** | **`43.5%`** | **`95.0%`** (**`0.057`**, 2.4×↓) | **`0`** |
| **QData Vehicle (Stock)** | `19.0%` (`35.6%`) | `1.7%` (`1.3%`) | `0.5%` (`1.3%`) | `7.8%` | `12.0%` | `96.7%` (`0.033`) | `2,529` |
| **QDATA_VEH.BIN (Opt)** | **`34.6%`** (**`59.9%`**, **1.82×**) | **`27.7%`** (**`26.7%`**, **16.1×**) | **`19.3%`** (**`38.7%`**, **40.1×**) | **`24.1%`** (**3.09×**) | **`26.6%`** (**2.21×**) | **`95.3%`** (`0.047`) | **`0`** |

- **`QDATA_ANI.BIN` 鸟眼子部位增益**：Clean CUB 鸟眼召回 `54.3% →` **`81.3%`**（+26.9 pp），暗光 `0.0% →` **`27.4%`**，虚焦 `17.7% →` **`61.3%`**，遮挡 `32.3% →` **`59.7%`**；子部位总检出数 `395 → 637`。

**`BIRDNP.BIN` 二级高分辨率 `96×64` 级联对比（`495 µs` NPU / `< 1.0 ms` 端到端）**
- **独立指标**：CUB vs 枯枝硬负样本 **ROC-AUC = `0.9749`**（含野外 COCO 总体 `0.9458`）；`96×64` 鸟眼定位中位误差 **`2.60 px`**（NME `3.76%`，PCK@0.05 = `76.9%`，PCK@0.10 = `91.8%`），眼睛可见性 AUC = `0.9198`。

| 一级主检测模型 | 非鸟纯净帧 %（单一级 → +BIRDNP） | 非鸟 FP/img（单一级 → +BIRDNP） | `<64px` 小鸟眼召回（384 → +96×64） | `<64px` 眼部 PCK@0.05 | `<64px` 眼部中位误差 |
|---|---:|---:|---:|---:|---:|
| **Stock 744** | `59.0% →` **`69.5%`** | `0.940 →` **`0.595`**（滤除 36.7%） | `1.0% →` **`13.2%`** | `0.5% →` **`5.4%`** | `8.19 → 24.42 px` (2→27 检出) |
| **PCNNP744_V2** | `82.0% →` **`87.5%`** | `0.220 →` **`0.160`**（滤除 27.3%） | `35.3% →` **`52.5%`** | `19.6% →` **`43.1%`** (**2.20×**) | `6.50 →` **`2.40 px`** (**2.71×↓**) |
| **PCNNP744_V3** | `94.5% →` **`96.0%`** | `0.065 →` **`0.050`** (**18.8×↓ vs Stock**) | `33.8% →` **`45.1%`** | `20.6% →` **`36.3%`** (**1.76×**) | `6.25 →` **`2.55 px`** (**2.45×↓**) |

---

#### 3.3 人脸识别（VIP Re-ID）与 `96×64` 高分辨率人眼精定位

![Face Re-ID and 96x64 Eye Refinement Benchmark](benchmarks/charts/face_reid_and_eye_benchmark.png)

**LFW 官方 6,000 对 10-Fold 交叉验证（数据来源：`benchmarks/face_reid_benchmark.json`）**

| 模型 | 引擎 / 大小 | LFW Clean (6,000p) | 检测框漂移 (6,000p) | 低清虚焦 (6,000p) | 大侧脸 (1,053p) | 大侧脸 + 漂移 (1,053p) |
|---|---|---:|---:|---:|---:|---:|
| **原厂（无身份识别）** | — | `50.00%` | `50.00%` | `50.00%` | `50.00%` | `50.00%` |
| **FACEMDL_A1A.BIN** | ARM64 INT8 (`107 KB`) | `92.03%` | `90.65%` | `90.80%` | `91.54%` | `89.08%` |
| **FACENP.BIN (v1)** | NeuPro-S INT16 (`849 KB`) | `95.52%` (`AUC 0.9869`) | `94.87%` | `94.50%` | **`94.77%`** | **`93.45%`** |
| **FACENP_V2.BIN (v2)** | NeuPro-S INT16 (`854 KB`) | **`95.62%`** (`AUC 0.9870`) | **`94.98%`** | **`94.80%`** | `94.39%` | `93.25%` |

**`FACENP_V2.BIN` `96×64` 5 点人眼定位对比（7,701 张人脸，零额外 NPU 开销，仅 +`< 2 µs` CPU 线性头）**

| 工况 | 48×48 LAND5 眼部 NME | **96×64 FACENP_V2 眼部 NME** | 48×48 5 点 NME | **96×64 FACENP_V2 5 点 NME** | 48×48 5 点失效率 (>10%) | **96×64 失效率 (>10%)** |
|---|---:|---:|---:|---:|---:|---:|
| **LFW Clean** | `7.98%` | **`7.69%`** | `9.39%` | **`8.54%`** | `31.1%` | **`22.0%`** |
| **检测框漂移** | `10.32%` | **`8.26%`** (**-20.0%**) | `11.98%` | **`9.02%`** (**-24.7%**) | `46.7%` | **`22.6%`** (**腰斩**) |
| **低清虚焦** | `9.12%` | **`7.48%`** (**-18.0%**) | `10.62%` | **`8.34%`** (**-21.5%**) | `40.7%` | **`19.6%`** (**腰斩**) |

> 量化保真度：`FACENP.BIN` 与 `FACENP_V2.BIN` 在总计 53,941 张评测图像中实现 0 INT32 溢出与 0 INT16 回绕，FP32 与 INT16 嵌入余弦相似度均值 **`0.9963`**。

---

### 四、文件校验

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

<a id="en"></a>

## English

A standalone repository of **EXPEED 7 baseline subject-detection weights**, **optimized drop-in and newly trained high-resolution models**, and **held-out benchmark data and charts**.

### Key Highlights

- **Zero-Latency Full-Suite Detector Upgrades**: Covers all 5 primary EXPEED 7 IPU subject detectors (People `700`, Animal `740`, Bird `744 v2 / v3`, Vehicle `750`, Airplane `754`) plus both NeuPro-S Auto-mode detectors (Animal `QDATA_ANI`, Vehicle `QDATA_VEH`) with **`0.0 ms` latency overhead**.
- **Major Gains on Hard Real-World Scenarios**: Targets **distant small targets (`<64px`)**, **low-light / high-ISO**, **defocus / motion blur**, and **clutter / background false positives**:
  - `PCNNP744_V3` reduces non-bird false positives by **14.5×** (`59.0% → 94.5%` zero-FP clean frames);
  - `PCNNP754` improves low-light airplane mAP by **+21.8 pp** and cockpit AP from `0.513 → 0.649`;
  - `QDATA_ANI` and `QDATA_VEH` boost small-target F1 by **3.46×** and **16.1×** while eliminating **6,973 stock INT16 overflow wrap-arounds** (`4,444 + 2,529 → 0`).
- **5 New High-Resolution Refiners & Face Recognition Models**:
  - **`BIRDNP.BIN`**: `96×64` sub-pixel bird eye refiner + twig hard-negative filter (`495 µs` NPU / `< 1.0 ms` total), reducing small-bird median eye error from `6.50 px` to **`2.40 px`** (2.71× drop) and raising `744 v3` non-bird clean frames to **`96.0%`**.
  - **`FACENP.BIN` & `FACENP_V2.BIN`**: `96×64` NeuPro-S VIP Face Re-ID achieving **`95.52% / 95.62%`** 10-fold LFW accuracy; `v2` adds a `96×64` 5-point eye refiner with **zero extra NPU overhead**, cutting drift eye error by **`-20.0%`** and halving the >10% failure rate (`46.7% → 22.6%`).
  - **`LAND5MDL.BIN` & `FACEMDL_A1A.BIN`**: Ultra-lightweight ARM64 INT8 5-point aligner (`0.32 MMACs`) and all-mode CPU Face Re-ID fallback (`92.03%` LFW).

---

### Repository Layout

```text
expeed7-models/
├── e7_weights/                        # 7 EXPEED 7 baseline stock models
│   ├── ipu/                           # 5 primary IPU subject detectors (FP16)
│   │   ├── pcnnp_700_people.bin
│   │   ├── pcnnp_740_animal.bin
│   │   ├── pcnnp_744_bird.bin
│   │   ├── pcnnp_750_vehicle.bin
│   │   └── pcnnp_754_airplane.bin
│   └── neupro_s/                      # 2 Auto-mode NeuPro-S detectors (INT16)
│       ├── qdata_animal.bin
│       └── qdata_vehicle.bin
├── optimized_models/                  # 13 optimized & newly trained models
│   ├── ipu/                           # 6 upgraded IPU models (including 744 v2/v3 profiles)
│   │   ├── PCNNP700.BIN
│   │   ├── PCNNP740.BIN
│   │   ├── PCNNP744_V2.BIN            # High-Recall profile
│   │   ├── PCNNP744_V3.BIN            # Ultra-Low-FP profile
│   │   ├── PCNNP750.BIN
│   │   └── PCNNP754.BIN
│   ├── neupro_s/                      # 2 upgraded Auto detectors + 3 new high-res models
│   │   ├── QDATA_ANI.BIN
│   │   ├── QDATA_VEH.BIN
│   │   ├── BIRDNP.BIN
│   │   ├── FACENP.BIN
│   │   └── FACENP_V2.BIN
│   └── arm64/                         # 2 lightweight ARM64 INT8 auxiliary/fallback models
│       ├── LAND5MDL.BIN
│       └── FACEMDL_A1A.BIN
├── benchmarks/                        # Structured JSON reports & charts
│   ├── benchmark_summary.json
│   ├── ipu_pcnnp_benchmark.json
│   ├── neupro_s_detector_benchmark.json
│   ├── wave2_refiners_benchmark.json
│   ├── face_reid_benchmark.json
│   └── charts/
│       ├── ipu_5models_benchmark.png
│       ├── neupro_s_detectors_and_birdnp.png
│       └── face_reid_and_eye_benchmark.png
├── MANIFEST.json                      # Machine-readable model catalog
└── SHA256SUMS.txt                     # SHA-256 checksums for all files
```

---

### 1. EXPEED 7 Stock Model Inventory

#### 1.1 Baseline Stock Weights (7 Models)

| Model | Path | Engine | Input | Precision | Size | Detection Targets |
|---|---|---|---|---|---:|---|
| **PCNNP 700** | `e7_weights/ipu/pcnnp_700_people.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,301,216 B` | People (Body / Head / Face) |
| **PCNNP 740** | `e7_weights/ipu/pcnnp_740_animal.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,165,824 B` | Animal (Body / Head / Eye) |
| **PCNNP 744** | `e7_weights/ipu/pcnnp_744_bird.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,543,904 B` | Bird (Body / Head / Eye) |
| **PCNNP 750** | `e7_weights/ipu/pcnnp_750_vehicle.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,130,288 B` | Vehicle (Body / FrontCab / Rider Helmet) |
| **PCNNP 754** | `e7_weights/ipu/pcnnp_754_airplane.bin` | EXPEED 7 IPU | `384×256 RGB` | FP16 | `1,540,736 B` | Airplane (Fuselage / Nose / Cockpit) |
| **QData Animal** | `e7_weights/neupro_s/qdata_animal.bin` | EXPEED 7 NeuPro-S | `384×256 YUV` | INT16 | `1,083,248 B` | Auto-Mode Animal & Bird Detection (30ch) |
| **QData Vehicle** | `e7_weights/neupro_s/qdata_vehicle.bin` | EXPEED 7 NeuPro-S | `384×256 YUV` | INT16 | `1,042,864 B` | Auto-Mode Vehicle Detection (26ch) |

#### 1.2 Other Unmodified Auxiliary Models (4 Models)

| Model | Approx. Size | Status | Notes |
|---|---:|---|---|
| **PCNNP 770** | `~1.84 MB` | **Skipped (Zero Benefit)** | Inactive during standard camera operation (zero active inference calls); retraining brings no practical benefit. |
| **PCNNP 720** | `~249 KB` | **Skipped (Minimal ROI)** | Coarse 12-bin (`30°` step) `32×32` face roll-angle classifier. Stock accuracy is already robust, it is not a portrait AF bottleneck, and fixed `30°` discrete bins cap retraining gain. |
| **PCNNP 760** | `~811 KB` | **Deferred (Auto Routing Only)** | Performs global 7-class subject voting strictly in **Auto** mode; unused whenever a dedicated subject mode (People/Bird/Animal/Vehicle/Airplane) is selected. Deferred unless Auto-mode cross-class confusion becomes frequent. |
| **PCNNP 710** | `~132 KB` | **Deferred (Superseded by `96×64`)** | Stage-2 `32×32` human eye heatmap model with a hard resolution ceiling (`2–4 px` per eye at medium/long distance). Core pain points are already covered by **`PCNNP700.BIN`** (tighter upstream face framing and low-light/small-face recall) plus **`FACENP_V2.BIN`** (`96×64` high-res 5-point eye refinement with **6× pixel area**, zero extra NPU cost, **`-20.0%`** drift eye NME, and >10% failure rate halved from `46.7%` to `22.6%`). Deferred unless close-up reflections/eyelashes in non-NPU-assisted modes (e.g. video) later require dedicated tuning. |

---

### 2. Optimized & New Models Summary (13 Models)

| Category | Model | Path | Engine / Precision | Input | Size | Role & Highlights |
|---|---|---|---|---|---:|---|
| **IPU Upgrade** | **PCNNP 700 Opt** | `optimized_models/ipu/PCNNP700.BIN` | IPU / FP16 | `384×256` | `1,301,036 B` | People: +6.0 pp Low-Light, 2.6× Small-Target, -17.3% FP |
| **IPU Upgrade** | **PCNNP 740 Opt** | `optimized_models/ipu/PCNNP740.BIN` | IPU / FP16 | `384×256` | `1,165,700 B` | Animal: +8.4 pp Clean, +15.5 pp Low-Light, 9.2× Small, 2.1× Lower FP |
| **IPU Upgrade** | **PCNNP 744 v2** | `optimized_models/ipu/PCNNP744_V2.BIN` | IPU / FP16 | `384×256` | `1,543,790 B` | Bird (**High Recall**): CUB-5 Body AP `0.869`, Eye30 `0.593` |
| **IPU Upgrade** | **PCNNP 744 v3** | `optimized_models/ipu/PCNNP744_V3.BIN` | IPU / FP16 | `384×256` | `1,543,790 B` | Bird (**Ultra-Low FP**): 94.5% Clean Frames, **14.5× Lower FP**, Wild Prec `0.830` |
| **IPU Upgrade** | **PCNNP 750 Opt** | `optimized_models/ipu/PCNNP750.BIN` | IPU / FP16 | `384×256` | `1,130,174 B` | Vehicle: +12.1 pp Low-Light FrontCab, 2.9× Small, Blur/Occl Rider Helmet `0 → 0.071 / 0.056` |
| **IPU Upgrade** | **PCNNP 754 Opt** | `optimized_models/ipu/PCNNP754.BIN` | IPU / FP16 | `384×256` | `1,540,614 B` | Airplane: +9.4 pp Clean, +21.8 pp Low-Light, 27× Small, Cockpit `0.513 → 0.649` |
| **NeuPro-S Upgrade** | **QData Animal Opt** | `optimized_models/neupro_s/QDATA_ANI.BIN` | NeuPro-S / INT16 | `384×256` | `1,083,248 B` | Auto Animal: 3.46× Small F1, 27.9× Low-Light F1, 81.3% Bird Eye Recall, 0 Wraps |
| **NeuPro-S Upgrade** | **QData Vehicle Opt** | `optimized_models/neupro_s/QDATA_VEH.BIN` | NeuPro-S / INT16 | `384×256` | `1,042,864 B` | Auto Vehicle: 1.82× Clean F1, 16.1× Small F1, 40.1× Low-Light F1, 0 Wraps |
| **NeuPro-S New** | **BIRDNP** | `optimized_models/neupro_s/BIRDNP.BIN` | NeuPro-S / INT16 | `96×64` | `556,032 B` | High-Res Bird Eye Sub-Pixel Refiner + Twig Hard-Negative Filter (`495 µs` NPU) |
| **NeuPro-S New** | **FACENP v1** | `optimized_models/neupro_s/FACENP.BIN` | NeuPro-S / INT16 | `96×64` | `849,088 B` | High-Accuracy VIP Face Re-ID (`95.52%` LFW 10-Fold, `94.77%` Hard-Pose) |
| **NeuPro-S New** | **FACENP v2** | `optimized_models/neupro_s/FACENP_V2.BIN` | NeuPro-S / INT16 | `96×64` | `853,952 B` | Dual VIP Face Re-ID (`95.62%` LFW) + `96×64` 5-Pt Eye Refiner (Zero Extra NPU Ops) |
| **ARM64 New** | **LAND5MDL** | `optimized_models/arm64/LAND5MDL.BIN` | ARM64 / INT8 | `48×48` | `29,984 B` | Ultra-Lightweight 5-Point Facial Landmark Aligner (`0.32 MMACs`) |
| **ARM64 New** | **FACEMDL A1a** | `optimized_models/arm64/FACEMDL_A1A.BIN` | ARM64 / INT8 | `64×64` | `106,592 B` | All-Mode CPU Face Re-ID Fallback (`92.03%` LFW, `2.98 MMACs`) |

#### Profile Selection Guide
- **Bird Detection (`PCNNP744_V2` vs `PCNNP744_V3`)**: Use **`PCNNP744_V3.BIN`** for dense foliage, twigs, reeds, and high-contrast backgrounds (`94.5%` zero-FP clean frames; `96.0%` with `BIRDNP.BIN`); use **`PCNNP744_V2.BIN`** for open skies and maximum long-range small-bird recall (`0.620` `<64px` Body AP; `52.5%` eye recall and `2.40 px` median error with `BIRDNP.BIN`).
- **Face Recognition (`FACENP_V2` vs `FACENP` vs `FACEMDL_A1A`)**: Use **`FACENP_V2.BIN`** by default (top clean Re-ID plus `96×64` eye refinement at zero extra NPU cost); use **`FACENP.BIN`** when v1 compatibility is required; use **`FACEMDL_A1A.BIN` + `LAND5MDL.BIN`** for CPU-only / all-mode coverage.

---

### 3. Detailed Benchmark Results

All models were evaluated on strictly held-out unseen test sets (zero train/test overlap) at their target deployment precision (FP16 / INT16 QAT / INT8).

#### 3.1 IPU Primary Subject Detectors (Stock vs Optimized)

![EXPEED 7 IPU Models Benchmark](benchmarks/charts/ipu_5models_benchmark.png)

**Summary Scorecard (Source: `benchmarks/ipu_pcnnp_benchmark.json`)**

| Model | Eval Frames | Clean / CUB-5 | Hard 4-Split Mean mAP | Small `<64px` | Low-Light High-ISO | Defocus Blur | Clutter Occl | Zero-FP Clean % | Neg FP/img | Latency Delta |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **744 Bird (Stock)** | 1,315 | Body `0.076` / Head `0.453` / Eye30 `0.378` | — | Eye30 `0.006` | Eye30 `0.253` | Eye30 `0.324` | Eye30 `0.587` | `59.0%` | `0.940` | — |
| **744 Bird v2 (Recall)** | 1,315 | Body **`0.869`** / Head **`0.640`** / Eye30 **`0.593`** | — | Eye30 `0.269` (**42×**) | Eye30 **`0.587`** | Eye30 **`0.558`** | Eye30 **`0.730`** | `82.0%` | `0.220` | `0.0 ms` |
| **744 Bird v3 (Low FP)** | 1,315 | Body `0.824` / Head `0.610` / Eye30 `0.574` | — | Eye30 **`0.278`** (**43×**) | Eye30 `0.568` | Eye30 `0.524` | Eye30 `0.714` | **`94.5%`** | **`0.065`** (**14.5×↓**) | `0.0 ms` |
| **754 Airplane (Stock→Opt)** | 928 | `0.441 →` **`0.535`** | `0.168 →` **`0.280`** | `0.002 →` **`0.049`** (**27×**) | `0.116 →` **`0.334`** | `0.274 →` **`0.341`** | `0.278 →` **`0.398`** | `100.0% → 99.1%` | `0.000 → 0.009` | `0.0 ms` |
| **700 People (Stock→Opt)** | 930 | `0.288 →` **`0.289`** | `0.128 →` **`0.154`** | `0.007 →` **`0.019`** (**2.6×**) | `0.080 →` **`0.140`** | `0.185 →` **`0.205`** | `0.239 →` **`0.253`** | `92.3% →` **`93.6%`** | `0.105 →` **`0.086`** | `0.0 ms` |
| **740 Animal (Stock→Opt)** | 930 | `0.489 →` **`0.574`** | `0.145 →` **`0.257`** | `0.010 →` **`0.093`** (**9.2×**) | `0.023 →` **`0.177`** | `0.198 →` **`0.306`** | `0.350 →` **`0.450`** | `90.0% →` **`95.5%`** | `0.114 →` **`0.055`** | `0.0 ms` |
| **750 Vehicle (Stock→Opt)** | 930 | `0.161 →` **`0.173`** | `0.057 →` **`0.091`** | `0.006 →` **`0.017`** (**2.9×**) | `0.019 →` **`0.076`** | `0.105 →` **`0.151`** | `0.097 →` **`0.118`** | `98.2% → 97.3%` | `0.018 → 0.032` | `0.0 ms` |

<details>
<summary>Expand per-split & per-class IPU breakdown</summary>

**PCNNP 744 Bird Per-Split Breakdown (Body AP50 / Head AP50 / Eye AP30 / Eye AP50)**

| Split | Stock 744 | PCNNP744_V2 | PCNNP744_V3 |
|---|---:|---:|---:|
| Standard CUB Test (200) | `0.061 / 0.688 / 0.721 / 0.502` | **`0.959 / 0.839 / 0.819`** `/ 0.660` | `0.954 / 0.813 / 0.788 /` **`0.662`** |
| Small Bird `<64px` (200) | `0.053 / 0.011 / 0.006 / 0.000` | **`0.620 / 0.177`** `/ 0.269 /` **`0.085`** | `0.509 / 0.152 /` **`0.278`** `/ 0.076` |
| Low-Light High-ISO (200) | `0.093 / 0.450 / 0.253 / 0.114` | **`0.951 / 0.708 / 0.587 / 0.378`** | `0.906 / 0.670 / 0.568 / 0.359` |
| Defocus / Motion Blur (200) | `0.089 / 0.569 / 0.324 / 0.231` | **`0.897 / 0.720 / 0.558`** `/ 0.351` | `0.857 / 0.700 / 0.524 /` **`0.361`** |
| Cluttered / Occluded (200) | `0.083 / 0.546 / 0.587 / 0.415` | **`0.918 / 0.753 / 0.730 / 0.628`** | `0.892 / 0.714 / 0.714 / 0.612` |
| OOD COCO Wild Birds (114) | Body AP `0.074` / Prec `0.277` | Body AP **`0.170`** / Prec `0.681` | Body AP `0.163` / Prec **`0.830`** |

**PCNNP 754 / 700 / 740 / 750 Key Per-Class Gains (Clean & Low-Light)**

| Model | Clean Class AP (Stock → Opt) | Low-Light Class AP (Stock → Opt) |
|---|---|---|
| **754 Airplane** | Fuselage `0.329→0.413` · Nose `0.482→0.542` · **Cockpit `0.513→0.649`** | Fuselage `0.182→0.373` · Nose `0.165→0.394` · **Cockpit `0.000→0.235`** |
| **700 People** | Body `0.306→0.284` · Face `0.234→0.241` · Head `0.325→0.341` | Body `0.077→0.129` · **Face `0.053→0.111`** · **Head `0.110→0.179`** |
| **740 Animal** | **Body `0.175→0.411`** · Head `0.623→0.640` · Eye `0.670→0.670` | Body `0.007→0.056` · **Head `0.041→0.221`** · **Eye `0.020→0.255`** |
| **750 Vehicle** | Body `0.051→0.062` · FrontCab `0.383→0.383` · **Helmet `0.050→0.075`** | Body `0.002→0.023` · **FrontCab `0.056→0.176`** · **Helmet `0.000→0.029`** |

</details>

---

#### 3.2 NeuPro-S Auto-Mode Detectors (Animal / Vehicle) & `BIRDNP.BIN` Cascade

![EXPEED 7 NeuPro-S Detectors and BIRDNP Benchmark](benchmarks/charts/neupro_s_detectors_and_birdnp.png)

**Auto-Mode NeuPro-S Detectors (Strictly Unseen Held-Out: 1,400 Animal / 1,349 Vehicle Images)**

| Model | Clean F1 (Det Rate) | Small `<64px` F1 (Det Rate) | Low-Light F1 (Det Rate) | Defocus Blur F1 | Clutter Occl F1 | Zero-FP Clean % (FP/img) | INT16 Wraps |
|---|---:|---:|---:|---:|---:|---:|---:|
| **QData Animal (Stock)** | `44.7%` (`61.0%`) | `12.8%` (`14.0%`) | `0.7%` (`0.7%`) | `27.1%` | `31.6%` | `87.3%` (`0.137`) | `4,444` |
| **QDATA_ANI.BIN (Opt)** | **`53.7%`** (**`70.6%`**) | **`44.4%`** (**`42.7%`**, **3.46×**) | **`19.8%`** (**`28.7%`**, **27.9×**) | **`43.4%`** | **`43.5%`** | **`95.0%`** (**`0.057`**, 2.4×↓) | **`0`** |
| **QData Vehicle (Stock)** | `19.0%` (`35.6%`) | `1.7%` (`1.3%`) | `0.5%` (`1.3%`) | `7.8%` | `12.0%` | `96.7%` (`0.033`) | `2,529` |
| **QDATA_VEH.BIN (Opt)** | **`34.6%`** (**`59.9%`**, **1.82×**) | **`27.7%`** (**`26.7%`**, **16.1×**) | **`19.3%`** (**`38.7%`**, **40.1×**) | **`24.1%`** (**3.09×**) | **`26.6%`** (**2.21×**) | **`95.3%`** (`0.047`) | **`0`** |

- **`QDATA_ANI.BIN` Bird-Eye Sub-Part Gains**: Clean CUB Bird Eye Recall `54.3% →` **`81.3%`** (+26.9 pp), Low-Light `0.0% →` **`27.4%`**, Defocus Blur `17.7% →` **`61.3%`**, Clutter/Occl `32.3% →` **`59.7%`**.

**`BIRDNP.BIN` Two-Stage `96×64` Refiner & Twig Filter (`495 µs` NPU / `< 1.0 ms` End-to-End)**
- **Standalone Metrics**: CUB vs Hard-Neg Twig Filter **ROC-AUC = `0.9749`** (`0.9458` combined with OOD wild COCO); `96×64` bird-eye median error **`2.60 px`** (NME `3.76%`, PCK@0.05 = `76.9%`, PCK@0.10 = `91.8%`), eye visibility AUC = `0.9198`.

| Stage-1 Detector | Non-Bird Clean % (Alone → +BIRDNP) | Non-Bird FP/img (Alone → +BIRDNP) | `<64px` Eye Recall (384 → +96×64) | `<64px` Eye PCK@0.05 | `<64px` Median Eye Err |
|---|---:|---:|---:|---:|---:|
| **Stock 744** | `59.0% →` **`69.5%`** | `0.940 →` **`0.595`** (36.7% vetoed) | `1.0% →` **`13.2%`** | `0.5% →` **`5.4%`** | `8.19 → 24.42 px` (2→27 dets) |
| **PCNNP744_V2** | `82.0% →` **`87.5%`** | `0.220 →` **`0.160`** (27.3% vetoed) | `35.3% →` **`52.5%`** | `19.6% →` **`43.1%`** (**2.20×**) | `6.50 →` **`2.40 px`** (**2.71×↓**) |
| **PCNNP744_V3** | `94.5% →` **`96.0%`** | `0.065 →` **`0.050`** (**18.8×↓ vs Stock**) | `33.8% →` **`45.1%`** | `20.6% →` **`36.3%`** (**1.76×**) | `6.25 →` **`2.55 px`** (**2.45×↓**) |

---

#### 3.3 Face Recognition (VIP Re-ID) & `96×64` High-Res Eye Refinement

![Face Re-ID and 96x64 Eye Refinement Benchmark](benchmarks/charts/face_reid_and_eye_benchmark.png)

**Official LFW 6,000-Pair 10-Fold Cross-Validation (Source: `benchmarks/face_reid_benchmark.json`)**

| Model | Engine / Size | LFW Clean (6,000p) | BBox Drift (6,000p) | Low-Res Defocus (6,000p) | Hard Pose (1,053p) | Hard Pose + Drift (1,053p) |
|---|---|---:|---:|---:|---:|---:|
| **Stock (No Identity Engine)** | — | `50.00%` | `50.00%` | `50.00%` | `50.00%` | `50.00%` |
| **FACEMDL_A1A.BIN** | ARM64 INT8 (`107 KB`) | `92.03%` | `90.65%` | `90.80%` | `91.54%` | `89.08%` |
| **FACENP.BIN (v1)** | NeuPro-S INT16 (`849 KB`) | `95.52%` (`AUC 0.9869`) | `94.87%` | `94.50%` | **`94.77%`** | **`93.45%`** |
| **FACENP_V2.BIN (v2)** | NeuPro-S INT16 (`854 KB`) | **`95.62%`** (`AUC 0.9870`) | **`94.98%`** | **`94.80%`** | `94.39%` | `93.25%` |

**`FACENP_V2.BIN` `96×64` 5-Point Eye Refinement vs `48×48` Aligner (7,701 Faces, Zero Extra NPU Ops)**

| Condition | 48×48 Eye NME | **96×64 FACENP_V2 Eye NME** | 48×48 5-Pt NME | **96×64 FACENP_V2 5-Pt NME** | 48×48 5-Pt Fail >10% | **96×64 Fail >10%** |
|---|---:|---:|---:|---:|---:|---:|
| **LFW Clean** | `7.98%` | **`7.69%`** | `9.39%` | **`8.54%`** | `31.1%` | **`22.0%`** |
| **BBox Drift** | `10.32%` | **`8.26%`** (**-20.0%**) | `11.98%` | **`9.02%`** (**-24.7%**) | `46.7%` | **`22.6%`** (**Halved**) |
| **Low-Res Defocus** | `9.12%` | **`7.48%`** (**-18.0%**) | `10.62%` | **`8.34%`** (**-21.5%**) | `40.7%` | **`19.6%`** (**Halved**) |

> Quantization Fidelity: Zero INT32 overflows and zero INT16 wrap-arounds across `53,941` evaluated faces (`30,838` for `FACENP.BIN` + `23,103` for `FACENP_V2.BIN`), with FP32-vs-INT16 mean cosine similarity of **`0.9963`**.

---

### 4. Checksum Verification

```bash
shasum -a 256 -c SHA256SUMS.txt
```
