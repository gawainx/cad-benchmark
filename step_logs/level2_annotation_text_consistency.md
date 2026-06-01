# Level2：标注与文本一致性评估

## 评估目标

Level2 用于量化生成 CAD 与参考 CAD 在标注与文本对象上的一致程度，重点评估文字、编号、尺寸值、角度值等对象是否完整、内容是否正确、位置和方向是否一致。

该层只评价标注与文本对象本身，不评价标注是否指向正确形状、编号是否属于正确设备、尺寸是否量到正确对象或工程语义是否正确。

## 标注集合定义

设参考 CAD 的标注与文本对象集合为：

$$
G^{(a)}=\{g_i^{(a)}\}_{i=1}^{n}
$$

设生成 CAD 经过全局对齐后的标注与文本对象集合为：

$$
P^{(a)}=\{p_j^{(a)}\}_{j=1}^{m}
$$

标注类型集合定义为：

$$
\mathcal{A}
=
\{
\mathrm{text},
\mathrm{dimension},
\mathrm{angle},
\mathrm{label}
\}
$$

其中，$G^{(a)}$ 来自参考 CAD，$P^{(a)}$ 来自生成 CAD。标注与文本对象可由 CAD 中的文本、尺寸、角度和编号类对象得到，不依赖 DSL。

## 单个标注对象定义

单个标注对象定义为：

$$
o^{(a)}=(t,v,c,h,\phi)
$$

其中：

- $t\in\mathcal{A}$ 表示标注类型。
- $v$ 表示标注内容，例如文本字符串、长度数值、角度数值或编号。
- $c\in\mathbb{R}^2$ 表示标注位置中心。
- $h\in\mathbb{R}_{>0}$ 表示文字高度或标注尺度。
- $\phi$ 表示标注方向。

这些参数均来自 CAD 中的标注与文本信息。文本字符串、尺寸数值、角度数值、位置、文字高度和方向均可从对应标注对象中获得。

## 标注匹配定义

参考标注 $g_i^{(a)}$ 与生成标注 $p_j^{(a)}$ 的匹配关系定义为：

$$
\operatorname{match}(g_i^{(a)},p_j^{(a)})
=
\mathbf{1}
\left(
t_i=t_j
\land
\lVert c_i-c_j\rVert_2\le \tau_c
\right)
$$

其中，$t_i,t_j$ 是标注类型，$c_i,c_j$ 是标注位置中心，$\tau_c$ 是标注位置匹配阈值。

匹配关系不要求 $v_i=v_j$。内容是否正确由内容一致性分数单独评价。

匹配结果形成一组一对一匹配集合：

$$
\mathcal{M}_a\subseteq G^{(a)}\times P^{(a)}
$$

其中，每个参考标注最多匹配一个生成标注，每个生成标注最多匹配一个参考标注。

## 标注匹配 Precision / Recall / F1

匹配成功的标注数量定义为：

$$
TP_a=|\mathcal{M}_a|
$$

生成 CAD 中未匹配到参考标注的数量定义为：

$$
FP_a=m-TP_a
$$

参考 CAD 中未被生成 CAD 匹配到的数量定义为：

$$
FN_a=n-TP_a
$$

标注匹配精度定义为：

$$
\operatorname{Precision}_{\mathrm{anno}}
=
\frac{TP_a}{TP_a+FP_a}
$$

标注匹配召回定义为：

$$
\operatorname{Recall}_{\mathrm{anno}}
=
\frac{TP_a}{TP_a+FN_a}
$$

标注匹配 F1 定义为：

$$
F1_{\mathrm{anno}}
=
\frac{
2\operatorname{Precision}_{\mathrm{anno}}\operatorname{Recall}_{\mathrm{anno}}
}{
\operatorname{Precision}_{\mathrm{anno}}+\operatorname{Recall}_{\mathrm{anno}}
}
$$

当 $\operatorname{Precision}_{\mathrm{anno}}+\operatorname{Recall}_{\mathrm{anno}}=0$ 时，定义：

$$
F1_{\mathrm{anno}}=0
$$

## 内容一致性

对匹配集合 $\mathcal{M}_a$ 中的每一对标注 $(g,p)$，定义内容一致性分数。

对于文本型内容：

$$
S_v(g,p)
=
\mathbf{1}(v_g=v_p)
$$

对于数值型内容：

$$
S_v(g,p)
=
\max
\left(
0,\ 
1-\frac{|v_g-v_p|}{\tau_v}
\right)
$$

其中，$v_g,v_p$ 是参考标注与生成标注的内容，$\tau_v$ 是长度或角度数值容忍阈值。

整体内容一致性分数定义为：

$$
S_{\mathrm{value}}
=
\frac{1}{|\mathcal{M}_a|}
\sum_{(g,p)\in\mathcal{M}_a}
S_v(g,p)
$$

当 $|\mathcal{M}_a|=0$ 时，定义：

$$
S_{\mathrm{value}}=0
$$

