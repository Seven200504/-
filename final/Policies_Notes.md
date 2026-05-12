# 📘 Macroeconomic Policies — 期末复习笔记
**ECO2021 Basic Macroeconomics | Martin Shu | 2026**

> **考试信息速览**
> - 题型：24道选择题(24分) + 计算题(16分) + 简答题(20分)
> - 计算题重点：**财政乘数**、**Taylor Rule**计算
> - 简答题重点：**AD-AS框架中的政策效果**、**挤出效应**、**自动稳定器**

---

## 一、财政政策（Fiscal Policy）

### 1.1 财政政策三大工具

| 工具 | 符号 | 说明 |
|------|------|------|
| **Government Purchases** | G | 政府购买商品和服务（直接计入GDP） |
| **Transfer Payments** | TR | 转移支付（社保、失业金等） |
| **Taxes** | T | 税收 |

$$\text{Budget Balance} = T_{net} - G, \quad \text{where } T_{net} = \text{Taxes} - \text{Transfer Payments}$$

### 1.2 扩张性 vs 紧缩性财政政策

| 方向 | 具体措施 | AD移动 | 短期效果 |
|------|----------|--------|----------|
| **Expansionary**（扩张性） | G↑ 或 T↓ 或 TR↑ | **AD右移** | P↑, Y↑ |
| **Contractionary**（紧缩性） | G↓ 或 T↑ 或 TR↓ | **AD左移** | P↓, Y↓ |

### 1.3 不同初始状态下的政策效果

| 初始状态 | 扩张性财政 | 紧缩性财政 |
|----------|-----------|-----------|
| **长期均衡** | 制造**扩张性缺口**（通胀↑） | 制造**衰退性缺口** |
| **衰退性缺口** | 帮助经济**恢复**长期均衡 ✓ | 恶化衰退 ✗ |
| **扩张性缺口** | 加剧过热 ✗ | 帮助经济**降温** ✓ |

---

## 二、财政乘数（Fiscal Multipliers）⭐ 计算题必考

### 2.1 政府购买乘数

$$\boxed{\text{Government Purchase Multiplier} = \frac{\Delta Y}{\Delta G} = \frac{1}{1 - MPC}}$$

**推导过程**（MPC = 0.5）：
$$\Delta Y = 1 + 0.5 + 0.25 + 0.125 + \cdots = \frac{1}{1 - 0.5} = 2$$

| MPC | 政府购买乘数 |
|-----|-------------|
| 0.5 | $1/(1-0.5) = 2$ |
| 0.9 | $1/(1-0.9) = 10$ |

### 2.2 税收乘数

$$\boxed{\text{Tax Multiplier} = \frac{\Delta Y}{\Delta T} = -\frac{MPC}{1 - MPC}}$$

**推导过程**（MPC = 0.9）：
$$\Delta Y = 0.9 + 0.81 + 0.729 + \cdots = \frac{0.9}{1 - 0.9} = 9$$
$$\frac{\Delta Y}{\Delta T} = \frac{9}{-1} = -9$$

| MPC | 税收乘数 |
|-----|----------|
| 0.5 | $-0.5/(1-0.5) = -1$ |
| 0.9 | $-0.9/(1-0.9) = -9$ |

### 2.3 两个乘数的比较

| 乘数 | 公式 | 关键差异 |
|------|------|----------|
| **政府购买乘数** | $\frac{1}{1-MPC}$ | G**直接**计入GDP |
| **税收乘数** | $-\frac{MPC}{1-MPC}$ | 减税的直接收益**不**计入GDP，只通过C间接影响 |

> ⚠️ **政府购买乘数 > |税收乘数|**：因为G直接贡献GDP，而减税只通过增加可支配收入间接影响消费。

---

## 三、挤出效应（Crowding Out Effect）

### 3.1 机制

```
政府增加支出 G↑
    ↓
财政赤字↑
    ↓
政府借款↑ → 可贷资金供给↓（或需求↑）
    ↓
利率 r↑
    ↓
私人投资 I↓（被"挤出"）
    ↓
消费 C↓（借贷成本↑）、净出口 NX↓（资本流入 → 汇率↑）
    ↓
AD的净增加量 < 乘数预测值
```

