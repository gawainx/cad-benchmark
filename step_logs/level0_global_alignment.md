# Level0：全局坐标一致性评估

## 评估目标

Level0 用于量化生成 CAD 与参考 CAD 在全局坐标框架上的一致程度，重点评估整体位置、整体尺度和整体方向是否一致。

该层不依赖 DSL，不评价局部图元是否匹配，也不评价标注或工程语义是否正确。

## 符号定义

设参考 CAD 的二维几何点集为：

$$
G=\{g_i\}_{i=1}^{n},\quad g_i\in\mathbb{R}^2
$$

设生成 CAD 的二维几何点集为：

$$
P=\{p_j\}_{j=1}^{m},\quad p_j\in\mathbb{R}^2
$$

其中，$G$ 来自人工参考 CAD，$P$ 来自 Agent 生成 CAD。点集可由 DXF 中的二维几何图元采样得到。

参考 CAD 的几何中心定义为：

$$
c_G=\frac{1}{n}\sum_{i=1}^{n}g_i
$$

生成 CAD 的几何中心定义为：

$$
c_P=\frac{1}{m}\sum_{j=1}^{m}p_j
$$

参考 CAD 的包围盒对角线长度定义为：

$$
d_G=\sqrt{(x_G^{\max}-x_G^{\min})^2+(y_G^{\max}-y_G^{\min})^2}
$$

生成 CAD 的包围盒对角线长度定义为：

$$
d_P=\sqrt{(x_P^{\max}-x_P^{\min})^2+(y_P^{\max}-y_P^{\min})^2}
$$

参考 CAD 的主方向记为 $\theta_G$，生成 CAD 的主方向记为 $\theta_P$。

## 子误差定义

### 平移误差

平移误差衡量两张图整体中心位置的偏移程度：

$$
E_t=\frac{\lVert c_P-c_G\rVert_2}{d_G}
$$

其中，$\lVert c_P-c_G\rVert_2$ 表示生成 CAD 与参考 CAD 几何中心之间的欧氏距离，$d_G$ 用于将偏移量归一化。

### 缩放误差

缩放误差衡量两张图整体尺度是否一致：

$$
E_s=\left|\log\frac{d_P}{d_G}\right|
$$

其中，$d_P/d_G$ 表示生成 CAD 相对参考 CAD 的整体尺度比例。使用对数形式可以使放大和缩小具有对称惩罚。

### 旋转误差

旋转误差衡量两张图整体主方向是否一致：

$$
E_r=\frac{\min\left(|\theta_P-\theta_G|,\ 180^\circ-|\theta_P-\theta_G|\right)}{180^\circ}
$$

其中，$|\theta_P-\theta_G|$ 表示生成 CAD 与参考 CAD 主方向的角度差。

## 子分数定义

设平移容忍阈值为 $\tau_t$，缩放容忍阈值为 $\tau_s$，旋转容忍阈值为 $\tau_r$。

平移一致性分数为：

$$
S_t=\max\left(0,\ 1-\frac{E_t}{\tau_t}\right)
$$

缩放一致性分数为：

$$
S_s=\max\left(0,\ 1-\frac{E_s}{\tau_s}\right)
$$

旋转一致性分数为：

$$
S_r=\max\left(0,\ 1-\frac{E_r}{\tau_r}\right)
$$

其中，$S_t,S_s,S_r\in[0,1]$。分数越接近 $1$，表示对应维度越一致；分数为 $0$，表示对应误差已经达到或超过容忍阈值。

## Level0 总分

Level0 全局坐标一致性分数定义为：

$$
S_{\mathrm{align}}=w_tS_t+w_sS_s+w_rS_r
$$

其中：

$$
w_t+w_s+w_r=1,\quad w_t,w_s,w_r\ge 0
$$

推荐默认权重为：

$$
w_t=0.5,\quad w_s=0.3,\quad w_r=0.2
$$

因此默认总分为：

$$
S_{\mathrm{align}}=0.5S_t+0.3S_s+0.2S_r
$$

## 分数含义

$$
S_{\mathrm{align}}\in[0,1]
$$

- $S_{\mathrm{align}}=1$ 表示生成 CAD 与参考 CAD 在整体位置、尺度和方向上完全一致。
- $S_{\mathrm{align}}$ 越接近 $0$，表示生成 CAD 与参考 CAD 的全局坐标框架偏差越大。
- Level0 只解释全局坐标一致性，不解释局部图元缺失、图元类型错误、标注错误或工程语义错误。

## 输出指标

Level0 输出以下量化结果：

$$
\left(S_{\mathrm{align}},\ S_t,\ S_s,\ S_r,\ E_t,\ E_s,\ E_r\right)
$$

其中，$S_{\mathrm{align}}$ 是 Level0 主分数，$S_t$、$S_s$、$S_r$ 是子分数，$E_t$、$E_s$、$E_r$ 是对应误差。
