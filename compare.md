外部主流论文多数评的是 3D 参数化 CAD、CAD 程序或建筑 floorplan 生成；本仓库评的是“历史 DXF vs Agent 生成 DXF”的二维基站工程图内容复现，评价对象不一样。

**最近资料**
- [CADBench, 2026](https://arxiv.org/abs/2605.10873)：面向多模态 CAD 程序生成，覆盖 DeepCAD、Fusion 360、ABC、MCB、Objaverse 等数据源，指标覆盖几何保真、可执行性、程序紧凑性。它的重点是“能不能恢复可编辑 3D CAD 程序”，和本仓库的 DXF 内容复现不同。
- [Text2CAD-Bench, 2026](https://arxiv.org/abs/2605.18430)：面向文本到参数化 CAD，按 L1-L4 划分几何复杂度、复杂拓扑、自由曲面和真实领域。它的 Level 是任务难度分层，本仓库的 Level 是评估对象分层。
- [MUSE, 2026](https://huggingface.co/papers/2605.28579)：指出只看几何相似度不足以捕捉功能性、可制造性、可装配性，并引入 VLM judge + 人工标注验证。这对真实工程设计很重要，但超出本仓库当前“复现参考 DXF 内容”的范围。
- [Human-in-the-Loop 3D model evaluation, 2025](https://arxiv.org/abs/2509.07010)：评估体积准确性、表面对齐、尺寸保真、拓扑复杂度，用于 LLM 生成 3D 模型。它支持“分维度量化”的思路，但指标对象是 3D 形体。
- [Mamba-CAD, AAAI 2025](https://ojs.aaai.org/index.php/AAAI/article/view/32531)：关注长参数化 CAD 序列生成和有效序列长度，适合评模型生成 CAD sequence，不适合直接评 DXF 图纸内容。
- [GSDiff / vector floorplan, 2024](https://arxiv.org/abs/2408.16258)：把 floorplan 表示为结构图，评估几何一致性、结构图、房间语义、约束满足等。它和本仓库最接近，但它评建筑户型生成，不是基站二维工程图。
- [Comprehensive metrics for AI residential floor plans, 2025](https://www.mdpi.com/2075-5309/15/10/1674)：强调房间数量、图结构、房间位置、房间几何和多样性。本质是 floorplan 领域的专用评价。
- [Intelligent Dimension Annotation in Engineering Drawings, 2025](https://www.mdpi.com/2076-3417/15/11/5992)：关注工程图尺寸标注自动生成，用历史案例、KD-tree、ICP 做尺寸信息映射。这和本仓库 Level2/Level3 的标注与对象关系很相关。
- [CAD code generation advances, Emergent Mind, 2026](https://www.emergentmind.com/topics/cad-code-generation)：博客式综述，归纳了 Chamfer、Hausdorff、IoU、拓扑、可执行性、文本一致性、人类/VLM 评价等指标。可作为趋势参考，不能作为本仓库直接指标来源。

**和本仓库差异**
| 方向 | 外部近期工作 | 本仓库体系 |
| --- | --- | --- |
| 评估对象 | 多为 3D CAD、CAD 程序、参数化序列、floorplan | 二维 DXF 工程图 |
| 输入来源 | 文本、图像、mesh、point cloud、多视图渲染 | 历史手绘图、历史 CAD、Agent 生成 CAD |
| 核心指标 | Chamfer、IoU、B-rep 有效性、编译率、程序紧凑性、制造性 | Level0 坐标、Level1 形状、Level2 标注、Level3 标注-对象关系 |
| 语义层 | 多关注文本提示一致性、功能性、制造性、装配性 | 只关注参考 CAD 中已有工程关系是否复现 |
| 是否依赖程序/DSL | 很多工作依赖 CAD code、sequence、STEP/B-rep | 明确不依赖 DSL，只从 DXF 比较 |
| 评价目标 | 衡量模型生成能力或设计可用性 | 衡量生成 CAD 相对人工 CAD 的内容一致性 |

**我的判断**
当前 Level0-Level3 的方向是对的，而且比直接套 3D CAD benchmark 更贴近任务。它有三个优点：

1. 对象正确：DXF 里可直接比较坐标、形状、标注和关系，不需要绕到 CAD program、STEP 或 B-rep。
2. 层级清楚：从全局对齐到局部几何，再到标注，再到标注-对象关系，错误定位比单一 Chamfer/IoU 更可解释。
3. 边界稳：没有把工程规范合规、制造性、装配性这类“设计质量”混进“是否复现参考图”的问题里。