### 3.2 AD-AS图示

```
初始：AD₀ ∩ SRAS 于 E₁
G↑ → AD 右移至 AD₁ → E₂（P₂, Y₂）
但挤出效应 → 部分抵消 → AD 退回至 AD₂ → E₃（P < P₂, Y < Y₂）
```

### 3.3 挤出效应与长期增长

- 高政府支出挤出私人投资
- 资本积累是长期增长的关键渠道
- **持续高政府支出可能损害长期增长**

---

## 四、财政政策时滞与自动稳定器

### 4.1 三大时滞

| 时滞类型 | 原因 |
|----------|------|
| **决策时滞（Decision Lag）** | 预算变动需立法机构批准；重大变动引发争议 |
| **执行时滞（Implementation Lag）** | 官僚主义导致的延迟 |
| **效果时滞（Effect Lag）** | 家庭和企业可能不会立即响应 |

### 4.2 自动稳定器（Automatic Stabilizers）

**无需政策制定者明确行动即可自动调节**的政策：

| 自动稳定器 | 衰退中的机制 |
|------------|-------------|
| **失业保险（Unemployment Insurance）** | 失业↑ → 自动发放补助 → 维持购买力 → AD不降太多 |
| **累进所得税（Progressive Income Tax）** | 收入↓ → 税收降幅 > 收入降幅 → 可支配收入降幅较小 → AD更稳定 |

---

## 五、货币政策（Monetary Policy）

### 5.1 央行的三大政策工具

| 工具 | 说明 |
|------|------|
| **Open Market Operations（公开市场操作）** | 买卖政府债券调节货币供给 |
| **Reserve Requirements（准备金要求）** | 调节银行必须持有的准备金比例 |
| **Discount Rate（贴现率）** | 央行向商业银行贷款的利率 |

### 5.2 扩张性 vs 紧缩性货币政策

| 方向 | 操作 | MS | r | AD | 短期效果 |
|------|------|----|---|----|----------|
| **Expansionary** | 购买债券/逆回购 | ↑ | ↓ | **右移** | P↑, Y↑ |
| **Contractionary** | 出售债券/停止逆回购 | ↓ | ↑ | **左移** | P↓, Y↓ |

### 5.3 传导机制

$$\text{OMO购买债券} \rightarrow MS \uparrow \rightarrow r \downarrow \rightarrow C \uparrow, I \uparrow, NX \uparrow \rightarrow AD \text{右移}$$

---

## 六、通胀目标制与泰勒规则

### 6.1 最优通胀率

- **高通胀**：不可取（购买力下降、不确定性↑）
- **低通胀/通缩**：也有问题（消费者推迟购买期待更低价格，企业推迟投资）
- **共识**：通胀应围绕 **2%** 波动

### 6.2 从货币目标到通胀目标

| 时期 | 策略 | 问题 |
|------|------|------|
| 1990s前 | **Money Targeting**（$MV = PY$） | M1/M2增长与通胀关系不再紧密 |
| 当前 | **Inflation Targeting** | 直接以通胀率为目标 |

### 6.3 泰勒规则（Taylor Rule）⭐⭐ 计算题必考

$$\boxed{i = r^* + \pi + 0.5(\pi - \pi^*) + 0.5(Y - Y^*)}$$

| 变量 | 含义 |
|------|------|
| $i$ | 名义利率目标（联邦基金利率） |
| $r^*$ | 均衡实际利率 |
| $\pi$ | 当前通胀率 |
| $\pi^*$ | 目标通胀率 |
| $Y - Y^*$ | 产出缺口（对数形式） |

### 6.4 泰勒原则（Taylor Principle）

> 当 $\pi > \pi^*$ 时，名义利率应**超过一比一**地跟随通胀上升。

- 通胀每上升1个百分点 → 名义利率上升**超过1个百分点** → 实际利率↑ → 抑制经济
- 这是**稳定通胀**的关键

