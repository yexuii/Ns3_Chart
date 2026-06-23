# NS3 Funsim 论文图表生成指南

本文档记录从零开始生成 NS3 Funsim 项目论文第五章图表的完整步骤。

## 前置环境

```bash
# 系统依赖
sudo apt-get install -y gcc g++ cmake python3 python3-pip time fonts-noto-cjk

# Python 依赖
pip3 install networkx numpy matplotlib seaborn

# 克隆项目
git clone https://github.com/yexuii/ns3.git
cd ns3
```

## 第一步：编译

使用 optimized 模式编译，显著加速仿真运行（相比 debug 快 3-5 倍）：

```bash
CXXFLAGS=-w ./ns3 configure --build-profile=optimized --enable-examples --disable-tests --disable-werror --disable-warnings
./ns3 build sim reverie-evaluation-sigcomm2023
```

编译产出：
- `build/examples/Reverie/ns3.39-sim-optimized` — Funsim 数值仿真
- `build/examples/Reverie/ns3.39-reverie-evaluation-sigcomm2023-optimized` — 基线逐包仿真

## 第二步：修改绘图脚本路径

所有绘图脚本中 `BASE` 变量硬编码为作者本地路径，需替换为你的实际路径：

```bash
cd examples/Reverie

# 一键替换（将 $(pwd) 替换为你的实际路径）
sed -i "s|/home/admins/Desktop/numerical-simulation/examples/Reverie|$(pwd)|g" plot_*.py
```

## 第三步：运行基础对比实验

### 3.1 拓扑×流量对比实验

生成 `results_topology_default/` 目录，包含 20 组实验（5 拓扑 × 4 流量模式）：

```bash
bash run-topo-traffic-compare.sh topology_list.txt config-workload.txt
```

- 耗时：约 30-40 分钟（optimized 模式）
- 产出：`results_topology_default/{dp,ep,pp,tp}/results_{拓扑}_{消息大小}_{时间戳}/`
- 每组包含 `comparison_report.txt`（保真度和加速比报告）

### 3.2 交换机事件统计实验

生成 `results_original_only/` 目录，用于绘制事件占比图：

```bash
RESULT_BASE=results_original_only bash run-original-only.sh topology_list.txt config-workload.txt
```

- 耗时：约 20 分钟
- 产出：`results_original_only/results_{拓扑}_{消息大小}_{时间戳}/no_jump/original/task1.out`

> **注意**：3.1 和 3.2 可以在不同终端并行运行。

## 第四步：整理事件统计数据

`run-original-only.sh` 的输出结构和绘图脚本期望的不一致，需要重新组织。

绘图脚本期望：`results_original_only/{traffic}/results_{...}/original/task1.out`
实际输出：`results_original_only/results_{...}/no_jump/original/task1.out`

执行以下脚本整理数据：

```bash
cd results_original_only

mkdir -p dp ep pp tp

# 按时间戳排序获取结果目录（topology_list.txt 中顺序：前5=dp，6-10=ep，11-15=pp，16-20=tp）
RESULTS=($(ls -d results_*/ | sort -t_ -k5))

# dp (前5个)
for i in 0 1 2 3 4; do
    src="${RESULTS[$i]}"
    mkdir -p "dp/${src}original"
    cp "${src}no_jump/original/task1.out" "dp/${src}original/task1.out"
done

# ep (第6-10个)
for i in 5 6 7 8 9; do
    src="${RESULTS[$i]}"
    mkdir -p "ep/${src}original"
    cp "${src}no_jump/original/task1.out" "ep/${src}original/task1.out"
done

# pp (第11-15个)
for i in 10 11 12 13 14; do
    src="${RESULTS[$i]}"
    mkdir -p "pp/${src}original"
    cp "${src}no_jump/original/task1.out" "pp/${src}original/task1.out"
done

# tp (第16-20个)
for i in 15 16 17 18 19; do
    src="${RESULTS[$i]}"
    mkdir -p "tp/${src}original"
    cp "${src}no_jump/original/task1.out" "tp/${src}original/task1.out"
done

cd ..
```

## 第五步：生成图片

```bash
# 中文版图表 → evaluation_figures/
python3 plot_all_comparison.py
python3 plot_switch_event_ratio.py

# 英文版图表 → evaluation_figures_en/
python3 plot_all_comparison_en.py
python3 plot_switch_event_ratio_en.py
```

## 第六步（可选）：生成模型对比和消融实验图

### 6.1 DeepSeek 模型对比

```bash
bash run-model-topo-compare.sh model_topology_list.txt config-workload.txt
python3 plot_model_comparison.py
python3 plot_model_comparison_en.py
```

### 6.2 DCQCN 拥塞控制对比

```bash
RDMACC=1 bash run-model-topo-compare.sh model_topology_list_dcqcn.txt config-workload-dcqcn.txt
python3 plot_dcqcn_comparison.py
python3 plot_dcqcn_comparison_en.py
```

### 6.3 包喷洒对比

```bash
PACKET_SPRAYING=1 bash run-model-topo-compare.sh model_topology_list.txt config-workload.txt
python3 plot_spray_comparison.py
python3 plot_spray_comparison_en.py
```

## 输出目录结构

| 目录 | 内容 | 图数量 |
|------|------|--------|
| `evaluation_figures/fig1_speedup/` | 加速比折线图 | 8 |
| `evaluation_figures/fig2_fct_fidelity/` | FCT 保真度 (p50/p90/p99) | 32 |
| `evaluation_figures/fig5_combined_fidelity/` | 综合保真度 | 8 |
| `evaluation_figures/fig7_scatter/` | 加速比 vs 保真度散点图 | 1 |
| `evaluation_figures/fig_switch_event_ratio/` | 交换机事件占比 | 1 |
| `evaluation_figures_en/` | 英文版全套 | 50 |
| `evaluation_model_figures/` | 模型对比图（第六步） | - |

## 已知限制

以下图表因项目中缺少配置文件/脚本而无法生成：

| 图表 | 所需数据 | 缺失原因 |
|------|----------|----------|
| Fig 3 (PFC 保真度) | `results_topology_default3` | 项目中无 label=`default3` 的 topology_list 文件 |
| Fig 4 (FCT 拟合线图) | `results_topology_default3` | 同上 |
| Fig 6 (事件数对比) | `results_topology_default3` | 同上 |
| Fig 8 (时间分解) | `results_topology_default3` | 同上 |
| m4 流级仿真线 | `merged_results/` | 项目中无生成此数据的脚本 |

## 实验结果参考值

使用 optimized 编译运行的典型结果：

| 指标 | 结果范围 |
|------|----------|
| 加速比 | 1.42x ~ 1.84x |
| FCT 保真度 | 96.4% ~ 100% |
| 综合保真度 | 95.3% ~ 100% |
| 交换机事件占比 | DP/EP/PP ≈ 75%, TP ≈ 50% |

> **注**：论文中加速比为 2.4x-6.06x，差异原因是论文使用 debug 基线 vs optimized Funsim，而本指南两者均用 optimized 编译。
