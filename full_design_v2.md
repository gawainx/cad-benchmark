# 二维 CAD 分层评估体系 v2

## 总体定义

本评估体系用于比较 Agent 生成 CAD 与人工参考 CAD 的内容一致性。输入只使用参考 DXF 和生成 DXF 中可直接获得的二维 CAD 对象，不依赖 DSL，也不引入外部工程规则表。

评估采用 Level0 到 Level3 的分层结构：

| 层级 | 名称 | 评估范围 | 主分数 |
| --- | --- | --- | --- |
| Level0 | 全局坐标一致性 | 整张图的全局位置、尺度、方向 | $S_{\mathrm{align}}$ |
| Level1 | 形状级几何一致性 | 三角形、矩形、圆形、多边形等独立形状对象 | $S_{\mathrm{shape}}$ |
| Level2 | 标注与文本一致性 | 文字、编号、尺寸值、角度值等标注对象 | $S_{\mathrm{anno}}$ |
| Level3 | 标注与工程对象关系语义一致性 | 标注是否关联到正确工程对象，并表达正确关系 | $S_{\mathrm{semantic}}$ |

层级依赖关系为：

$$
\mathrm{Level0}\rightarrow\{\mathrm{Level1},\mathrm{Level2}\}\rightarrow\mathrm{Level3}
$$

Level0 提供全局对齐背景；Level1 和 Level2 在对齐后的 CAD 对象上分别评价形状与标注；Level3 使用 Level1 的形状匹配结果和 Level2 的标注匹配结果，评价标注与工程对象之间的关系一致性。

---

## Level0：全局坐标一致性

### 评估范围

Level0 评价生成 CAD 与参考 CAD 在全局坐标框架上的一致程度。该层只看整张图的整体几何框架，包括：

- 整体位置是否一致。
- 整体尺度是否一致。
- 整体方向是否一致。

Level0 不评价局部图元是否缺失，不评价形状类型是否正确，不评价标注内容，也不评价工程语义。

### 评估内容

Level0 从参考 CAD 和生成 CAD 的二维几何点集中提取全局特征：

- 几何中心 $c_G,c_P$。
- 包围盒对角线长度 $d_G,d_P$。
- 主方向 $\theta_G,\theta_P$。

对应计算三个误差：

$$
E_t=\frac{\lVert c_P-c_G\rVert_2}{d_G}
$$

$$
E_s=\left|\log\frac{d_P}{d_G}\right|
$$

$$
E_r=\frac{\min\left(|\theta_P-\theta_G|,\ 180^\circ-|\theta_P-\theta_G|\right)}{180^\circ}
$$

三个误差分别转换为一致性分数：

$$
S_t=\max\left(0,\ 1-\frac{E_t}{\tau_t}\right)
$$

$$
S_s=\max\left(0,\ 1-\frac{E_s}{\tau_s}\right)
$$

$$
S_r=\max\left(0,\ 1-\frac{E_r}{\tau_r}\right)
$$

Level0 总分为：

$$
S_{\mathrm{align}}=w_tS_t+w_sS_s+w_rS_r
$$

默认权重为：

$$
w_t=0.5,\quad w_s=0.3,\quad w_r=0.2
$$

输出指标为：

$$
\left(S_{\mathrm{align}},\ S_t,\ S_s,\ S_r,\ E_t,\ E_s,\ E_r\right)
$$

---

## Level1：形状级几何一致性

### 评估范围

Level1 评价生成 CAD 与参考 CAD 在形状级几何对象上的一致程度。该层关注独立形状对象本身，包括：

- 三角形。
- 矩形。
- 圆形。
- 多边形。

形状对象由 CAD 中的二维闭合几何轮廓或圆形对象得到。Level1 只评价形状数量、形状类型和形状参数，不评价文字标注、尺寸标注、连接关系或工程语义。

### 评估内容

单个形状对象定义为：

$$
o=(t,c,a,b,\phi)
$$

其中，$t$ 表示形状类型，$c$ 表示形状中心，$a$ 表示面积，$b$ 表示包围盒，$\phi$ 表示主方向。

参考形状 $g_i$ 与生成形状 $p_j$ 的匹配条件为：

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

匹配结果形成一对一匹配集合 $\mathcal{M}$。基于 $\mathcal{M}$ 计算形状匹配完整性：

