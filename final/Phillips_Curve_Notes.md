# 📘 Phillips Curve — 期末复习笔记
**ECO2021 Basic Macroeconomics | Martin Shu | 2026**

> **考试信息速览**
> - 题型：24道选择题(24分) + 计算题(16分) + 简答题(20分)
> - 简答题重点：**AD-AS框架**及**菲利普斯曲线**相关机制

---

## 一、核心概念定义

### 1.1 菲利普斯曲线（Phillips Curve）

菲利普斯曲线由 **William Phillips** 于 **1958年** 提出，描述了**通货膨胀率**与**失业率**之间的**负相关**关系。

| 类型 | 形状 | 关键假设 |
|------|------|----------|
| **Short-Run Phillips Curve（SRPC）** | **向右下倾斜** | 预期通胀固定 |
| **Long-Run Phillips Curve（LRPC）** | **垂直线**（位于自然失业率） | 预期通胀=实际通胀 |

---

### 1.2 从AD-AS到菲利普斯曲线

| 经济状态 | Y vs Y* | 价格水平 | 失业率 vs u* | 通胀 |
|----------|---------|----------|-------------|------|
| **Recessionary Gap** | Y < Y* | P↓ | u > u* | 通胀↓ |
| **Expansionary Gap** | Y > Y* | P↑ | u < u* | 通胀↑ |

> AD-AS模型和Phillips Curve是同一枚硬币的两面：
> - AD右移 → Y↑, P↑ → 通胀↑, 失业率↓（沿SRPC向左上移动）
> - AD左移 → Y↓, P↓ → 通胀↓, 失业率↑（沿SRPC向右下移动）

---

## 二、短期菲利普斯曲线

### 2.1 SRPC的"政策菜单"幻觉

1960年代，政策制定者认为Phillips Curve提供了**政策菜单**：
- 低失业率 + 高通胀
- 低通胀 + 高失业率
- 中间任意组合

1960-1969年美国数据确实支持了这种稳定关系。**但这只是短期的、暂时的关系。**

### 2.2 弗里德曼-菲尔普斯批判（1968）

**Milton Friedman** 和 **Edmund Phelps** 提出**自然率假说（Natural-Rate Hypothesis）**：

> 失业率最终会回到其**自然率**，**无论通胀率是多少**。

- 基于**垂直的LRAS**：既然LRAS是垂直的，那么LRPC也必须是垂直的
- **短期**：通胀与失业存在trade-off
- **长期**：这种trade-off消失

---

## 三、长期菲利普斯曲线与预期通胀

### 3.1 预期通胀的作用

**每条SRPC对应一个特定的预期通胀率 $π^e$**：

$$\text{SRPC}: \quad \pi = \pi^e - \alpha(u - u^*)$$

| 条件 | 含义 |
|------|------|
| $\pi = \pi^e$ | 失业率 = 自然失业率（位于LRPC上） |
| $\pi > \pi^e$ | 失业率 < 自然失业率 |
| $\pi < \pi^e$ | 失业率 > 自然失业率 |

### 3.2 SRPC的移动

| 预期通胀变化 | SRPC移动方向 | 原因 |
|-------------|-------------|------|
| $\pi^e$↑ | SRPC **上移** | 在每一失业率水平，要求更高的通胀 |
| $\pi^e$↓ | SRPC **下移** | 在每一失业率水平，通胀更低 |

> **核心机制**：SRPC与LRPC在**$\pi = \pi^e$**处相交。每条SRPC只有一个点同时位于LRPC上。

---

## 四、从短期到长期的动态调整

### 4.1 扩张性货币政策的完整故事

```
Step 1: 初始 → π = π^e = 3%, u = u* = 5%（LRPC上A点）

Step 2: 央行降低利率 → AD右移 → Y↑, P↑
        → π = 6% (>3%), u = 4% (<5%)（沿SRPC₁移到B点）

Step 3: 工人和企业调整预期 → π^e 从3%升到6%
        → SRPC 上移（SRPC₁ → SRPC₂）
        → u 回到 5%（LRPC上C点）

结论：长期中，u回到u*，但π永久性升高到6%
```

### 4.2 AD-AS对应视角

```
短期：AD右移 → Y↑, P↑ → 扩张性缺口
长期：预期调整 → 工资要求↑ → SRAS左移 → Y回到Y*, P更高
```

---

## 五、NAIRU与反通胀

### 5.1 NAIRU（非加速通胀失业率）

**NAIRU** = Non-Accelerating Inflation Rate of Unemployment

- 在该失业率水平，通胀率**没有加速或减速的趋势**
- 在NAIRU：**实际通胀 = 预期通胀**
- $u < u^*$ → 实际通胀 > 预期通胀 → 通胀沿LRPC**加速**
- $u > u^*$ → 实际通胀 < 预期通胀 → 通胀沿LRPC**减速**

### 5.2 反通胀的成本（Disinflation Cost）

| 关系 | 数值 |
|------|------|
| 失业率每↑1个百分点 | 通胀率约↓0.55个百分点 |
| 从10%降至4%（5年） | 需要u高于u*约2.2个百分点持续5年 |
| 从10%降至4%（3年） | 需要u高于u*约3.6个百分点持续3年 |

