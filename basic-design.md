
# 基站平面CAD内容生成评估设计

> 状态：草稿 | 来源：本次对话补充范围、CAD sketch constraint 资料与二维 CAD 交换格式经验 | 最后更新：2026-05-28

## 核心结论

这篇评估设计需要收窄为“面向基站设计的 2D 平面 CAD 内容生成评估”。评估对象不再是通用 3D CAD、零件建模、B-Rep、装配体或 feature tree，而是站点平面图、机房/机柜平面布置图、设备俯视图、走线/接地/供电平面图等二维工程图。

因此，golden 的核心应从 `STEP + B-Rep + 3D mesh` 调整为默认必备的 `golden.dxf`。结构化标注、规则脚本和 `layer_schema.json` 都是增强项，不应作为首版评估的前置条件。主指标也应从体积、表面积、3D Chamfer、装配干涉，调整为 2D 几何误差、块/符号 F1、尺寸标注通过率、设备与线缆拓扑正确率、基站设计规则通过率。

推荐评估策略是：先以 DXF 为唯一默认输入做可打开、单位、坐标系和基础对象解析；再比较 2D 几何、符号、文字、尺寸、连接关系；如果额外提供 `layer_schema.json`，再追加图层命名、线型、颜色、块名和文字样式的交付规范检查。渲染图只能由 DXF 自动导出作为诊断，不要求样本额外提供图片或多模态资产。

## 范围边界

### 纳入范围

本评估只覆盖基站设计里的二维平面 CAD，包括：

- 站点总平面图：塔桅、机房、机柜、围墙、道路、红线、地物、定位点。
- 设备平面布置图：BBU、RRU、AAU、天线、GPS、配电箱、电池柜、传输设备、走线架、接地排。
- 俯视图：机柜俯视、抱杆俯视、天面设备俯视、设备基础俯视。
- 线缆与接地平面图：电源线、光纤、馈线、接地线、线缆路径、桥架/线槽。
- 标注与图例：尺寸、编号、方位角、图层、块名、符号、文字说明、材料表引用。

### 排除范围

当前版本不评估：

- 3D 零件建模、实体建模、B-Rep 曲面质量。
- 机械零件 feature tree、extrude/revolve/cut 等三维构造序列。
- 多零件装配干涉、三维位姿矩阵、三维体积/面积误差。
- 立面图、剖面图、三维透视图。若后续要纳入，应作为独立任务类型扩展。

## CAD评测集如何构建

### 单条数据字段

每条样本建议保存为一个 manifest，并引用默认必备的 DXF 文件。结构化标注、领域规则和 `layer_schema.json` 可以逐步补充，不作为最小评估前置条件。

| 字段 | 示例 | 作用 |
| --- | --- | --- |
| `sample_id` | `bs_plan_eval_000123` | 唯一标识，支持回归和失败追踪 |
| `task_type` | `text_to_site_plan` / `dxf_revision` / `equipment_layout` / `cable_routing` | 决定输入、golden 和 evaluator 分支 |
| `natural_language_spec` | “生成一个三扇区楼顶基站设备平面布置图” | 用户意图输入 |
| `base_station_scenario` | `rooftop_macro` / `ground_tower` / `indoor_room` / `cabinet_site` | 基站场景类型 |
| `input_assets` | 旧版 DXF、坐标表、设备清单 | 条件生成或改图任务输入；不默认引入图片或文档解析链路 |
| `golden_files` | `golden.dxf` | 默认必备 golden；所有自动评估先基于 DXF 完成 |
| `optional_files` | `annotations.json`、`layer_schema.json` | 可选增强文件；缺失时不阻塞基础评估 |
| `target_modality` | `2d_plan` / `top_view` / `floor_plan` | 限定为二维平面或俯视图 |
| `layer_schema` | 可选：`equipment`、`cable_power`、`cable_fiber`、`grounding`、`dimension` | 增强项；用于交付规范检查，不是基础评估前提 |
| `block_annotations` | antenna、rru、bbu、cabinet、pole、tray、ground_bar | 支持块/符号级 F1 |
| `geometry_annotations` | polyline、line、arc、circle、hatch、boundary | 支持 2D 几何匹配 |
| `text_annotations` | 设备编号、方位角、尺寸文字、图例说明 | 支持文字和标注检查 |
| `dimension_annotations` | 设备间距、边界距离、线缆长度、方位角 | 支持尺寸通过率 |
| `connectivity_annotations` | RRU 到天线、BBU 到 RRU、电源到设备、接地到接地排 | 支持拓扑连接检查 |
| `domain_rules` | 最小间距、禁止重叠、线缆必须接地、图例必须完整 | 支持基站设计规则检查 |
| `units` | `mm` / `m` | 防止缩放错误 |
| `coordinate_system` | 原点、北向、比例尺、站点坐标 | 防止旋转、镜像、位移误判 |
| `tolerance` | `length_abs_mm: 50`、`angle_deg: 1`、`pixel_iou: 0.95` | 按工程图精度设置阈值 |
| `diagnostic_render` | evaluator 从 DXF 自动导出的 `top.png` | 只用于失败诊断，不要求样本提供图片 |
| `equivalence_policy` | `layout_equivalent` / `annotation_equivalent` / `cad_layer_exact` | 明确是否允许多解 |
| `evaluator_config` | DXF parser、字体映射、matcher 权重、门禁阈值 | 保证复现 |
| `judgement_scripts` | `check_clearance.py`、`check_connectivity.py` | 样本级领域规则 |
| `split` | train / validation / test / hidden | 防止泄漏 |
| `source_license` | 数据来源和许可 | 方便审计和发布 |