---

## 七、货币政策与财政政策的配合

### 7.1 容纳性货币政策（Accommodating）

当 G↑ → 有挤出效应（r↑）→ 若央行**容纳**财政扩张：

- 央行增加MS → r保持不变
- 私人C和I不下降
- AD的扩张效果更大（无挤出）

### 7.2 逆风而行（Leaning Against the Wind）

央行在通胀实现**之前**就提高利率，旨在**防止经济失衡**：

- 抵消财政扩张带来的价格上涨压力
- 甚至可以在没有挤出效应时也收紧

| 策略 | 利率 | AD效果 |
|------|------|--------|
| **不干预** | r↑（挤出） | AD扩张被部分抵消 |
| **Accommodating** | r不变 | AD充分扩张 |
| **Leaning Against** | r↑↑（额外收紧） | AD扩张被完全或超额抵消 |

---

## 八、主要历史案例

### 8.1 美国财政刺激案例

| 法案 | 年份 | 规模 | 背景 |
|------|------|------|------|
| Economic Stimulus Act | 2008 | ~$1,680亿 | 2008衰退（Bush） |
| American Recovery and Reinvestment Act | 2009 | ~$8,310亿 | 2008衰退（Obama） |
| CARES Act | 2020 | ~$2.2万亿 | COVID-19 |
| Consolidated Appropriations Act | 2020 | ~$2.3万亿 | COVID-19 |

### 8.2 中国财政刺激案例

| 措施 | 年份 | 规模 |
|------|------|------|
| "四万亿"计划 | 2008 | ~$5,860亿（应对全球金融危机） |
| 疫情刺激 | 2020+ | 增值税减免、社保缴费降低、基建投资 |

### 8.3 紧缩性财政政策案例

**Balanced Budget and Emergency Deficit Control Act (1985)**：
- 目标：减少预算赤字、控制政府支出
- 效果：帮助降低通胀压力、防止经济过热

---

## 九、总结：短期vs长期政策效果

| 政策 | 短期 | 中期 | 长期 |
|------|------|------|------|
| **货币政策** | Y↑, u↓ | 调整回Y* | **不影响**实际变量（货币中性） |
| **财政政策（G↑）** | Y↑（乘数效应） | 调整回Y* | 挤出I → **损害增长** |
| **供给政策** | 可能有限 | Y*↑ | **促进增长** |

> **长期增长的关键**：物质资本积累、人力资本、技术进步——而非货币政策。

---

## 十、知识图谱

```
政策干预
    │
    ├── 财政政策（Government）
    │   ├── G↑/T↓ → AD右移（扩张）
    │   ├── G↓/T↑ → AD左移（紧缩）
    │   ├── 乘数效应：ΔY = Multiplier × ΔG
    │   ├── 挤出效应：G↑ → r↑ → I↓（部分抵消）
    │   ├── 时滞：决策→执行→效果
    │   └── 自动稳定器：失业保险、累进税
    │
    └── 货币政策（Central Bank）
        ├── MS↑ → r↓ → AD右移（扩张）
        ├── MS↓ → r↑ → AD左移（紧缩）
        ├── 通胀目标制（~2%）
        ├── Taylor Rule：i = r* + π + 0.5(π-π*) + 0.5(Y-Y*)
        ├── Taylor Principle：Δi > Δπ（一比一以上）
        └── 配合策略：容纳 vs 逆风而行
```

---

## 十一、模拟考题

### ✅ 选择题（Multiple Choice）

**Q1.** If the marginal propensity to consume (MPC) increases, then:
- A. A given increase in government spending will have less impact on equilibrium GDP
- B. A given increase in taxes will have less impact on equilibrium GDP
- C. A given increase in government spending will have more impact on equilibrium GDP ✓
- D. A given increase in the money supply will result in a smaller increase in total deposits

**Q2.** All other things being equal, if the central bank sells government bonds:
- A. Aggregate expenditure will decrease ✓
- B. Aggregate demand will increase
- C. Interest rates will fall
- D. The money supply will increase