$$
F1_{\mathrm{shape}}
=
\frac{
2\operatorname{Precision}_{\mathrm{shape}}\operatorname{Recall}_{\mathrm{shape}}
}{
\operatorname{Precision}_{\mathrm{shape}}+\operatorname{Recall}_{\mathrm{shape}}
}
$$

对每一对匹配形状，计算参数一致性：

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

- $S_c$ 评价形状中心位置偏差。
- $S_a$ 评价形状面积偏差。
- $S_b$ 评价包围盒重合程度。
- $S_\phi$ 评价形状方向偏差。

整体参数一致性为：

$$
S_{\mathrm{param}}
=
\frac{1}{|\mathcal{M}|}
\sum_{(g,p)\in\mathcal{M}}
S_{\mathrm{one}}(g,p)
$$

Level1 总分为：

$$
S_{\mathrm{shape}}
=
w_mF1_{\mathrm{shape}}
+
w_pS_{\mathrm{param}}
$$

默认权重为：

$$
w_m=0.6,\quad w_p=0.4
$$

输出指标为：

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

---

## Level2：标注与文本一致性

### 评估范围

Level2 评价生成 CAD 与参考 CAD 在标注与文本对象上的一致程度。该层关注标注对象本身，包括：

- 普通文字。
- 尺寸标注。
- 角度标注。
- 编号或标签。

Level2 只评价标注数量、标注类型、内容、位置、尺度和方向，不评价标注是否指向正确形状，不评价编号是否属于正确设备，也不评价尺寸是否量到正确对象。

### 评估内容

单个标注对象定义为：

$$
o^{(a)}=(t,v,c,h,\phi)
$$

其中，$t$ 表示标注类型，$v$ 表示标注内容，$c$ 表示位置中心，$h$ 表示文字高度或标注尺度，$\phi$ 表示标注方向。

参考标注 $g_i^{(a)}$ 与生成标注 $p_j^{(a)}$ 的匹配条件为：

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

匹配不要求内容相同，内容正确性单独评价。匹配结果形成一对一匹配集合 $\mathcal{M}_a$，并计算：

$$
F1_{\mathrm{anno}}
=
\frac{
2\operatorname{Precision}_{\mathrm{anno}}\operatorname{Recall}_{\mathrm{anno}}
}{
\operatorname{Precision}_{\mathrm{anno}}+\operatorname{Recall}_{\mathrm{anno}}
}
$$

Level2 的内容一致性包括：

- 内容一致性 $S_{\mathrm{value}}$：文本内容完全一致，数值内容按容忍阈值计算偏差。
- 位置一致性 $S_{\mathrm{loc}}$：标注位置中心偏差越小分数越高。
- 尺度与方向一致性 $S_{\mathrm{style}}$：综合文字高度、标注尺度和方向偏差。

Level2 总分为：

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

默认权重为：

$$
w_m=0.35,\quad
w_v=0.40,\quad
w_l=0.15,\quad
w_s=0.10
$$

输出指标为：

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

---

## Level3：标注与工程对象关系语义一致性

### 评估范围

Level3 评价生成 CAD 是否复现参考 CAD 中已经存在的标注和工程对象关系。该层关注标注指向、归属、测量和描述关系，包括：

- 编号、名称或标签是否归属于正确设备、区域或对象。
- 尺寸标注是否测量正确对象长度、对象间距或对象到边界距离。
- 角度标注是否描述正确方向或夹角。
- 说明文字是否描述正确设备、区域、边界或图面对象。
- 线缆标签、路径说明或走向文字是否描述正确线缆路径。

Level3 是当前体系的最后一层。它只评价参考 CAD 中已有标注-对象关系是否被生成 CAD 复现，不评价设备布置是否满足规范、间距是否合规、接地或线缆是否满足工程规则，也不评价设计可交付性。

### 评估内容

Level3 使用两个前置匹配集合：

$$
\mathcal{M}_s\subseteq G\times P
$$

$$
\mathcal{M}_a\subseteq G^{(a)}\times P^{(a)}
$$

其中，$\mathcal{M}_s$ 来自 Level1，表示参考形状与生成形状的对应关系；$\mathcal{M}_a$ 来自 Level2，表示参考标注与生成标注的对应关系。没有进入前置匹配集合的形状或标注不能形成可比较关系。

