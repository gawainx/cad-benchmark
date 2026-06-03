# Level3：标注与工程对象关系语义一致性评估

## 评估目标

Level3 用于量化生成 CAD 与参考 CAD 在标注和工程对象关系上的一致程度，重点评估文字、编号、尺寸、角度和说明类标注是否关联到正确的工程对象，并表达正确的工程语义关系。

该层以 Level1 的形状级几何匹配结果和 Level2 的标注与文本匹配结果为前置输入。

Level3 是当前评估体系的最后一层。该层只评价人工参考 CAD 中已经存在的标注-对象关系是否被生成 CAD 复现，不评价设备布置是否满足规范、间距是否合规、接地或线缆是否满足工程规则，也不引入新的评估层级。

## 输入依赖

设 Level1 输出的形状匹配集合为：

$$
\mathcal{M}_s\subseteq G\times P
$$

其中，$G$ 是参考 CAD 的形状对象集合，$P$ 是生成 CAD 经过全局对齐后的形状对象集合。

设 Level2 输出的标注匹配集合为：

$$
\mathcal{M}_a\subseteq G^{(a)}\times P^{(a)}
$$

其中，$G^{(a)}$ 是参考 CAD 的标注与文本对象集合，$P^{(a)}$ 是生成 CAD 经过全局对齐后的标注与文本对象集合。

Level3 使用 $\mathcal{M}_s$ 和 $\mathcal{M}_a$ 建立参考 CAD 与生成 CAD 之间的对象映射。没有进入前置匹配集合的形状或标注不能形成可比较的关系，因为此时无法判断生成对象是否对应参考对象。

## 工程对象集合定义

设参考 CAD 的可关联工程对象集合为：

$$
O_G=\{o_i\}_{i=1}^{n}
$$

设生成 CAD 的可关联工程对象集合为：

$$
O_P=\{\hat{o}_j\}_{j=1}^{m}
$$

工程对象来自 CAD 中的二维形状、设备符号、闭合轮廓、线缆路径、边界对象和其他可被标注指向的图面对象。工程对象不依赖 DSL，也不依赖外部规则表。

单个工程对象定义为：

$$
o=(u,t,b,c)
$$

其中：

- $u$ 表示对象在当前 CAD 内部的对象标识。
- $t$ 表示对象类型，例如设备形状、线缆路径、边界、墙体、孔洞、区域或参考方向对象。
- $b$ 表示对象包围盒。
- $c\in\mathbb{R}^2$ 表示对象中心或代表点。

## 关系集合定义

参考 CAD 的标注-对象关系集合定义为：

$$
R_G=\{r_i\}_{i=1}^{N}
$$

生成 CAD 的标注-对象关系集合定义为：

$$
R_P=\{\hat{r}_j\}_{j=1}^{M}
$$

单个关系定义为：

$$
r=(a,o,q,v)
$$

其中：

- $a$ 表示参与关系的标注对象。
- $o$ 表示被标注指向或描述的工程对象。
- $q$ 表示关系类型。
- $v$ 表示关系携带的标注内容或关系属性。

关系类型集合定义为：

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

其中：

- $\mathrm{belongs\_to}$ 表示编号、名称或标签归属于某个设备、区域或对象。
- $\mathrm{measures\_length}$ 表示尺寸标注测量某个对象长度、对象间距或对象到边界距离。
- $\mathrm{measures\_angle}$ 表示角度标注描述某个对象方向或两个方向之间的夹角。
- $\mathrm{describes\_object}$ 表示说明文字描述某个设备、区域、边界或图面对象。
- $\mathrm{describes\_route}$ 表示线缆标签、路径说明或走向文字描述某条线缆路径。

这些关系覆盖当前评估体系中标注和工程对象之间的核心语义连接。工程规则、规范合规和设计可交付性不属于关系类型集合，因为这些内容评价的是图纸是否满足工程约束，而不是生成 CAD 是否复现参考 CAD 中已有的标注-对象关系。

## 关系抽取定义

对每个标注对象 $a$，其候选目标对象集合定义为：

$$
C(a)=\{o\in O:\operatorname{near}(a,o)=1\}
$$

其中，$\operatorname{near}(a,o)$ 表示标注 $a$ 与工程对象 $o$ 在图面上存在可解释的空间邻近、引线连接、尺寸扩展线连接、端点吸附或包围关系。

标注 $a$ 与对象 $o$ 的关系成立条件定义为：