**Q3.** The government purchase multiplier is larger than the absolute value of the tax multiplier because:
- A. Government purchases directly count towards GDP, while tax cuts only indirectly affect consumption ✓
- B. Taxes are always larger than government purchases
- C. The MPC is always less than 1
- D. Government purchases affect investment while taxes do not

**Q4.** The "crowding out" effect refers to:
- A. Government spending reducing private investment through higher interest rates ✓
- B. Central bank purchases of government bonds
- C. Foreign investors buying domestic government bonds
- D. Tax increases reducing consumption

**Q5.** According to the Taylor Rule, if inflation is above the target and the output gap is positive, the central bank should:
- A. Lower interest rates
- B. Raise interest rates ✓
- C. Keep interest rates unchanged
- D. Increase government spending

**Q6.** The Taylor Principle states that central banks should:
- A. Keep interest rates constant
- B. Raise nominal interest rates by more than one-for-one with increases in expected inflation ✓
- C. Target a 0% inflation rate
- D. Always accommodate fiscal expansions

**Q7.** Automatic stabilizers include:
- A. Discretionary increases in government spending
- B. Open market operations by the central bank
- C. Unemployment insurance and progressive income taxes ✓
- D. Changes in the discount rate

**Q8.** When the central bank "accommodates" a fiscal expansion:
- A. It raises interest rates to offset the fiscal policy
- B. It increases the money supply to prevent interest rates from rising ✓
- C. It sells government bonds
- D. It reduces government spending

**Q9.** An expansionary fiscal policy at long-run equilibrium will initially create:
- A. A recessionary gap
- B. An expansionary gap ✓
- C. No change in output
- D. A decrease in the price level

**Q10.** "Leaning against the wind" means the central bank:
- A. Ignores inflation concerns
- B. Raises interest rates before inflation materializes to prevent imbalances ✓
- C. Always keeps interest rates low
- D. Only responds to fiscal policy changes

---

### ✅ 计算题（Calculation Questions）

**Q11.** 假设 MPC = 0.75。

**(a)** 计算政府购买乘数和税收乘数。

$$\text{Government Purchase Multiplier} = \frac{1}{1 - 0.75} = \mathbf{4}$$

$$\text{Tax Multiplier} = -\frac{0.75}{1 - 0.75} = \mathbf{-3}$$

**(b)** 若政府增加购买 200（十亿元），均衡GDP将增加多少？

$$\Delta Y = 4 \times 200 = \mathbf{800 \text{ 十亿元}}$$

**(c)** 若改为减税 200，均衡GDP将增加多少？

$$\Delta Y = 3 \times 200 = \mathbf{600 \text{ 十亿元}}$$

> 政府购买乘数(4) > |税收乘数|(3)，因为G直接计入GDP。

---

**Q12.（Taylor Rule 计算）** 美国产出缺口当前为 1.0%，年化通胀率为 5%。假设均衡实际利率为 2%，Fed目标通胀率为 2%。

**(a)** 根据Taylor Rule，Fed的名义利率目标应为多少？

$$i = r^* + \pi + 0.5(\pi - \pi^*) + 0.5(Y - Y^*)$$
$$i = 2\% + 5\% + 0.5(5\% - 2\%) + 0.5(1.0\%)$$
$$i = 2\% + 5\% + 1.5\% + 0.5\% = \mathbf{9.0\%}$$

**(b)** 产出缺口变为 -1.0%，其他不变。

$$i = 2\% + 5\% + 0.5(3\%) + 0.5(-1.0\%)$$
$$i = 2\% + 5\% + 1.5\% - 0.5\% = \mathbf{8.0\%}$$

---

**Q13.（乘数过程）** MPC = 0.8，政府增加G = 100。

请完成乘数过程的前三轮：