单个工程对象定义为：

$$
o=(u,t,b,c)
$$

其中，$u$ 表示对象标识，$t$ 表示对象类型，$b$ 表示包围盒，$c$ 表示对象中心或代表点。

单个标注-对象关系定义为：

$$
r=(a,o,q,v)
$$

其中，$a$ 表示标注对象，$o$ 表示被标注指向或描述的工程对象，$q$ 表示关系类型，$v$ 表示关系携带的内容或属性。

关系类型集合为：

$$
\mathcal{Q}
=
\{
\mathrm{belongs\_to},
\mathrm{measures\_length},
\mathrm{measures\_angle},
\mathrm{describes\_object},
\mathrm{describes\_route}
\}
$$

参考关系 $r=(a,o,q,v)$ 与生成关系 $\hat{r}=(\hat{a},\hat{o},\hat{q},\hat{v})$ 的匹配条件为：

$$
\operatorname{match}(r,\hat{r})
=
\mathbf{1}
\left(
(a,\hat{a})\in\mathcal{M}_a
\land
(o,\hat{o})\in\mathcal{M}_s
\land
q=\hat{q}
\right)
$$

匹配结果形成一对一关系匹配集合 $\mathcal{M}_r$，并计算关系完整性：

$$
F1_{\mathrm{rel}}
=
\frac{
2\operatorname{Precision}_{\mathrm{rel}}\operatorname{Recall}_{\mathrm{rel}}
}{
\operatorname{Precision}_{\mathrm{rel}}+\operatorname{Recall}_{\mathrm{rel}}
}
$$

Level3 的语义一致性包括：

- 关系完整性 $F1_{\mathrm{rel}}$：参考关系是否被生成关系覆盖，生成关系是否存在多余项。
- 关联对象一致性 $S_{\mathrm{target}}$：匹配标注是否指向 Level1 中对应的工程对象。
- 关系类型一致性 $S_{\mathrm{reltype}}$：匹配标注是否表达相同关系类型。
- 关系属性一致性 $S_{\mathrm{relvalue}}$：匹配关系携带的文本或数值属性是否一致。

Level3 总分为：

$$
S_{\mathrm{semantic}}
=
w_fF1_{\mathrm{rel}}
+
w_oS_{\mathrm{target}}
+
w_qS_{\mathrm{reltype}}
+
w_vS_{\mathrm{relvalue}}
$$

默认权重为：

$$
w_f=0.45,\quad
w_o=0.30,\quad
w_q=0.15,\quad
w_v=0.10
$$

输出指标为：

$$
\left(
S_{\mathrm{semantic}},
F1_{\mathrm{rel}},
\operatorname{Precision}_{\mathrm{rel}},
\operatorname{Recall}_{\mathrm{rel}},
S_{\mathrm{target}},
S_{\mathrm{reltype}},
S_{\mathrm{relvalue}}
\right)
$$

---

## 层级边界汇总

| 层级 | 只评价 | 不评价 |
| --- | --- | --- |
| Level0 | 全局平移、缩放、旋转 | 局部图元缺失、图元类型、标注、工程语义 |
| Level1 | 独立形状对象的匹配完整性和参数一致性 | 标注文本、尺寸含义、连接关系、工程语义 |
| Level2 | 标注与文本对象的匹配完整性、内容、位置、尺度、方向 | 标注指向对象、设备归属、尺寸测量对象、工程语义 |
| Level3 | 标注与工程对象之间的关系复现 | 工程规范合规、设计可交付性、新增工程规则判断 |

---

## 最终输出

当前体系不把四个 Level 强行合并成一个总分。每个 Level 输出独立主分数和子指标，用于定位不同类型的 CAD 生成误差：

- $S_{\mathrm{align}}$ 解释全局坐标框架偏差。
- $S_{\mathrm{shape}}$ 解释形状级几何内容偏差。
- $S_{\mathrm{anno}}$ 解释标注与文本对象偏差。
- $S_{\mathrm{semantic}}$ 解释标注与工程对象关系偏差。

如果需要形成样本级综合判断，可以在具体实验报告中按任务目标设置权重，但该权重不属于 Level0 到 Level3 的基础评估定义。