---

## 六、沃尔克反通胀（Volcker Disinflation）

### 6.1 历史背景

- **1979年**：Paul Volcker 被任命为美联储主席
- 当时：u = 5.8%，核心通胀 ≈ 10%
- **1982年**：通胀降至 3.8%
- **代价**：美国经济进入衰退，1980-1985年累计超额失业率**12.7%**（假设u* = 6%）

### 6.2 沃尔克能做得更好吗？

| 批评观点 | 论据 |
|----------|------|
| 第一波加息**不持续** | 公众怀疑Fed对抗通胀的决心 |
| **缺乏可信度** | 增加了反通胀的失业成本 |
| 应保持高利率 | 一致性货币政策可降低通胀预期 |

---

## 七、卢卡斯批判（Lucas Critique）

**核心观点**：用历史数据估计的关系来预测**重大政策变化**的效果可能是**高度误导**的。

应用于反通胀：
- 如果工资制定者**相信**Fed承诺降低通胀
- 他们会预期未来通胀**低于过去** → SRPC直接**下移**
- → 可以在**不增加失业率**的情况下实现反通胀！

| 预期调整方式 | 反通胀成本 |
|-------------|-----------|
| **渐进调整**（Adaptive/Lagged） | 高失业率代价大 |
| **即时调整**（Instant/Rational） | 可无成本实现反通胀 |

---

## 八、预期管理与前瞻指引

### 8.1 可信度的关键作用

> 如果公众**不相信**央行承诺低通胀 → 反通胀必须承受**高失业率**

### 8.2 前瞻指引（Forward Guidance）

央行**提前**沟通未来政策意图，以**塑造公众今天的预期**。

| 时期 | 沟通方式 |
|------|----------|
| 2000年前 | 经济预测每年发布2次 |
| 2000年代初 | FOMC在会后发布会议纪要 |
| 2011年底 | Bernanke发布"点阵图"（Dot Plot）——委员会成员对未来利率的预测 |

### 8.3 可信央行的优势

可信央行 → 工人和企业降低通胀预期 → 设定更低工资和价格 → 低通胀更容易实现

---

## 九、自然失业率的决定因素

### 9.1 提高自然失业率的因素

| 因素 | 说明 |
|------|------|
| **慷慨的失业保险制度** | 降低找工作的紧迫性 |
| **高度就业保护** | 企业不愿雇人 |
| **高最低工资** | 减少低技能岗位 |
| **强大的工会谈判力** | 工资刚性 |

### 9.2 降低美国自然失业率的因素

| 因素 | 数据变化 |
|------|----------|
| **工会衰落** | 工会化率从1970s的25%降至约10% |
| **互联网** | 找工作更容易 |
| **劳动力老龄化** | 年轻人跳槽多，失业率高；年龄↑ → 失业率↓ |
| **监禁率上升** | 0.3%（1980s）→ 1%（现在）|

---

## 十、知识图谱：关键逻辑链条

```
短期Phillips Curve（SRPC）
    │
    ├── 向右下倾斜：π↑ ↔ u↓（Trade-off存在于短期）
    │
    ├── 每条SRPC对应一个固定的 π^e
    │
    └── π^e↑ → SRPC上移; π^e↓ → SRPC下移

长期Phillips Curve（LRPC）
    │
    └── 垂直线（位于u*）：无论π多少，u终将回到u*

AD-AS ↔ Phillips Curve对应关系
    │
    ├── AD右移 → 沿SRPC向左上移（π↑, u↓）
    ├── AD左移 → 沿SRPC向右下移（π↓, u↑）
    ├── SRAS左移 → SRPC右移（Stagflation）
    └── SRAS右移 → SRPC左移
```

---

## 十一、模拟考题

### ✅ 选择题（Multiple Choice）

**Q1.** According to the short-run Phillips curve, which would result in low rates of unemployment?
- A. A negative supply shock
- B. A lower inflation rate
- C. A higher inflation rate ✓
- D. Higher interest rates

**Q2.** Where does the short-run Phillips curve intersect the long-run Phillips curve?
- A. At the point where actual inflation equals expected inflation ✓
- B. At the point where inflation and unemployment are equal
- C. At the natural rate of inflation
- D. There is no intersection

**Q3.** In the long run, expansionary monetary policy will:
- A. Reduce unemployment and increase inflation
- B. Reduce unemployment without affecting inflation
- C. Increase inflation without affecting unemployment ✓
- D. Reduce both inflation and unemployment

**Q4.** The NAIRU is the unemployment rate at which:
- A. Inflation is zero
- B. The inflation rate has no tendency to increase or decrease ✓
- C. The economy is in a recession
- D. Actual inflation exceeds expected inflation

**Q5.** If expected inflation increases, the short-run Phillips curve:
- A. Shifts downward
- B. Shifts upward ✓
- C. Becomes flatter
- D. Does not change