$$
\operatorname{rel}(a,o,q)=
\mathbf{1}
\left(
q=\psi(a,o)
\land
o=\arg\max_{o'\in C(a)} H(a,o')
\right)
$$

其中：

- $\psi(a,o)$ 表示由标注类型和对象类型确定的关系类型。
- $H(a,o')$ 表示标注 $a$ 与候选对象 $o'$ 的关联强度。
- $\arg\max$ 表示在候选对象中选择关联强度最高的对象作为该标注的目标对象。

$H(a,o)$ 可以由标注与对象距离、引线端点、尺寸扩展线端点、角度顶点、文字包围盒和对象包围盒关系共同确定。该定义只说明关系如何从 CAD 对象中形成，不要求引入 DSL 或人工外部标注。

## 关系匹配定义

参考关系 $r=(a,o,q,v)$ 与生成关系 $\hat{r}=(\hat{a},\hat{o},\hat{q},\hat{v})$ 的匹配关系定义为：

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

其中，$(a,\hat{a})\in\mathcal{M}_a$ 表示关系中的标注对象已经在 Level2 中匹配成功，$(o,\hat{o})\in\mathcal{M}_s$ 表示关系中的工程对象已经在 Level1 中匹配成功，$q=\hat{q}$ 表示关系类型一致。

匹配结果形成一组一对一关系匹配集合：

$$
\mathcal{M}_r\subseteq R_G\times R_P
$$

其中，每个参考关系最多匹配一个生成关系，每个生成关系最多匹配一个参考关系。

## 关系 Precision / Recall / F1

匹配成功的关系数量定义为：

$$
TP_r=|\mathcal{M}_r|
$$

生成 CAD 中未匹配到参考关系的数量定义为：

$$
FP_r=M-TP_r
$$

参考 CAD 中未被生成 CAD 匹配到的关系数量定义为：

$$
FN_r=N-TP_r
$$

关系精度定义为：

$$
\operatorname{Precision}_{\mathrm{rel}}
=
\frac{TP_r}{TP_r+FP_r}
$$

关系召回定义为：

$$
\operatorname{Recall}_{\mathrm{rel}}
=
\frac{TP_r}{TP_r+FN_r}
$$

关系 F1 定义为：

$$
F1_{\mathrm{rel}}
=
\frac{
2\operatorname{Precision}_{\mathrm{rel}}\operatorname{Recall}_{\mathrm{rel}}
}{
\operatorname{Precision}_{\mathrm{rel}}+\operatorname{Recall}_{\mathrm{rel}}
}
$$

当 $\operatorname{Precision}_{\mathrm{rel}}+\operatorname{Recall}_{\mathrm{rel}}=0$ 时，定义：

$$
F1_{\mathrm{rel}}=0
$$

## 关联对象一致性

关联对象一致性用于评价匹配标注是否指向正确工程对象。即使标注内容在 Level2 中匹配成功，如果它关联到错误设备、错误边界、错误线缆或错误方向对象，该分数也会下降。

对匹配集合 $\mathcal{M}_a$ 中的每一对标注 $(a,\hat{a})$，定义其目标对象一致性分数：

$$
S_o(a,\hat{a})
=
\mathbf{1}
\left(
(\tau(a),\tau(\hat{a}))\in\mathcal{M}_s
\right)
$$

其中：

- $\tau(a)$ 表示参考 CAD 中标注 $a$ 关联的目标工程对象。
- $\tau(\hat{a})$ 表示生成 CAD 中标注 $\hat{a}$ 关联的目标工程对象。
- $(\tau(a),\tau(\hat{a}))\in\mathcal{M}_s$ 表示两个目标工程对象在 Level1 中是同一参考对象的对应生成对象。

整体关联对象一致性分数定义为：

$$
S_{\mathrm{target}}
=
\frac{1}{|\mathcal{M}_a|}
\sum_{(a,\hat{a})\in\mathcal{M}_a}
S_o(a,\hat{a})
$$

当 $|\mathcal{M}_a|=0$ 时，定义：

$$
S_{\mathrm{target}}=0
$$

## 关系类型一致性

关系类型一致性用于评价匹配标注是否表达相同类型的工程语义。它区分“文字内容正确”与“文字表达的关系正确”。

对匹配集合 $\mathcal{M}_a$ 中的每一对标注 $(a,\hat{a})$，定义关系类型一致性分数：

$$
S_q(a,\hat{a})
=
\mathbf{1}
\left(
\rho(a)=\rho(\hat{a})
\right)
$$

其中，$\rho(a)$ 表示标注 $a$ 在其 CAD 中形成的关系类型。

整体关系类型一致性分数定义为：

$$
S_{\mathrm{reltype}}
=
\frac{1}{|\mathcal{M}_a|}
\sum_{(a,\hat{a})\in\mathcal{M}_a}
S_q(a,\hat{a})
$$

当 $|\mathcal{M}_a|=0$ 时，定义：

$$
S_{\mathrm{reltype}}=0
$$

## 关系属性一致性

关系属性一致性用于评价匹配关系携带的工程语义属性是否一致。该指标处理同一标注指向同一对象、关系类型也相同，但关系属性仍存在偏差的情况。

对匹配集合 $\mathcal{M}_r$ 中的每一对关系 $(r,\hat{r})$，定义关系属性一致性分数：

$$
S_v(r,\hat{r})
=
\operatorname{sim}(v,\hat{v})
$$

其中，$\operatorname{sim}(v,\hat{v})\in[0,1]$ 表示关系属性相似度。

对于文本型关系属性：

$$
\operatorname{sim}(v,\hat{v})
=
\mathbf{1}(v=\hat{v})
$$

对于数值型关系属性：

$$
\operatorname{sim}(v,\hat{v})
=
\max
\left(
0,\
1-\frac{|v-\hat{v}|}{\tau_v}
\right)
$$

其中，$\tau_v$ 是关系属性的数值容忍阈值。

整体关系属性一致性分数定义为：

$$
S_{\mathrm{relvalue}}
=
\frac{1}{|\mathcal{M}_r|}
\sum_{(r,\hat{r})\in\mathcal{M}_r}
S_v(r,\hat{r})
$$

当 $|\mathcal{M}_r|=0$ 时，定义：

$$
S_{\mathrm{relvalue}}=0
$$

## Level3 总分

Level3 标注与工程对象关系语义一致性分数定义为：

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

其中：

$$
w_f+w_o+w_q+w_v=1,\quad w_f,w_o,w_q,w_v\ge 0
$$

$w_f$ 是关系完整性的权重，控制 $F1_{\mathrm{rel}}$ 在总分中的占比；$w_o$ 是关联对象一致性的权重，控制 $S_{\mathrm{target}}$ 在总分中的占比；$w_q$ 是关系类型一致性的权重，控制 $S_{\mathrm{reltype}}$ 在总分中的占比；$w_v$ 是关系属性一致性的权重，控制 $S_{\mathrm{relvalue}}$ 在总分中的占比。

默认权重为：

$$
w_f=0.45,\quad
w_o=0.30,\quad
w_q=0.15,\quad
w_v=0.10
$$

因此默认总分为：

$$
S_{\mathrm{semantic}}
=
0.45F1_{\mathrm{rel}}
+
0.30S_{\mathrm{target}}
+
0.15S_{\mathrm{reltype}}
+
0.10S_{\mathrm{relvalue}}
$$

该权重分配的理由是：关系完整性同时惩罚漏关系和多余关系，是该层对标注-对象语义复现程度的主判断；关联对象一致性直接反映标注是否贴到或指向正确工程对象，是标注语义错误中最常见且影响最大的错误；关系类型一致性用于区分同一标注是否表达同一种工程关系；关系属性一致性用于补充已经匹配关系中的属性偏差，且标注内容本身已经在 Level2 中评价，因此在 Level3 中占比较低。

## 分数含义

$$
S_{\mathrm{semantic}}\in[0,1]
$$

- $S_{\mathrm{semantic}}=1$ 表示生成 CAD 与参考 CAD 在标注-对象关系、关联目标、关系类型和关系属性上完全一致。
- $S_{\mathrm{semantic}}$ 越接近 $0$，表示生成 CAD 对参考 CAD 中标注与工程对象关系的复现程度越低。
- Level3 只解释标注与工程对象之间的关系语义一致性，不解释形状几何误差、标注文本误差、设备布置规范、工程规则或设计可交付性。

## 输出指标

Level3 输出以下量化结果：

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

其中，$S_{\mathrm{semantic}}$ 是 Level3 主分数，$F1_{\mathrm{rel}}$ 表示关系完整性，$S_{\mathrm{target}}$ 表示关联对象一致性，$S_{\mathrm{reltype}}$ 表示关系类型一致性，$S_{\mathrm{relvalue}}$ 表示关系属性一致性。