## 位置一致性

对匹配集合 $\mathcal{M}_a$ 中的每一对标注 $(g,p)$，定义位置一致性分数：

$$
S_{\mathrm{loc}}(g,p)
=
\max
\left(
0,\ 
1-\frac{\lVert c_g-c_p\rVert_2}{\tau_{\mathrm{loc}}}
\right)
$$

其中，$c_g,c_p$ 是参考标注与生成标注的位置中心，$\tau_{\mathrm{loc}}$ 是位置容忍阈值。

整体位置一致性分数定义为：

$$
S_{\mathrm{loc}}
=
\frac{1}{|\mathcal{M}_a|}
\sum_{(g,p)\in\mathcal{M}_a}
S_{\mathrm{loc}}(g,p)
$$

当 $|\mathcal{M}_a|=0$ 时，定义：

$$
S_{\mathrm{loc}}=0
$$

## 尺度与方向一致性

对匹配集合 $\mathcal{M}_a$ 中的每一对标注 $(g,p)$，定义尺度与方向一致性分数：

$$
S_{\mathrm{style}}(g,p)
=
w_hS_h(g,p)
+
w_\phi S_\phi(g,p)
$$

其中：

$$
w_h+w_\phi=1,\quad w_h,w_\phi\ge 0
$$

文字高度或标注尺度分数定义为：

$$
S_h(g,p)
=
\max
\left(
0,\ 
1-\frac{|h_g-h_p|}{\tau_h h_g}
\right)
$$

方向分数定义为：

$$
S_\phi(g,p)
=
\max
\left(
0,\ 
1-\frac{\Delta\phi(g,p)}{\tau_\phi}
\right)
$$

其中，$h_g,h_p$ 是参考标注与生成标注的文字高度或标注尺度，$\Delta\phi(g,p)$ 是两者方向差，$\tau_h$ 是尺度相对误差容忍阈值，$\tau_\phi$ 是方向容忍阈值。

整体尺度与方向一致性分数定义为：

$$
S_{\mathrm{style}}
=
\frac{1}{|\mathcal{M}_a|}
\sum_{(g,p)\in\mathcal{M}_a}
S_{\mathrm{style}}(g,p)
$$

当 $|\mathcal{M}_a|=0$ 时，定义：

$$
S_{\mathrm{style}}=0
$$

## Level2 总分

Level2 标注与文本一致性分数定义为：

$$
S_{\mathrm{anno}}
=
w_mF1_{\mathrm{anno}}
+
w_vS_{\mathrm{value}}
+
w_lS_{\mathrm{loc}}
+
w_sS_{\mathrm{style}}
$$

其中：

$$
w_m+w_v+w_l+w_s=1,\quad w_m,w_v,w_l,w_s\ge 0
$$

$w_m$ 是标注匹配完整性的权重，控制 $F1_{\mathrm{anno}}$ 在总分中的占比；$w_v$ 是内容一致性的权重，控制 $S_{\mathrm{value}}$ 在总分中的占比；$w_l$ 是位置一致性的权重，控制 $S_{\mathrm{loc}}$ 在总分中的占比；$w_s$ 是尺度与方向一致性的权重，控制 $S_{\mathrm{style}}$ 在总分中的占比。

推荐默认权重为：

$$
w_m=0.35,\quad
w_v=0.40,\quad
w_l=0.15,\quad
w_s=0.10
$$

因此默认总分为：

$$
S_{\mathrm{anno}}
=
0.35F1_{\mathrm{anno}}
+
0.40S_{\mathrm{value}}
+
0.15S_{\mathrm{loc}}
+
0.10S_{\mathrm{style}}
$$

## 分数含义

$$
S_{\mathrm{anno}}\in[0,1]
$$

- $S_{\mathrm{anno}}=1$ 表示生成 CAD 与参考 CAD 在标注数量、标注类型、标注内容、标注位置、标注尺度和方向上完全一致。
- $S_{\mathrm{anno}}$ 越接近 $0$，表示生成 CAD 的标注与文本对象与参考 CAD 偏差越大。
- Level2 只解释标注与文本对象本身的一致性，不解释标注与形状、设备或连接线之间的关系。

## 输出指标

Level2 输出以下量化结果：

$$
\left(
S_{\mathrm{anno}},
F1_{\mathrm{anno}},
\operatorname{Precision}_{\mathrm{anno}},
\operatorname{Recall}_{\mathrm{anno}},
S_{\mathrm{value}},
S_{\mathrm{loc}},
S_{\mathrm{style}},
S_h,
S_\phi
\right)
$$

其中，$S_{\mathrm{anno}}$ 是 Level2 主分数，$F1_{\mathrm{anno}}$ 表示标注匹配完整性，$S_{\mathrm{value}}$ 表示内容一致性，$S_{\mathrm{loc}}$ 表示位置一致性，$S_{\mathrm{style}}$ 表示尺度与方向一致性。
