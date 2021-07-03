IFC4 IMPLEMENTATION STATUS

|IFC REPRESENTATION TYPE|SUPPORT|
|-----------------------|:-----:|
|` IfcRepresentationItem`|YES|
|`-- IfcGeometricRepresentationItem`|PARTIAL|
|`---- IfcAnnotationFillArea`|NO|
|`---- IfcBooleanResult`|YES|
|`---- IfcBoundingBox`|NO|
|`---- IfcCartesianPointList`|YES|
|`------ IfcCartesianPointList2D`|YES|
|`------ IfcCartesianPointList3D`|YES|
|`---- IfcCartesianTransformationOperator`|PARTIAL|
|`------ IfcCartesianTransformationOperator2D`|YES|
|`-------- IfcCartesianTransformationOperator2DnonUniform`|NO|
|`------ IfcCartesianTransformationOperator3D`|NO|
|`-------- IfcCartesianTransformationOperator3DnonUniform`|NO|
|`------ IfcReparametrisedCompositeCurveSegment`|NO|
|`---- IfcCsgPrimitive3D`|NO|
|`------ IfcBlock`|NO|
|`------ IfcRectangularPyramid`|NO|
|`------ IfcRightCircularCone`|NO|
|`------ IfcRightCircularCylinder`|NO|
|`------ IfcSphere`|NO|
|`---- IfcCurve`|PARTIAL|
|`------ IfcBoundedCurve`|PARTIAL|
|`-------- IfcBSplineCurve`|NO|
|`---------- IfcBSplineCurveWithKnots`|NO|
|`------------ IfcRationalBSplineCurveWithKnots`|NO|
|`-------- IfcCompositeCurve`|YES|
|`---------- IfcCompositeCurveOnSurface`|NO|
|`------------ IfcBoundaryCurve`|NO|
|`-------------- IfcOuterBoundaryCurve`|NO|
|`-------- IfcIndexedPolyCurve`|YES|
|`-------- IfcPolyline`|YES|
|`-------- IfcTrimmedCurve`|YES|
|`------ IfcConic`|YES|
|`-------- IfcCircle`|YES|
|`-------- IfcEllipse`|IN PROGRESS|
|`------ IfcLine`|NO|
|`------ IfcOffsetCurve2D`|NO|
|`------ IfcOffsetCurve3D`|NO|
|`------ IfcPcurve`|NO|
|`------ IfcSurfaceCurve`|NO|
|`-------- IfcIntersectionCurve`|NO|
|`-------- IfcSeamCurve`|NO|
|`---- IfcDirection`|YES|
|`---- IfcFaceBasedSurfaceModel`|YES|
|`---- IfcFillAreaStyleHatching`|NO|
|`---- IfcFillAreaStyleTiles`|NO|
|`---- IfcGeometricSet`|NO|
|`------ IfcGeometricCurveSet`|NO|
|`---- IfcHalfSpaceSolid`|YES|
|`------ IfcBoxedHalfSpace`|NO|
|`------ IfcPolygonalBoundedHalfSpace`|YES|
|`---- IfcLightSource`|NO|
|`------ IfcLightSourceAmbient`|NO|
|`------ IfcLightSourceDirectional`|NO|
|`------ IfcLightSourceGoniometric`|NO|
|`------ IfcLightSourcePositional`|NO|
|`-------- IfcLightSourceSpot`|NO|
|`---- IfcPlacement`|YES|
|`------ IfcAxis1Placement`|YES|
|`------ IfcAxis2Placement2D`|YES|
|`------ IfcAxis2Placement3D`|YES|
|`---- IfcPlanarExtent`|NO|
|`------ IfcPlanarBox`|NO|
|`---- IfcPoint`|YES|
|`------ IfcCartesianPoint`|YES|
|`------ IfcPointOnCurve`|NO|
|`------ IfcPointOnSurface`|NO|
|`---- IfcSectionedSpine`|NO|
|`---- IfcShellBasedSurfaceModel`|YES|
|`---- IfcSolidModel`|PARTIAL|
|`------ IfcCsgSolid`|NO|
|`------ IfcManifoldSolidBrep`|YES|
|`-------- IfcAdvancedBrep`|IN PROGRESS|
|`---------- IfcAdvancedBrepWithVoids`|NO|
|`-------- IfcFacetedBrep`|YES|
|`---------- IfcFacetedBrepWithVoids`|NO|
|`------ IfcSweptAreaSolid`|YES|
|`-------- IfcExtrudedAreaSolid`|YES|
|`---------- IfcExtrudedAreaSolidTapered`|NO|
|`-------- IfcFixedReferenceSweptAreaSolid`|NO|
|`-------- IfcRevolvedAreaSolid`|IN PROGRESS|
|`---------- IfcRevolvedAreaSolidTapered`|NO|
|`-------- IfcSurfaceCurveSweptAreaSolid`|IN PROGRESS|
|`------ IfcSweptDiskSolid`|IN PROGRESS|
|`-------- IfcSweptDiskSolidPolygonal`|NO|
|`---- IfcSurface`|NO|
|`------ IfcBoundedSurface`|NO|
|`-------- IfcBSplineSurface`|NO|
|`---------- IfcBSplineSurfaceWithKnots`|NO|
|`------------ IfcRationalBSplineSurfaceWithKnots`|NO|
|`-------- IfcCurveBoundedPlane`|NO|
|`-------- IfcCurveBoundedSurface`|NO|
|`-------- IfcRectangularTrimmedSurface`|NO|
|`------ IfcElementarySurface`|NO|
|`-------- IfcCylindricalSurface`|NO|
|`-------- IfcPlane`|YES|
|`-------- IfcSphericalSurface`|NO|
|`-------- IfcToroidalSurface`|NO|
|`------ IfcSweptSurface`|NO|
|`-------- IfcSurfaceOfLinearExtrusion`|NO|
|`-------- IfcSurfaceOfRevolution`|NO|
|`---- IfcTessellatedItem`|PARTIAL|
|`------ IfcIndexedPolygonalFace`|NO|
|`-------- IfcIndexedPolygonalFaceWithVoids`|NO|
|`------ IfcTessellatedFaceSet`|YES|
|`-------- IfcPolygonalFaceSet`|YES|
|`-------- IfcTriangulatedFaceSet`|YES|
|`---- IfcTextLiteral`|NO|
|`------ IfcTextLiteralWithExtent`|NO|
|`---- IfcVector`|NO|
|`-- IfcMappedItem`|YES|
|`-- IfcStyledItem`|YES|
|`-- IfcTopologicalRepresentationItem`|PARTIAL|
|`---- IfcConnectedFaceSet`|YES|
|`------ IfcClosedShell`|YES|
|`------ IfcOpenShell`|YES|
|`---- IfcEdge`|YES|
|`------ IfcEdgeCurve`|NO|
|`------ IfcOrientedEdge`|YES|
|`------ IfcSubedge`|NO|
|`---- IfcFace`|PARTIAL|
|`------ IfcFaceSurface`|NO|
|`-------- IfcAdvancedFace`|NO|
|`---- IfcFaceBound`|YES|
|`------ IfcFaceOuterBound`|YES|
|`---- IfcLoop`|YES|
|`------ IfcEdgeLoop`|YES|
|`------ IfcPolyLoop`|YES|
|`------ IfcVertexLoop`|YES|
|`---- IfcPath`|NO|
|`---- IfcVertex`|YES|
|`------ IfcVertexPoint`|YES|