### Golden 的层次

golden 的默认必备文件只有 `golden.dxf`。这是因为基站平面 CAD 的关键评估对象本来就在 DXF 里：图元、图层、块、文字、尺寸、坐标和线型都可以从 CAD 原生对象解析出来，不需要先绑定图片、文档渲染或其他多模态资产。

`layer_schema.json` 有价值，但不是首版评估的必要条件。它不应该单独写成一个抽象层级，而应该嵌入每个 prediction-golden 比较器：没有 schema 时，每个比较器都以 golden DXF 自身作为相对参考；有 schema 时，同一个比较器再追加交付规范判定。这样 evaluator 可以在同一条流水线里同时产出基础内容正确性和可选规范合规性。

这套结构覆盖三种等价：版式等价、标注等价、CAD 规范等价。版式等价关注图面表达是否一致；标注等价关注设备、尺寸、文字和连接是否正确；CAD 规范等价只有在提供 `layer_schema.json` 或等价规范配置时才启用。

## Prediction 和 Golden 怎么比较

### 0. 可打开与规范门禁

第一层只判断 prediction 的 DXF 能否进入 2D CAD 评估流程。比较对象是模型输出的 DXF、导入日志和解析后的 CAD 对象表。matcher 是 DXF parser、CAD importer、字体/线型映射器和基础对象检查器。

需要属性：

| 属性 | 来自哪里 | 用途 |
| --- | --- | --- |
| `file_path`、`file_size`、`dxf_version` | prediction DXF / golden DXF | 判断文件是否存在、是否为空、DXF 版本是否可解析 |
| `units`、`scale`、`north_angle_deg`、`origin` | manifest、DXF header、图签文字 | 做坐标和尺度归一化 |
| `entity_count_by_type` | DXF entities | 判断是否有 line、polyline、circle、arc、insert、text、dimension 等有效图元 |
| `layers`、`blocks`、`styles`、`dimstyles` | DXF tables | 判断图层、块、文字样式、尺寸样式是否可解析 |
| `parse_errors`、`missing_fonts` | importer 日志 | 记录乱码、字体缺失、导入失败原因 |

没有 `layer_schema.json` 时，门禁只检查文件和 CAD 对象本身：文件缺失、格式不合法、无法打开、没有有效图元、单位缺失、比例尺缺失、坐标系/北向缺失、块定义丢失、文字乱码、尺寸对象无法解析。这些失败会让样本无法进入后续比较，只计入 `validity_rate` 和失败原因分布。

有 `layer_schema.json` 时，在基础门禁之后追加规范门禁：必需图层是否存在、禁止图层是否出现、标准块定义是否齐全、必需文字样式和尺寸样式是否可解析。规范门禁失败不应覆盖基础 `validity_rate`，应单独记录为 `schema_gate_pass=false`，避免把“图纸内容无法评估”和“图纸交付规范不合格”混在一起。

### 1. 2D 几何比较

几何比较关注平面对象的位置、形状和尺度。常用做法是把 prediction 和 golden 都归一到同一单位、同一坐标系、同一北向后，抽取二维 primitives 或采样点集合再比较。

二维 Chamfer 距离可写为：

