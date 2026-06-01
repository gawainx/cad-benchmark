# Level1：局部几何一致性评估

## 评估目标

Level1 用于量化生成 CAD 与参考 CAD 在局部二维几何内容上的一致程度，重点评估线条、轮廓和基础图元是否被正确生成。

该层以 Level0 的全局坐标一致性为前置背景，只评价几何内容本身，不评价文字标注、设备语义、连接关系或工程规则。

## 符号定义

设参考 CAD 的二维几何点集为：

$$
G=\{g_i\}_{i=1}^{n},\quad g_i\in\mathbb{R}^2
$$

设生成 CAD 经过全局对齐后的二维几何点集为：

$$
\widetilde{P}=\{\widetilde{p}_j\}_{j=1}^{m},\quad \widetilde{p}_j\in\mathbb{R}^2
$$

其中，$G$ 来自参考 CAD，$\widetilde{P}$ 来自生成 CAD。两者均由 DXF 中的基础二维几何图元采样得到，不依赖 DSL。

参考 CAD 的包围盒对角线长度定义为：

$$
d_G=\sqrt{(x_G^{\max}-x_G^{\min})^2+(y_G^{\max}-y_G^{\min})^2}
$$

## 几何覆盖精度

几何覆盖精度衡量生成 CAD 中有多少几何点能够在参考 CAD 中找到近邻对应点：

$$
\operatorname{Prec}_{\mathrm{geo}}
=
\frac{1}{m}
\sum_{j=1}^{m}
\mathbf{1}\left(
\min_{1\le i\le n}
\lVert \widetilde{p}_j-g_i\rVert_2
\le \tau_{\mathrm{geo}}
\right)
$$

其中，$\tau_{\mathrm{geo}}$ 是局部几何匹配距离阈值，$\mathbf{1}(\cdot)$ 是指示函数。

## 几何覆盖召回

几何覆盖召回衡量参考 CAD 中有多少几何点能够在生成 CAD 中找到近邻对应点：

$$
\operatorname{Rec}_{\mathrm{geo}}
=
\frac{1}{n}
\sum_{i=1}^{n}
\mathbf{1}\left(
\min_{1\le j\le m}
\lVert g_i-\widetilde{p}_j\rVert_2
\le \tau_{\mathrm{geo}}
\right)
$$

其中，$\operatorname{Rec}_{\mathrm{geo}}$ 越高，表示参考 CAD 中的几何内容越完整地出现在生成 CAD 中。

## 几何覆盖 F1

几何覆盖 F1 定义为：

$$
F1_{\mathrm{geo}}
=
\frac{
2\operatorname{Prec}_{\mathrm{geo}}\operatorname{Rec}_{\mathrm{geo}}
}{
\operatorname{Prec}_{\mathrm{geo}}+\operatorname{Rec}_{\mathrm{geo}}
}
$$

当 $\operatorname{Prec}_{\mathrm{geo}}+\operatorname{Rec}_{\mathrm{geo}}=0$ 时，定义：

$$
F1_{\mathrm{geo}}=0
$$

## 平均几何距离

平均几何距离用于衡量两张 CAD 的局部线条偏差：

$$
D_{\mathrm{geo}}
=
\frac{1}{2}
\left(
\frac{1}{m}\sum_{j=1}^{m}\min_{1\le i\le n}\lVert \widetilde{p}_j-g_i\rVert_2
+
\frac{1}{n}\sum_{i=1}^{n}\min_{1\le j\le m}\lVert g_i-\widetilde{p}_j\rVert_2
\right)
$$

归一化平均几何距离定义为：

$$
E_{\mathrm{geo}}=\frac{D_{\mathrm{geo}}}{d_G}
$$

## 几何距离分数

设平均几何距离容忍阈值为 $\tau_D$，几何距离分数定义为：

$$
S_D=\max\left(0,\ 1-\frac{E_{\mathrm{geo}}}{\tau_D}\right)
$$

其中，$S_D\in[0,1]$。分数越接近 $1$，表示生成 CAD 的局部几何越贴近参考 CAD。

## 图元类型一致性

设基础二维图元类型集合为：

$$
\mathcal{C}=\{\mathrm{line},\mathrm{polyline},\mathrm{arc},\mathrm{circle}\}
$$

参考 CAD 中类型 $c$ 的图元数量占比为：

$$
q_G(c)=\frac{N_G(c)}{\sum_{c'\in\mathcal{C}}N_G(c')}
$$

生成 CAD 中类型 $c$ 的图元数量占比为：

$$
q_P(c)=\frac{N_P(c)}{\sum_{c'\in\mathcal{C}}N_P(c')}
$$

图元类型一致性分数定义为：

$$
S_{\mathrm{type}}
=
1-\frac{1}{2}
\sum_{c\in\mathcal{C}}
\left|q_P(c)-q_G(c)\right|
$$

其中，$S_{\mathrm{type}}\in[0,1]$。分数越接近 $1$，表示生成 CAD 与参考 CAD 的基础图元类型构成越一致。

## Level1 总分

Level1 局部几何一致性分数定义为：

$$
S_{\mathrm{geom}}
=
w_FF1_{\mathrm{geo}}
+
w_DS_D
+
w_T S_{\mathrm{type}}
$$

其中：

$$
w_F+w_D+w_T=1,\quad w_F,w_D,w_T\ge 0
$$

推荐默认权重为：

$$
w_F=0.5,\quad w_D=0.3,\quad w_T=0.2
$$

因此默认总分为：

$$
S_{\mathrm{geom}}
=
0.5F1_{\mathrm{geo}}
+
0.3S_D
+
0.2S_{\mathrm{type}}
$$

## 分数含义

$$
S_{\mathrm{geom}}\in[0,1]
$$

- $S_{\mathrm{geom}}=1$ 表示生成 CAD 与参考 CAD 在局部几何覆盖、几何距离和图元类型构成上完全一致。
- $S_{\mathrm{geom}}$ 越接近 $0$，表示生成 CAD 的局部几何内容与参考 CAD 偏差越大。
- Level1 只解释二维几何一致性，不解释标注文本、设备编号、符号含义、线缆连接或工程语义。

## 输出指标

Level1 输出以下量化结果：

$$
\left(
S_{\mathrm{geom}},
F1_{\mathrm{geo}},
\operatorname{Prec}_{\mathrm{geo}},
\operatorname{Rec}_{\mathrm{geo}},
S_D,
E_{\mathrm{geo}},
S_{\mathrm{type}}
\right)
$$

其中，$S_{\mathrm{geom}}$ 是 Level1 主分数，其他指标用于解释局部几何偏差来自覆盖不足、距离偏移还是图元类型构成不一致。