| 轮次 | ΔC | 本轮ΔY | 累计ΔY |
|------|-----|--------|--------|
| 1 | — | 100（G↑） | 100 |
| 2 | 80（100×0.8） | 80 | 180 |
| 3 | 64（80×0.8） | 64 | 244 |
| ... | ... | ... | ... |
| 最终 | — | — | $100 \times \frac{1}{1-0.8} = 500$ |

---

### ✅ 简答题（Short Answer）

**Q14.** 用AD-AS图和金融市场图，完整解释财政政策的"挤出效应"。

> **AD-AS图**：
> - G↑ → AD右移（AD₀ → AD₁）
> - 但挤出效应导致部分回退
> - 最终AD的净扩张量小于简单乘数预测值
>
> **金融市场图（可贷资金市场）**：
> - G↑ → 政府赤字↑ → 可贷资金供给↓（S曲线左移）
> - 利率从r上升到r'
> - 私人投资从A下降到A'（被挤出）
>
> **结论**：挤出效应通过利率渠道部分抵消了财政扩张的效果。若央行容纳（增加MS），则可避免挤出。

**Q15.** COVID-19期间美国通过了CARES Act（$2.2万亿）等大规模财政刺激。分析其短期和长期效果。

> **短期效果**：
> - 直接支付($1,200/人) → YD↑ → C↑ → AD右移
> - 扩大失业补助 → 维持购买力 → 抵消AD下降
> - PPP贷款 → 企业存活 → I不崩盘
> - **结论**：AD右移，部分抵消疫情冲击，减轻衰退深度
>
> **长期担忧**：
> - 大规模赤字 → 政府债务↑ → 未来可能挤出私人投资
> - 但疫情下的衰退中，挤出效应较弱（私人投资本已很低）
> - 关键：刺激是**临时性**还是**永久性**——临时刺激长期影响较小

**Q16. 概念辨析**：解释"财政乘数"和"自动稳定器"的区别。

> **财政乘数**：**主动**的财政政策变化对GDP的放大效应。$ΔY = \frac{1}{1-MPC} × ΔG$。需要政策制定者**明确行动**。
>
> **自动稳定器**：**被动**地随经济波动自动调整的政策机制。无需政策制定者行动。
> - 例：衰退 → 收入↓ → 累进税下税收自动减少更多 → 可支配收入下降幅度较小 → 自动缓冲AD下降
> - 例：衰退 → 失业↑ → 失业保险自动发放 → 维持消费
>
> **关键区别**：乘数是主动政策的放大系数；自动稳定器是被动的缓冲机制。

---

## 十二、重点公式汇总

| 公式 | 内容 |
|------|------|
| 政府购买乘数 | $\frac{\Delta Y}{\Delta G} = \frac{1}{1 - MPC}$ |
| 税收乘数 | $\frac{\Delta Y}{\Delta T} = -\frac{MPC}{1 - MPC}$ |
| Taylor Rule | $i = r^* + \pi + 0.5(\pi - \pi^*) + 0.5(Y - Y^*)$ |
| Taylor Principle | $\Delta i > \Delta \pi$（超过一比一） |
| 预算平衡 | Budget Balance = $T_{net} - G$ |
| 挤出效应 | G↑ → Deficit↑ → r↑ → I↓ |

---

## 十三、易错点辨析

| 易混淆概念 | 正确理解 |
|------------|----------|
| **政府购买vs转移支付** | 购买直接计入GDP；转移支付通过C间接影响 |
| **政府购买乘数 > 税收乘数** | 因为G直接贡献GDP，减税不直接贡献 |
| **挤出效应≠完全挤出** | 只是部分抵消，乘数效应仍在 |
| **时滞三种** | 决策（立法）→ 执行（官僚）→ 效果（行为响应） |
| **自动稳定器≠相机抉择** | 自动稳定器是被动的；相机抉择是主动的政策行动 |
| **容纳vs逆风而行** | 容纳 = 配合财政；逆风 = 提前收紧以防止通胀 |
| **Taylor Rule是指导** | 不是机械公式，实际政策可能偏离 |

---

*本笔记基于 ECO2021 April 23 & 28, 2026 Macroeconomic Policies PPT 整理。*