$$
d_{CD}^{2D}(P,G)=\frac{1}{|P|}\sum_{p\in P}\min_{g\in G}\|p-g\|_2^2+\frac{1}{|G|}\sum_{g\in G}\min_{p\in P}\|g-p\|_2^2
$$

公式含义：$P=\{p_i\}_{i=1}^{n}$ 是 prediction 中指定几何组采样得到的二维点集合，$G=\{g_j\}_{j=1}^{m}$ 是 golden 对应几何组采样得到的二维点集合；$p$ 和 $g$ 都是归一化后的二维坐标点 $(x,y)$；$|P|=n$、$|G|=m$ 是采样点数量；$\|p-g\|_2$ 是两个二维点的欧氏距离。第一项惩罚 prediction 多出来的线，第二项惩罚 golden 中被漏掉的线。

二维 Hausdorff 距离用于发现最大局部偏差：

$$
d_H^{2D}(P,G)=\max\left(\max_{p\in P}\min_{g\in G}\|p-g\|_2,\max_{g\in G}\min_{p\in P}\|g-p\|_2\right)
$$

公式含义：$d_H^{2D}$ 是两个二维点集合之间的最大最小距离；内层 $\min$ 表示某个点到另一张图最近点的距离；外层 $\max$ 取所有最近距离中的最大值。它用于发现最大局部偏差，例如边界线偏移、漏画一段线、线缆路径局部绕错。

需要属性：

| 属性 | 来自哪里 | 用途 |
| --- | --- | --- |
| `entity_id`、`entity_type` | DXF entities | 区分 line、polyline、arc、circle、hatch、insert 外框 |
| `geometry` | DXF entities | 获取端点、圆心、半径、圆弧角度、多段线顶点、闭合状态 |
| `layer`、`block_name` | DXF entity / insert | 做几何分组和弱语义归类 |
| `transform` | insert transform | 将 block 内部图元转换到全局坐标 |
| `units`、`scale`、`origin`、`north_angle_deg` | manifest / DXF | 统一 prediction 和 golden 坐标系 |
| `sample_step` 或 `sample_count` | evaluator config | 控制线和圆弧采样密度 |

对基站平面图，Chamfer 和 Hausdorff 只能说明“线条位置接近”，不能说明设备语义正确。主指标应同时报告关键边界、设备外框、线缆路径、道路/墙体/机房轮廓的分组误差。

没有 `layer_schema.json` 时，几何分组来自 golden DXF 自身：按 block 外框、闭合 polyline、hatch、dimension 引用对象和 layer 名弱匹配，得到设备 footprint、站点边界、走线路径等候选组。此时 evaluator 判断的是 prediction 是否复现 golden 的二维几何内容。

有 `layer_schema.json` 时，几何分组先通过 schema 映射到标准类别，例如 `site_boundary`、`equipment_footprint`、`cable_tray`、`dimension`。同样的 Chamfer、Hausdorff 和 footprint IoU 会按标准类别分别汇总，额外报告“对象画对了但放在错误标准类别/图层”的错误。

### 2. 图层、块与符号匹配

基站 CAD 的内容正确性高度依赖标准符号；交付合规性才依赖外部图层规范。比较对象包括 block、symbol insertion point、rotation、scale、attribute、图元外形，以及可选的 layer、line type、color、line weight 和命名规范。

需要属性：

| 属性 | 来自哪里 | 用途 |
| --- | --- | --- |
| `insert_id`、`block_name` | DXF insert | 标识设备符号实例和符号类型 |
| `insertion_point` | DXF insert | 比较设备位置 |
| `rotation_deg`、`scale_x`、`scale_y` | DXF insert | 比较朝向和缩放 |
| `attributes` | DXF attrib | 比较设备编号、扇区、设备型号等块属性 |
| `block_geometry_bbox`、`block_geometry_hash` | block definition | 没有标准块名时，用几何外形辅助识别符号 |
| `layer`、`color`、`line_type`、`line_weight` | DXF entity / layer table | 无 schema 时做相对一致性，有 schema 时做规范合规性 |
| `standard_type`、`required_attributes` | 可选 `layer_schema.json` | 将块和图层映射到 antenna、rru、cabinet 等标准类别 |

没有 `layer_schema.json` 时，符号类型优先来自 golden DXF 的 block 名和几何外形。matcher 使用候选边权做二分图匹配：block 名相似度、插入点距离、旋转角差、比例差、属性一致性、外框 IoU、对象所在 layer 与 golden 是否相同。这里的 layer 只作为相对参考，不能因为不符合某个外部标准而扣分。

