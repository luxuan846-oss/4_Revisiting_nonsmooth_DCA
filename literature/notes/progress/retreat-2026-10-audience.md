# 2026 秋季 retreat 听众、主页与可收获的 idea

更新：2026-10-24。来源为个人主页、组页面、arXiv API（math.OC 过滤）与 univie u:cris 门户。报名表截止 2026-10-29。报告 20 分钟 + 5 分钟提问。

标注：**[已核]** 为主页或原文摘要确认；**[推断]** 为助手推断；**[助手推导，待核]** 为未经独立核对的数学判断。

## 一、主页与身份

| 人 | 身份 [已核] | 主页 |
|---|---|---|
| Radu Ioan Boț | univie 组长、数学院院长；2026 起 SIOPT 主编 | <https://www.mat.univie.ac.at/~rabot/> |
| Ernö Robert Csetnek | univie Senior Scientist；2025-10 起 COAP 编委 | <https://www.mat.univie.ac.at/~csercser/index.htm> |
| Yurii (Yura) Malitsky | univie 助理教授；FWF START 2024 | <https://ymalitsky.com/> |
| Aris Daniilidis | TU Wien VADOR 组长；FWF P36344 "Unilaterality and asymmetry in Variational Analysis" (2023–2026) | <https://www.arisdaniilidis.at/> |
| Ziyuan Wang | Boț 组 NSERC 博士后（2025-09 起）；2027-01 赴 Lakehead 任助理教授 | <https://ziyuanwang96.github.io/> |
| Axel Böhm | univie；Boț 博士，后与 Malitsky 合作（FWF ESPRIT，题目待核） | [Scholar](https://scholar.google.com/citations?user=Q4CtaN4AAAAJ&hl=en)、[GitHub](https://github.com/AxelBohm) |
| Tri Minh Lê | 2026-03 获 TU Wien 博士（Daniilidis），现为 Malitsky 组博士后 | <https://sites.google.com/view/tri-minh-le/short-intro> |
| Sebastián Tapia García | VADOR Univ.Ass.（senior scientist） | <https://sites.google.com/view/sebastian-tapia-garcia/home> |
| Rossen Nenov | 博士生，ÖAW 声学所 (Balazs) + univie (Boț)；FWF NoMASP | <https://www.oeaw.ac.at/en/ari/our-team/nenov-rossen> |
| David Alexander Hulett | Boț 组博士后（2026-05 起） | [Scholar](https://scholar.google.com/citations?user=Cq1-AE8AAAAJ&hl=en) |
| Michael Drauch (=Sedlmayer) | VGSCO 科学协调员、博士后 | [VGSCO](https://vgsco.univie.ac.at/people/scientific-coordinator/) |
| Chiara Schindler | Boț 博士生 | 未找到个人主页 |
| Alexander Posch | Malitsky 博士生（2024-03 起），优化与最优输运 | [Scholar](https://scholar.google.com/citations?hl=en&user=_BCKcz4AAAAJ) |
| Tuan Minh Le | Malitsky 博士生（2024-10 起）；Boț 硕士 2024 (extragradient) | [u:cris](https://ucrisportal.univie.ac.at/en/persons/tuan-minh-le/) |
| Sotirios Armeniakos | VADOR 博士生（2023 起，FWF） | [ResearchGate](https://www.researchgate.net/profile/Sotiris-Armeniakos) |
| Pierluigi Renella | VADOR 博士生（2026 起） | 无 |
| Anna Priska Dieterle | VADOR 博士生（2026 起，TU Wien–Brest 联合） | 无 |

## 二、与本文最相关的近作 [已核]

- **Boț–Nenov–Tao**，结构化 DC full splitting，Appl. Numer. Math. 225 (2026)，[arXiv:2505.02588](https://arxiv.org/abs/2505.02588)。保证收敛到近似 KKT 点，KL 下全局收敛；给出反例：追求精确解时算法发散。
- **Banert–Boț**，double-proximal gradient for DC，MP 178 (2019)。
- **Boț–Li–Tao**，结构化分式规划 full splitting，SIOPT 35(4) (2025)。
- **Boț–Wang**，Variational convexity: characterizations, calculus rules，[arXiv:2606.24545](https://arxiv.org/abs/2606.24545)；Wang 等，Level proximal subdifferential, variational convexity, pointwise Lipschitz smoothness（MP 已接收）。
- **Daniilidis–Deville–Tapia García**，All convex bodies are in the subdifferential of some everywhere differentiable locally Lipschitz function，PLMS 2024；**Daniilidis–Tapia García**，Differentiable functions with surjective Clarke Jacobians（HAL 2025）。
- **Daniilidis–Miclo–Salas**，Descent modulus and applications，JFA 2024；**Daniilidis–Salas–Tapia García**，slope 版 Attouch 定理，MP 2025。
- **Daniilidis–Haddou–Lê–Ley–Tran**，Solving Nonlinear Absolute Value Equations，[arXiv:2402.16439](https://arxiv.org/abs/2402.16439)。
- **Daniilidis–Lê–Venegas**，Absolutely minimal semi-Lipschitz extensions，CVPDE 2025。
- **Armeniakos–Daniilidis**，Maximal monotone operators with unique representation，[arXiv:2510.09368](https://arxiv.org/abs/2510.09368)。
- **Böhm–Wright**，Variable smoothing for weakly convex composite functions，JOTA 2021；**Böhm–Daniilidis**，Ubiquitous algorithms generate self-contracted sequences，[arXiv:2003.04201](https://arxiv.org/abs/2003.04201)。

## 三、可收获的 idea（按人）

1. **Daniilidis / Tapia García：驻点度量与病态反例。**
   - 他们的构造说明一般 Lipschitz 函数的 Clarke 次微分可以任意大，支撑本文 Q0（精确驻点不可达）。
   - 可请教：处处可微的 DC 函数是否必为 $C^1$？若是，上述病态构造被 DC 类排除，可作为“DC 结构打破 Clarke 病态”的结构性解释。[推断，待查文献]
   - slope 视角 [助手推导，待核]：对 $F=g-h$，有 $\lvert\nabla F\rvert(x)=\max_{v\in\partial h(x)}\operatorname{dist}(v,\partial g(x))$。slope 与分解无关，等于 d-stationarity 缺口；DCA 常用的临界性度量取 $\min_{v}$。$F_0$ 例子正好落在两者之间。可请他们判断这一刻画是否已知，以及 Goldstein 型 $\delta$-slope 的合适定义。
2. **Ziyuan Wang：驻点到局部极小。** variational convexity 给出“驻点何时是局部极小”的判据。可讨论：$h$ 在 $\bar x$ 附近具有何种正则性时 $F$ 变分凸，从而得到介于弱凸（$\nabla h$ Lipschitz）与一般 DC 之间的中间函数类，用来分层下界。
3. **Boț / Nenov：算法与 oracle 模型。** 他们的发散反例是本文 Q0 的算法版。可请教：该反例能否放进 oracle 下界框架；在音频与稀疏恢复问题中哪种 oracle 便宜（$\operatorname{prox}_{g}$ 还是 $\partial h$），以确定本文 oracle 的合理性。分式规划经 Dinkelbach 化为参数 DC，可能是复杂度结论的自然应用。
4. **Tri Minh Lê：困难实例的延拓步骤。** 下界的 resisting oracle 需要把有限查询点上的函数值与次梯度延拓为类内函数。对 DC 类，就是“两个凸函数的插值条件 + 分量界”。他做 semi-Lipschitz 延拓，可请教 DC 插值存在性的刻画。
5. **Böhm：上界路线。** 对凹部分 $h$ 做 Moreau 光滑化 $h_\mu$，$g-h_\mu$ 属于凹部分光滑的 DC 类；variable smoothing 的 $\mu$ 递减方案给出一般 DC 的上界，可与 Kong–Lewis 比较。另可问 DCA 迭代在何种子类上是 self-contracted，从而得到轨迹长度界。
6. **Malitsky：无参数 DCA。** 自适应步长与 Polyak 步长能否用于 proximal DCA 的近端参数；弱方差假设能否用于随机 DCA。
7. **Hulett：bilevel 的 DC 来源。** 下层联合凸时值函数凸，值函数罚形式给出无约束 DC 问题（Ye–Yuan–Zeng–Zhang 的 DCA for bilevel 一线，[待核]）。
8. **Csetnek / Schindler / Drauch：连续时间与随机视角。** DC 函数的 slope 流、随机 DCA 的长时间行为；DCA 可视为 Toland 对偶下的交替极小化。优先级低。
9. **Armeniakos：表示族类比。** Fitzpatrick 表示唯一性与 DC 分解非唯一性的类比，优先级低。

## 四、对另一版识别表的更正

- 该表按 minimax/ALM 类论文评估；本仓库 bib 中没有 Böhm–Wright，也没有任何一位听众的论文。Banert–Boț 2019 与 Boț–Nenov–Tao 2026 应补引。
- Tri Minh Lê（Daniilidis 博士，现 Malitsky 博士后）与 Tuan Minh Le（Malitsky 博士生）是两个人。
- Böhm、Drauch 仍有 univie 职位记录；Ziyuan Wang、Nenov 的方向比原表判断更接近本文。
