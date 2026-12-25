# Zan High-Precision 3D Modeling Standard

本规范是 `zan-modeling` 仓库内所有游戏角色、怪物/异兽、英雄武器与装饰道具的强制质量红线，旨在杜绝“管子拼装玩具 / 素模塑料感”，充分利用自建的体素融合、微表面浮雕、表面贴合散布与高转低 PBR 烘焙管线，交付工作室级资产。

## 1. 铁律一：严禁“裸管拼装”（Zero Tube-Kitbash Rule）

- 有机生物（怪物、龙、野兽、人形角色）的主躯干、颈部、头骨、下颌、肩胛、四肢与尾根，**严禁**把多条 `BuildZSphereChain` 或基础几何体简单 `MergeMeshes` 硬拼。
- 必须使用 `SdfVolume`（`SmoothMin` 平滑并集 + `SubtractSphere`/`SubtractEllipsoid`/`SubtractBezierTube` 雕刻眼窝、口腔、鼻孔与肌肉沟壑）或 `VoxelRemesher.FuseParts` 进行无缝体素熔融，确保肌肉起止点平滑过渡。
- 门禁硬指标：`ModelingQualityGate.CheckOrganicCreature` 检查主躯干焊接连通分量，**主连通分量三角面占比必须 `>= 85%`**。

## 2. 铁律二：三层轮廓解剖与工艺分层（3-Layer Craft Architecture）

任何英雄级资产必须同时具备宏观、次级与微表面三层细节：

1. **宏观解剖剪影（Macro Silhouette）**：
   - 有机生物必须具备清晰的胸廓/肋笼起伏、收腰、后腿肌群、S 型颈部张力、带眉骨/吻部/张开下颌的立体头骨、三段弯折四肢与张开爪趾。
   - 硬表面武器/道具必须具备层次分明的倒角、凹槽、镶边与结构紧固件（使用 `HardSurfaceDetailer.InsetBevelPanels` / `CarvePanelSeams` / `ThickenOpenSurface`）。
2. **次级标志结构（Secondary Landmarks）**：
   - 必须以独立材质层叠加：环纹弯角（`AddSegmentedHorn` / `BuildZSphereChain`）、沿脊柱贴合排布的背棘骨刺（`SurfaceDetailTransfer.ScatterAlongCurveOnSurface`）、多指展开的翼骨与扇贝加厚翼膜（`HardSurfaceDetailer.ThickenOpenSurface`）、镶嵌宝石、铆钉、绳编包边（`OrganicStructureBuilder.BuildBraidedRope`）。
3. **微表面肌理与高转低 PBR 烘焙（Micro-Surface & High-to-Low Baking）**：
   - 高模必须通过 `SdfVolume.SetCarvedRelief` / `SetOrganicRelief`、`SurfaceReliefSculptor.ApplyTriplanarAlphaRelief` 或 `SculptBrushEngine.DamStandardCrease` 注入真实鳞甲、锻打锤纹、肌肉褶皱。
   - 必须走 `GameAssetPipeline.BuildFromHighPoly` 完成 QEM 减面 LOD0 + `ShrinkwrapProject` 轮廓回投 + `UvUnwrapper.AutoUnwrap` + **512x512 切线空间法线 / AO / 曲率烘焙** + `SmartMaterialComposer` CC0 材质微粗糙合成。

## 3. 铁律三：程序化门禁必过（Mandatory Programmatic Gate）

在单元测试或演示脚本中，必须调用 `ModelingQualityGate` 验证：

```zan
ModelingQualityReport r = ModelingQualityGate.CheckOrganicCreature(
    "EmberWyvern",
    dragon.Parts[0],
    dragon.PartTextures[0],
    dragon.Parts.Count,
    dragon.Sockets.Count,
    1800,   // minTriangles
    0.85f,  // minDominantComponentRatio (catches tube-kitbash)
    0.18f,  // minUvCoverage
    true);  // requireBakedPbrMaps
if (!r.Passed) { throw new Exception(r.Summary()); }
```

## 4. 铁律四：单主体双视角暗棚特写肉眼验收（Mandatory Visual Audit）

- 禁止只在远景多物体合照里验收生物或英雄角色！
- 每次完成或重构角色/怪物/英雄道具，必须渲染至少一张 **`1600x760` 单主体双视角暗棚特写**（左：3/4 英雄视角；右：侧面轮廓/细节特写，开启 `DarkStudioBackdrop = true`、`CastShadows = true`、`ContactShadow = true`）。
- 必须打开渲染图逐项肉眼审片：轮廓张力、关节衔接、材质质感、法线细节、光影立体感；不满意就立即迭代，绝不向用户交付塑料感素模。

## 5. 铁律五：工程卫生（Zero Warnings & Zero ARC Leaks）

- 每 `.zan` 文件严格仅含一个顶层 `public` 类型。
- 全量代码必须以 `--check-leaks -O2` 编译零警告，并以 `ZAN_RT_HARD=1` 运行零 ARC 泄漏。