有 `layer_schema.json` 时，matcher 先把 prediction 和 golden 的 block/layer 映射到标准设备类型，例如 antenna、rru、bbu_cabinet、ground_bar。匹配成功后追加规范检查：块名是否在标准库中、必需 attribute 是否存在、设备符号是否放在允许图层、线型/颜色/线宽是否符合对应设备类型。

符号级 precision、recall、F1 的计算为：

$$
\text{Precision}=\frac{TP}{TP+FP},\quad
\text{Recall}=\frac{TP}{TP+FN},\quad
F1=\frac{2PR}{P+R}
$$

公式含义：$TP$ 是匹配成功且类型正确的符号或块数量；$FP$ 是 prediction 中无法匹配到 golden、或匹配后类型错误的符号数量；$FN$ 是 golden 中没有被 prediction 覆盖的符号数量；$P$ 在 $F1$ 公式里表示 Precision，不是几何点集；$R$ 表示 Recall。天线、RRU、BBU、机柜、抱杆、走线架、接地排、配电箱、围墙、门、爬梯等对象应单独统计。

### 3. 文字、编号与尺寸标注比较

文字比较关注设备编号、扇区标签、方位角、图例、材料说明和尺寸文字。比较对象直接来自 DXF 里的 text、mtext 和 dimension 对象，不默认引入 OCR 或图片识别链路。

需要属性：

| 属性 | 来自哪里 | 用途 |
| --- | --- | --- |
| `text_id`、`raw_text`、`normalized_text` | DXF text / mtext / attrib | 比较设备编号、扇区、图例、说明文字 |
| `insert_point`、`rotation_deg`、`height`、`width_factor` | DXF text / mtext | 比较文字位置、方向和大小 |
| `text_style`、`layer` | DXF tables / entity | 无 schema 时做相对一致性，有 schema 时做样式合规 |
| `dimension_id`、`measurement`、`dim_type` | DXF dimension | 比较长度、角度、半径、直径等尺寸值 |
| `extension_points`、`text_midpoint` | DXF dimension | 判断尺寸标注关联的几何对象和标注位置 |
| `nearest_symbol_id` | matcher 结果 | 将编号、方位角、尺寸归属到具体设备或线缆 |

没有 `layer_schema.json` 时，文字 matcher 按文本内容、插入点、旋转角、文字高度和邻近设备匹配 prediction 与 golden。尺寸对象按 dimension value、关联几何、标注位置和单位比较，判断编号是否漏写、方位角是否错写、尺寸值是否超差。

有 `layer_schema.json` 时，在上述匹配后追加样式和格式检查：设备编号是否符合命名规则，方位角字段是否使用指定格式，文字高度/字体/对齐方式是否符合图层或标注类型要求，尺寸样式是否属于允许列表。

单个尺寸通过条件：

$$
\operatorname{pass}(k)=\mathbf{1}\left(|\hat{x}_k-x_k^*|\le \max(\tau_{\text{abs}},\tau_{\text{rel}}\cdot |x_k^*|)\right)
$$

公式含义：$k$ 是一个已匹配的尺寸项编号；$\hat{x}_k$ 是 prediction 中第 $k$ 个尺寸的数值；$x_k^*$ 是 golden 中对应尺寸的数值；$\tau_{\text{abs}}$ 是该尺寸类型的绝对公差；$\tau_{\text{rel}}$ 是相对公差；$\mathbf{1}(\cdot)$ 是指示函数，条件成立取 $1$，否则取 $0$。角度用角度公差；线缆长度、设备间距、离墙距离、抱杆间距用长度公差。

文字层的主指标包括：文本 exact match / normalized match、关键字段召回率、尺寸通过率、方位角通过率。诊断指标包括错字数、漏标数量、文本位置偏差、文字高度和样式差异。

### 4. 线缆、接地与连接拓扑比较

基站平面图不是简单画线，关键在于设备之间的连接关系正确。比较对象是 connectivity graph：节点是设备、端口、接地排、电源源点、光纤配线点；边是电源线、光纤、馈线、接地线、走线路径。

需要属性：

