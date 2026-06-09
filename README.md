# README: Random Sensor Protection Experiment

## 中文说明

### 1. 程序用途

本 MATLAB 程序用于验证 sensor protection 方法在随机离散事件系统（DES）中的有效性。程序不只复现论文中的固定小例子，而是随机生成多个 DES，并在传感器删除攻击和插入攻击下测试：

```text
保护前系统是否会产生 unsafe / incorrect estimation；
应用 sensor protection 后，是否能恢复 correct estimation；
算法是否能用较低保护代价实现 CE = 1。
```

主程序为：

```matlab
random_sensor_protection_experiment.m
```

### 2. 总体设计思路

程序的核心流程如下。

1. 随机生成 deterministic finite automaton：

   ```text
   G = (X, E, delta, x0)
   ```

   每个系统包含若干状态、事件、可观事件和不可观事件。

2. 随机选择攻击通道：

   ```text
   E_era : 可被删除攻击的传感器事件
   E_ins : 可被插入攻击的传感器事件
   ```

3. 构造 nominal observer 作为 supervisor estimate。

   supervisor 状态不是手工指定的状态，而是一个状态估计集合：

   ```text
   y = 当前观测下所有可能的 plant states
   ```

4. 构造 all-sensor-attack estimator (ASA)。

   ASA 状态为：

   ```text
   (x, y)
   ```

   其中 `x` 是真实 plant state，`y` 是 supervisor/observer 的估计集合。

5. 判断 correct estimation。

   如果真实状态不在估计集合中：

   ```text
   x notin y
   ```

   则认为该 ASA 状态是 unsafe / inconsistent。

   程序采用严格判据：

   ```text
   CE = 1 iff reachable unsafe states = 0
   ```

6. 迭代执行 sensor protection。

   如果存在 unsafe state，程序提取一条 witness path，并从该路径中找出可保护的攻击事件，形成 hitting constraint。随后求解 minimum-cost hitting set，更新保护集合并重建 ASA，直到没有 reachable unsafe states。

### 3. 重要参数

程序开头的 `cfg` 结构体包含主要实验参数。

```matlab
cfg.numTrials = 100;
```

随机实验次数。数值越大，统计结果越稳定，但运行时间也会增加。

```matlab
cfg.numStates = 10;
```

每个随机 DES 的 plant 状态数。

```matlab
cfg.numEvents = 6;
```

事件总数。

```matlab
cfg.numObservable = 5;
```

可观事件数量。剩余事件为不可观事件。

```matlab
cfg.transitionDensity = 0.32;
```

随机转移密度。数值越大，系统转移越复杂，ASA 规模通常越大。

```matlab
cfg.attackProbability = 0.35;
```

每个可观事件被选为插入攻击或删除攻击通道的概率。

```matlab
cfg.costMin = 1;
cfg.costMax = 10;
```

传感器事件保护代价的随机取值范围。

```matlab
cfg.maxIterations = 30;
```

sensor protection 算法的最大迭代次数。

```matlab
cfg.initialCERateTarget = 0.20;
```

用于控制随机样本中约有 20% 的系统在保护前天然满足 CE。这样 Figure 2 中保护前的 CE 不会全部接近 0，图像更便于展示保护前后差异。

```matlab
cfg.maxPairsFigure1 = 24;
```

Figure 1 中最多显示多少组 before/after paired samples。减少点和连线数量可以让图更清晰。

```matlab
cfg.showFigures = true;
cfg.saveFigures = false;
```

当前设置表示 MATLAB 运行后只弹出 figure，不自动保存图片。用户可以在 MATLAB 图窗中手动另存。

### 4. 输出图像含义

程序会生成三张 figure。

#### Figure 1

```text
reachable unsafe states (CE = 1 at 0)
```

该图比较保护前后 reachable unsafe states 的数量。绿色点落到 0 表示 `CE = 1`，即实现 correct estimation。

#### Figure 2

```text
CE
```

该图比较保护前后随机系统满足 correct estimation 的比例。Before 表示保护前，After 表示应用 sensor protection 后。

