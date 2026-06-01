# Level1：形状级几何一致性评估

## 评估目标

Level1 用于量化生成 CAD 与参考 CAD 在形状级几何对象上的一致程度，重点评估三角形、矩形、圆形、多边形等独立形状对象是否被正确生成。

该层以 Level0 的全局坐标一致性为前置背景，只评价形状对象本身，不评价文字标注、尺寸标注、连接关系或工程语义。

## 形状集合定义

设参考 CAD 的形状对象集合为：

$$
G=\{g_i\}_{i=1}^{n}
$$

设生成 CAD 经过全局对齐后的形状对象集合为：

$$
P=\{p_j\}_{j=1}^{m}
$$

形状类型集合定义为：

$$
\mathcal{T}
=
\{\mathrm{triangle},\mathrm{rectangle},\mathrm{circle},\mathrm{polygon}\}
$$

其中，$G$ 来自参考 CAD，$P$ 来自生成 CAD。形状对象由 CAD 中的二维闭合几何轮廓或圆形对象得到，不依赖 DSL。

## 单个形状对象定义

单个形状对象定义为：

$$
o=(t,c,a,b,\phi)
$$

其中：

- $t\in\mathcal{T}$ 表示形状类型。
- $c\in\mathbb{R}^2$ 表示形状中心。
- $a\in\mathbb{R}_{>0}$ 表示形状面积。
- $b$ 表示形状包围盒。
- $\phi$ 表示形状主方向。

这些参数均来自二维几何信息：形状类型可由闭合轮廓边数、圆形对象或圆弧闭合关系获得；中心、面积、包围盒和主方向可由形状边界获得。

## 形状匹配定义

参考形状 $g_i$ 与生成形状 $p_j$ 的匹配关系定义为：

$$
\operatorname{match}(g_i,p_j)
=
\mathbf{1}
\left(
t_i=t_j
\land
\operatorname{IoU}(b_i,b_j)\ge \tau_b
\right)
$$

其中，$t_i,t_j$ 是形状类型，$b_i,b_j$ 是形状包围盒，$\tau_b$ 是包围盒重合阈值。

匹配结果形成一组一对一匹配集合：

$$
\mathcal{M}\subseteq G\times P
$$

其中，每个参考形状最多匹配一个生成形状，每个生成形状最多匹配一个参考形状。

## 形状匹配 Precision / Recall / F1

匹配成功的形状数量定义为：

$$
TP=|\mathcal{M}|
$$

生成 CAD 中未匹配到参考形状的数量定义为：

$$
FP=m-TP
$$

参考 CAD 中未被生成 CAD 匹配到的数量定义为：

$$
FN=n-TP
$$

形状匹配精度定义为：

$$
\operatorname{Precision}_{\mathrm{shape}}
=
\frac{TP}{TP+FP}
$$

形状匹配召回定义为：

$$
\operatorname{Recall}_{\mathrm{shape}}
=
\frac{TP}{TP+FN}
$$

形状匹配 F1 定义为：

$$
F1_{\mathrm{shape}}
=
\frac{
2\operatorname{Precision}_{\mathrm{shape}}\operatorname{Recall}_{\mathrm{shape}}
}{
\operatorname{Precision}_{\mathrm{shape}}+\operatorname{Recall}_{\mathrm{shape}}
}
$$

当 $\operatorname{Precision}_{\mathrm{shape}}+\operatorname{Recall}_{\mathrm{shape}}=0$ 时，定义：

$$
F1_{\mathrm{shape}}=0
$$

## 形状参数一致性

对匹配集合 $\mathcal{M}$ 中的每一对形状 $(g,p)$，定义单形状参数一致性分数：

$$
S_{\mathrm{one}}(g,p)
=
w_cS_c(g,p)
+
w_aS_a(g,p)
+
w_bS_b(g,p)
+
w_\phi S_\phi(g,p)
$$

其中：

$$
w_c+w_a+w_b+w_\phi=1,\quad w_c,w_a,w_b,w_\phi\ge 0
$$

### 中心位置分数

$$
S_c(g,p)
=
\max
\left(
0,\ 
1-\frac{\lVert c_g-c_p\rVert_2}{\tau_c}
\right)
$$

其中，$c_g,c_p$ 是参考形状与生成形状的中心点，$\tau_c$ 是中心位置容忍阈值。

### 面积分数

$$
S_a(g,p)
=
\max
\left(
0,\ 
1-\frac{|a_g-a_p|}{\tau_a a_g}
\right)
$$

其中，$a_g,a_p$ 是参考形状与生成形状的面积，$\tau_a$ 是面积相对误差容忍阈值。

### 包围盒重合分数

$$
S_b(g,p)
=
\operatorname{IoU}(b_g,b_p)
$$

其中，$b_g,b_p$ 是参考形状与生成形状的包围盒。

### 方向分数

$$
S_\phi(g,p)
=
\max
\left(
0,\ 
1-\frac{\Delta\phi(g,p)}{\tau_\phi}
\right)
$$

其中，$\Delta\phi(g,p)$ 是参考形状与生成形状的主方向差，$\tau_\phi$ 是方向容忍阈值。

## 参数一致性总分

形状参数一致性总分定义为：

$$
S_{\mathrm{param}}
=
\frac{1}{|\mathcal{M}|}
\sum_{(g,p)\in\mathcal{M}}
S_{\mathrm{one}}(g,p)
$$

当 $|\mathcal{M}|=0$ 时，定义：

$$
S_{\mathrm{param}}=0
$$

## Level1 总分

Level1 形状级几何一致性分数定义为：

$$
S_{\mathrm{shape}}
=
w_mF1_{\mathrm{shape}}
+
w_pS_{\mathrm{param}}
$$

其中：

$$
w_m+w_p=1,\quad w_m,w_p\ge 0
$$

$w_m$ 是形状匹配完整性的权重，控制 $F1_{\mathrm{shape}}$ 在总分中的占比；$w_p$ 是形状参数一致性的权重，控制 $S_{\mathrm{param}}$ 在总分中的占比。

推荐默认权重为：

$$
w_m=0.6,\quad w_p=0.4
$$

因此默认总分为：

$$
S_{\mathrm{shape}}
=
0.6F1_{\mathrm{shape}}
+
0.4S_{\mathrm{param}}
$$

## 分数含义

$$
S_{\mathrm{shape}}\in[0,1]
$$

- $S_{\mathrm{shape}}=1$ 表示生成 CAD 与参考 CAD 在形状数量、形状类型、形状位置、形状面积、包围盒和方向上完全一致。
- $S_{\mathrm{shape}}$ 越接近 $0$，表示生成 CAD 的形状级几何内容与参考 CAD 偏差越大。
- Level1 只解释形状级几何一致性，不解释标注文本、尺寸标注、线缆连接或工程语义。

## 输出指标

Level1 输出以下量化结果：

$$
\left(
S_{\mathrm{shape}},
F1_{\mathrm{shape}},
\operatorname{Precision}_{\mathrm{shape}},
\operatorname{Recall}_{\mathrm{shape}},
S_{\mathrm{param}},
S_c,
S_a,
S_b,
S_\phi
\right)
$$

其中，$S_{\mathrm{shape}}$ 是 Level1 主分数，$F1_{\mathrm{shape}}$ 表示形状匹配完整性，$S_{\mathrm{param}}$ 表示匹配形状的参数一致性。