| 属性 | 来自哪里 | 用途 |
| --- | --- | --- |
| `node_id`、`node_type`、`node_bbox` | 符号匹配结果 | 表示天线、RRU、BBU、机柜、接地排、电源箱等连接节点 |
| `port_point` | annotations 或符号几何推断 | 判断线缆是否接到正确端口 |
| `route_id`、`route_geometry` | DXF line / polyline / arc | 表示线缆路径 |
| `route_layer`、`line_type`、`color` | DXF entity / layer table | 推断电源、光纤、馈线、接地线类型 |
| `start_point`、`end_point`、`snap_distance` | route geometry / evaluator config | 判断线缆端点是否吸附到设备或端口 |
| `connection_type` | golden DXF 推断或 `layer_schema.json` 映射 | 比较 power、fiber、rf、ground 等连接类型 |

连接 matcher 先匹配设备节点，再比较边四元组：

```text
(connection_type, matched_source_id, matched_target_id, route_geometry)
```

其中 `connection_type` 是连接类型，例如 `power`、`fiber`、`rf`、`ground`；`matched_source_id` 是已经与 golden 对齐后的起点设备或端口 ID；`matched_target_id` 是已经与 golden 对齐后的终点设备或端口 ID；`route_geometry` 是线缆路径的二维折线或曲线。连接 F1 的 $TP$、$FP$、$FN$ 与符号 F1 同构，只是统计对象从“符号”换成“连接边”。连接 F1 是主指标。没有 `layer_schema.json` 时，连接类型主要从 golden DXF 的线缆 layer 名、线型、颜色、端点位置和邻近文字推断；prediction 只需在同一相对语义下连接到正确设备，例如 RRU 到对应天线、BBU 到 RRU、电源到设备、设备到接地排。

有 `layer_schema.json` 时，连接边先映射到标准连接类型，例如 `power`、`fiber`、`rf`、`ground`。此时除了 source/target 正确，还要检查线缆对象是否在允许图层、是否使用对应线型/颜色、是否走允许的桥架或线槽类别。线缆跨越禁区、没有走桥架、同一连接重复绘制、线型或图层错误都应拆成独立失败原因。

### 5. 基站领域规则检查

领域规则用于判断图面是否可用于基站设计交付。规则可分为硬规则和软规则。

需要属性：

| 属性 | 来自哪里 | 用途 |
| --- | --- | --- |
| `rule_id`、`rule_type`、`weight` | annotations / judgement_scripts / 可选 schema | 标识规则、硬软类型和权重 |
| `required_symbols` | annotations / schema | 检查必需设备是否齐全 |
| `clearance_pairs`、`min_distance` | annotations / rule config | 检查设备间距、离墙距离、抱杆间距 |
| `forbidden_regions` | DXF boundary / annotations | 检查线缆或设备是否进入禁区 |
| `connectivity_requirements` | annotations / schema | 检查接地、电源、光纤、馈线是否连通 |
| `label_requirements` | annotations / schema | 检查编号、图例、方位角、比例尺、北向 |

没有 `layer_schema.json` 时，只运行能从 DXF 和 annotations 中直接得到输入的内容规则：必需设备齐全、设备不重叠、关键间距达标、接地必须闭合、线缆必须连通、比例尺和北向必须存在。这些规则依赖几何、符号、文字和连接比较结果，不依赖外部图层标准。

有 `layer_schema.json` 时，再追加规范规则：图例是否覆盖 schema 中出现的标准符号，线缆是否使用指定图层和线型，标注是否使用指定文字样式，同类对象是否按标准图层组织，编号顺序是否符合项目规则。

规则通过率可以写成：

$$
S_{rule}=\frac{\sum_i w_i\cdot \mathbf{1}(r_i=\text{pass})}{\sum_i w_i}
$$

公式含义：$S_{rule}$ 是规则加权通过率；$i$ 是规则编号；$r_i$ 是第 $i$ 条规则的判定结果；$\mathbf{1}(r_i=\text{pass})$ 表示规则通过时取 $1$、失败时取 $0$；$w_i$ 是规则权重。硬规则失败时可直接判样本不通过；软规则只作为诊断或扣分项。

### 6. 渲染视图比较

渲染比较只作为补充，且由 evaluator 从 DXF 自动导出。比较对象是固定字体、固定线宽、固定比例尺、固定画布下生成的 top/layout PNG。可使用 SSIM、像素差、边缘图 IoU、图元 raster IoU 或人工抽检。

需要属性：