#### Figure 3

```text
protection cost vs unsafe states before protection
```

该图展示保护前系统的脆弱程度与最终最小保护代价之间的关系。它用于说明为什么需要 optimal sensor protection，而不是简单保护所有传感器。

### 5. 运行方式

在 MATLAB 中进入程序所在文件夹，然后运行：

```matlab
run('random_sensor_protection_experiment.m')
```

程序会打印实验统计结果，并弹出三张 figure。

---

## English Description

### 1. Purpose

This MATLAB program evaluates the effectiveness of the sensor protection method on randomly generated discrete-event systems (DES). Instead of using only a fixed illustrative example, the program generates multiple random DES models and tests whether sensor protection can recover correct estimation under sensor insertion and erasure attacks.

The main script is:

```matlab
random_sensor_protection_experiment.m
```

### 2. Overall Design

The experiment follows the steps below.

1. Randomly generate a deterministic finite automaton:

   ```text
   G = (X, E, delta, x0)
   ```

2. Randomly select attackable sensor channels:

   ```text
   E_era : events vulnerable to erasure attacks
   E_ins : events vulnerable to insertion attacks
   ```

3. Construct the nominal observer as the supervisor estimate.

   Each supervisor state is an estimate set:

   ```text
   y = possible plant states under the current observation
   ```

4. Construct the all-sensor-attack estimator (ASA).

   Each ASA state is:

   ```text
   (x, y)
   ```

   where `x` is the actual plant state and `y` is the supervisor estimate under corrupted observations.

5. Check correct estimation.

   A state is unsafe / inconsistent if:

   ```text
   x notin y
   ```

   The experiment uses the strict criterion:

   ```text
   CE = 1 iff reachable unsafe states = 0
   ```

6. Synthesize sensor protection.

   If a reachable unsafe state exists, the algorithm extracts a witness path and collects the protectable attack channels appearing in that path. These channels form a hitting constraint. The algorithm then solves a minimum-cost hitting-set problem, updates the protected event set, reconstructs the ASA, and repeats until no reachable unsafe state remains.

### 3. Important Parameters

The main parameters are defined in the `cfg` structure at the beginning of the script.

```matlab
cfg.numTrials = 100;
```

Number of random trials.

```matlab
cfg.numStates = 10;
```

Number of plant states in each random DES.

```matlab
cfg.numEvents = 6;
```

Total number of events.

```matlab
cfg.numObservable = 5;
```

Number of observable events. The remaining events are unobservable.

```matlab
cfg.transitionDensity = 0.32;
```

Density of randomly generated transitions.

```matlab
cfg.attackProbability = 0.35;
```

Probability that an observable event is selected as an insertion- or erasure-attackable event.

```matlab
cfg.costMin = 1;
cfg.costMax = 10;
```

Range of random protection costs.

```matlab
cfg.maxIterations = 30;
```

Maximum number of protection synthesis iterations.

```matlab
cfg.initialCERateTarget = 0.20;
```

Target fraction of random systems that already satisfy CE before protection. This makes the before/after CE comparison more readable.

```matlab
cfg.maxPairsFigure1 = 24;
```

Maximum number of paired samples shown in Figure 1.

```matlab
cfg.showFigures = true;
cfg.saveFigures = false;
```

The current setting displays MATLAB figures without automatically saving them. The user can export the figures manually.

### 4. Figure Interpretation

The program produces three figures.

#### Figure 1

This figure compares the number of reachable unsafe states before and after protection. The label `CE = 1 at 0` means that correct estimation is achieved when the number of reachable unsafe states is zero.

#### Figure 2

This figure compares the CE value before and after protection. A higher CE value means that a larger fraction of random systems achieves correct estimation.

#### Figure 3

This figure shows the relationship between the minimum protection cost and the number of unsafe states before protection. It demonstrates why optimal sensor protection is necessary.

### 5. How to Run

Open MATLAB, enter the folder containing the script, and run:

```matlab
run('random_sensor_protection_experiment.m')
```

The program prints summary statistics and displays the figures.