**Q6.** The Lucas Critique suggests that:
- A. The Phillips curve is always stable
- B. Disinflation must always cause high unemployment
- C. Historical relationships may break down when policy changes significantly ✓
- D. Fiscal policy is always superior to monetary policy

**Q7.** Forward guidance refers to:
- A. The central bank setting future interest rates today
- B. The central bank communicating future policy intentions to shape expectations ✓
- C. The government announcing future tax rates
- D. Banks predicting future inflation rates

**Q8.** Which of the following tends to REDUCE the natural rate of unemployment?
- A. Generous unemployment insurance
- B. High minimum wages
- C. Strong labor unions
- D. The Internet making job searches easier ✓

---

### ✅ 计算题（Calculation Questions）

**Q9.** 假设自然失业率 $u^* = 5\%$，当前实际失业率 $u = 3\%$，预期通胀率 $\pi^e = 2\%$，实际通胀率 $\pi = 5\%$。

**(a)** 当前经济处于什么状态？（扩张性缺口还是衰退性缺口？）

$u = 3\% < u^* = 5\%$ → **扩张性缺口（Expansionary Gap）**。实际通胀(5%) > 预期通胀(2%)。

**(b)** 长期中，预期通胀调整后，失业率和通胀率将如何变化？

长期中：$\pi^e$ 从2%上升到5%，SRPC上移，失业率回到 $u^* = 5\%$，通胀率保持在5%。

---

**Q10.** 某国通胀率为10%，目标为4%。已知失业率每上升1个百分点，通胀率下降约0.55个百分点。

**(a)** 若计划在5年内将通胀降至4%，需要失业率高于自然率多少？

$$\text{需降低通胀} = 10\% - 4\% = 6\%$$

$$\text{每年降低} = 6\% / 5 = 1.2\%$$

$$\text{超额失业率} = 1.2\% / 0.55 = \mathbf{2.18\%}$$

**(b)** 若在3年内完成，需要多少？

$$\text{每年降低} = 6\% / 3 = 2\%$$

$$\text{超额失业率} = 2\% / 0.55 = \mathbf{3.64\%}$$

**越快反通胀，失业代价越大。**

---

### ✅ 简答题（Short Answer）

**Q11.** 解释为什么长期菲利普斯曲线是垂直的，而短期菲利普斯曲线是向右下倾斜的。

> **短期（SRPC向右下倾斜）**：
> - 预期通胀固定
> - 央行降低利率 → AD右移 → Y↑, P↑ → π↑, u↓（沿SRPC移动）
> - 工人和企业尚未调整通胀预期
>
> **长期（LRPC垂直）**：
> - 预期通胀完全调整
> - 工人要求更高工资以补偿更高通胀 → SRAS左移 → Y回到Y*, u回到u*
> - 无论通胀率多高，失业率最终回到自然率
> - 长期中货币政策只影响通胀，不影响实际变量

**Q12.** 用菲利普斯曲线和AD-AS模型分析Volcker反通胀。

> **(a) 用AD-AS模型描述**：
> - Volcker收紧货币政策 → MS↓ → r↑ → AD左移
> - 短期：Y↓（衰退性缺口）, P↓（反通胀）
> - 若公众相信Fed承诺 → π^e↓ → SRAS右移 → 加速恢复
>
> **(b) 用Phillips Curve描述**：
> - 初始：高π, u ≈ u*（但π > π^e）
> - 紧缩政策 → 沿SRPC移动 → π↓, u↑
> - 若预期调整（π^e↓）→ SRPC下移 → u回到u*，π更低
>
> **(c) 历史教训**：
> - Volcker反通胀成功但代价大（1980-85超额失业12.7%）
> - 原因可能是Fed缺乏可信度 → 预期调整缓慢
> - Lucas Critique：如果Fed从一开始就非常可信，反通胀可能几乎没有失业代价

---

## 十二、重点公式汇总

| 公式/概念 | 内容 |
|-----------|------|
| SRPC | $\pi = \pi^e - \alpha(u - u^*)$ |
| 长期条件 | $u = u^*$, $\pi = \pi^e$ |
| NAIRU | $\pi = \pi^e$ 且无趋势变化的u水平 |
| 反通胀代价 | $\Delta u \approx \Delta \pi / 0.55$ |
| SRPC移动 | $\pi^e$↑ → SRPC↑; $\pi^e$↓ → SRPC↓ |

---

## 十三、易错点辨析

| 易混淆概念 | 正确理解 |
|------------|----------|
| **SRPC vs LRPC** | SRPC有trade-off；LRPC完全没有 |
| **沿SRPC移动vs SRPC平移** | 沿 = 预期不变下AD移动；平移 = 预期变化 |
| **NAIRU = 自然率** | 两者等价，是通胀既不加速也不减速的失业率 |
| **反通胀vs通缩** | 反通胀 = 降低通胀率（仍为正）；通缩 = 价格水平下降（负通胀） |
| **Lucas Critique核心** | 重大政策变化会改变行为，历史关系不再可靠 |

---

*本笔记基于 ECO2021 April 16 & 21, 2026 Phillips Curve PPT 整理。*