| 属性 | 来自哪里 | 用途 |
| --- | --- | --- |
| `canvas_bbox`、`scale`、`dpi` | evaluator config / DXF extents | 保证 prediction 和 golden 渲染到同一画布 |
| `font_map`、`line_width_policy` | evaluator config | 固定字体和线宽，减少渲染差异噪声 |
| `visible_layers` | DXF layers / optional schema | 控制参与诊断渲染的图层 |
| `raster_pred`、`raster_gold` | evaluator render output | 计算像素差、边缘 IoU 或 SSIM |

边缘 IoU 可写为：

$$
IoU_{edge}=\frac{|E_{pred}\cap E_{gold}|}{|E_{pred}\cup E_{gold}|}
$$

公式含义：$E_{pred}$ 是 prediction 渲染图经过边缘提取得到的像素集合；$E_{gold}$ 是 golden 渲染图的边缘像素集合；$|E_{pred}\cap E_{gold}|$ 是两者重合的边缘像素数量；$|E_{pred}\cup E_{gold}|$ 是两者并集的边缘像素数量。

渲染指标能发现整体布局、遮挡和明显漏画，但不能证明 CAD 对象类型、图层、块名、文字、尺寸和连接关系正确。因此它只能做诊断指标，不能替代 CAD 原生对象比较。

## 指标分层

| 指标 | 类型 | 为什么用 | 主要风险 |
| --- | --- | --- | --- |
| validity / import success | 门禁项 | 文件不可打开时，下游评估没有意义 | 不同 CAD 软件容错不同 |
| units / scale / north check | 门禁项 | 基站平面图必须明确比例、单位和方向 | 部分旧图纸信息可能写在图签中 |
| layer schema compliance | 增强指标 | 只有提供 `layer_schema.json` 时才检查交付图层、线型和颜色 | 不能作为无 schema 样本的基础门禁 |
| 2D Chamfer Distance | 主指标 | 衡量线条和轮廓的整体几何接近度 | 不能表达设备语义 |
| 2D Hausdorff Distance | 诊断指标 | 捕捉局部最大偏差、漏线和错位 | 对噪声和采样敏感 |
| boundary / footprint IoU | 主指标或诊断指标 | 衡量设备外框、建筑边界、站点范围重合 | raster 分辨率会影响结果 |
| block / symbol F1 | 主指标 | 检查天线、RRU、BBU、机柜、抱杆等对象是否正确 | 符号库需要标准化 |
| text / label accuracy | 主指标 | 检查设备编号、扇区、图例和说明是否正确 | 字体和编码会影响解析 |
| dimension tolerance pass rate | 主指标 | 对工程尺寸最直接 | 依赖尺寸标注质量 |
| connectivity F1 | 主指标 | 检查线缆、电源、接地和设备连接是否正确 | 需要结构化端口标注 |
| domain rule pass rate | 主指标 | 检查基站设计语义是否可交付 | 规则需要按项目规范配置 |
| DXF diagnostic render similarity | 诊断指标 | 从 DXF 自动导出顶视图，快速发现布局和视觉错误 | 不能代表 CAD 对象正确 |
| LLM judge / 人工复核 | 辅助指标 | 处理开放式语义和图面美观 | 不稳定、成本高、不可替代自动判定 |

## 多解等价和常见误判

基站平面 CAD 存在多解等价。同一组设备可以在满足间距、连接和图面规范的前提下有不同布局；同一条线缆可以有多条合法路径；同一设备符号也可能因项目图例而略有差异。评估时应把等价策略写进样本：

- `layout_equivalent`：设备、边界、线缆和标注在公差内一致即可，允许不同图层实现细节。
- `annotation_equivalent`：关键设备编号、尺寸、方位角、连接关系必须一致，允许图面布局有小幅差异。
- `cad_layer_exact`：只在提供 `layer_schema.json` 时启用，要求图层、块名、线型、颜色、文字样式和交付规范一致。
- `rule_equivalent`：只要求满足基站领域规则，适合开放式布局生成任务。

常见误判包括：“图像看起来像但 CAD 对象不可编辑”“设备外框对了但块类型错了”“线缆看似连接但端点没有吸附到设备端口”“文字渲染正确但 CAD text 内容乱码”“设备位置接近但关键间距不达标”。这些问题需要用 CAD 原生对象、结构化标注和领域规则一起判断。

## MVP Schema