|IFC PROFILE TYPE|SUPPORT|
|-----------------------|:-----:|
|`IfcProfileDef`|YES|
|`--IfcArbitraryClosedProfileDef`|YES|
|`----IfcArbitraryProfileDefWithVoids`|YES|
|`--IfcArbitraryOpenProfileDef`|NO|
|`----IfcCenterLineProfileDef`|NO|
|`--IfcCompositeProfileDef`|NO|
|`--IfcDerivedProfileDef`|NO|
|`----IfcMirroredProfileDef`|NO|
|`--IfcParameterizedProfileDef`|YES|
|`----IfcAsymmetricIShapeProfileDef`|NO|
|`----IfcCircleProfileDef`|YES|
|`------IfcCircleHollowProfileDef`|YES|
|`----IfcCShapeProfileDef`|NO|
|`----IfcEllipseProfileDef`|NO|
|`----IfcIShapeProfileDef`|YES|
|`----IfcLShapeProfileDef`|YES|
|`----IfcRectangleProfileDef`|YES|
|`------IfcRectangleHollowProfileDef`|NO|
|`------IfcRoundedRectangleProfileDef`|NO|
|`----IfcTrapeziumProfileDef`|NO|
|`----IfcTShapeProfileDef`|YES|
|`----IfcUShapeProfileDef`|NO|
|`----IfcZShapeProfileDef`|NO|