```json
{
  "sample_id": "bs_plan_eval_000123",
  "task_type": "text_to_site_plan",
  "base_station_scenario": "rooftop_macro",
  "natural_language_spec": "生成一个三扇区楼顶基站平面图，包含3副天线、3个RRU、1个BBU机柜、走线架、接地排和电源箱，并标注方位角与关键设备间距。",
  "input_assets": {
    "base_map_dxf": null,
    "equipment_list": "samples/bs_plan_eval_000123/equipment.csv"
  },
  "target_modality": "2d_plan",
  "golden_files": {
    "dxf": "samples/bs_plan_eval_000123/golden.dxf"
  },
  "optional_files": {
    "annotations": "samples/bs_plan_eval_000123/annotations.json",
    "layer_schema": null
  },
  "units": "mm",
  "coordinate_system": {
    "origin": "site_reference_point",
    "north_angle_deg": 0,
    "scale": "1:100"
  },
  "tolerance": {
    "length_abs_mm": 50,
    "length_rel": 0.005,
    "angle_deg": 1.0,
    "symbol_position_mm": 100,
    "route_offset_mm": 100
  },
  "annotations": {
    "blocks": [
      {"id": "ant_1", "type": "antenna", "azimuth_deg": 0, "sector": "A"},
      {"id": "rru_1", "type": "rru", "sector": "A"},
      {"id": "cabinet_1", "type": "bbu_cabinet"}
    ],
    "geometry": [
      {"id": "roof_boundary", "type": "polyline", "role": "site_boundary"},
      {"id": "cable_tray_1", "type": "polyline", "role": "cable_tray"}
    ],
    "dimensions": [
      {"id": "ant_1_to_edge", "value": 1200, "unit": "mm", "tolerance_abs": 50},
      {"id": "azimuth_ant_1", "value": 0, "unit": "deg", "tolerance_abs": 1}
    ],
    "connectivity": [
      {"type": "fiber", "source": "cabinet_1", "target": "rru_1"},
      {"type": "rf", "source": "rru_1", "target": "ant_1"},
      {"type": "ground", "source": "rru_1", "target": "ground_bar_1"}
    ],
    "domain_rules": [
      {"id": "no_equipment_overlap", "type": "hard"},
      {"id": "all_active_equipment_grounded", "type": "hard"},
      {"id": "labels_do_not_overlap_symbols", "type": "soft"}
    ]
  },
  "equivalence_policy": "annotation_equivalent",
  "evaluator_config": {
    "parser": "dxf",
    "matcher": "hungarian_geometry_semantic",
    "font_fallback": "standard_cad_font_map",
    "enable_layer_schema_checks": false
  },
  "judgement_scripts": [
    "samples/bs_plan_eval_000123/checks/check_connectivity.py",
    "samples/bs_plan_eval_000123/checks/check_clearance.py"
  ],
  "split": "test",
  "source_license": "internal"
}
```


## 推荐报告维度

报告不要只给一个总分。推荐至少包含：

- 总览：validity rate、主指标均值、pass@threshold、失败样本数。
- 门禁失败：DXF 格式错误、无法打开、单位缺失、比例尺缺失、北向缺失、无有效图元、文字乱码。
- 几何质量：2D Chamfer、2D Hausdorff、边界 IoU、设备 footprint IoU、线缆路径偏差。
- CAD 规范：无 `layer_schema.json` 时报告相对图层/块一致性；有 `layer_schema.json` 时追加图层合规率、块名合规率、线型/颜色/线宽合规率、文字样式合规率。
- 设备符号：天线、RRU、BBU、机柜、抱杆、走线架、接地排、电源箱的 precision、recall、F1。
- 标注质量：设备编号准确率、方位角通过率、尺寸通过率、图例完整率。
- 连接质量：电源、光纤、馈线、接地线、桥架路径的 connectivity F1。
- 领域规则：清距、重叠、接地、连通、禁区穿越、标注遮挡的规则通过率。
- 视觉诊断：由 DXF 自动导出的固定顶视图差异图、失败样本 gallery。
- 分层分析：按站点类型、任务类型、设备类型、线缆类型、样本难度统计。

## 关联

- [[GUI Grounding评估到PDF与CAD生成评估的迁移]]
- [[PDF内容生成评估设计]]

## 参考

- SketchGraphs: A Large-Scale Dataset for Modeling Relational Geometry in Computer-Aided Design: https://arxiv.org/abs/2007.08506
- UniSketch: A Unified Framework for Parametric Sketch Generation and Constraint Prediction: https://ojs.aaai.org/index.php/AAAI/article/view/39525
