---
name: drawio-cloud-architect
description: Generate professional draw.io architecture diagrams using official cloud provider shape libraries (AWS, Azure, GCP, Kubernetes, OpenStack). Use when creating infrastructure diagrams, security architecture visualizations, multi-cloud designs, network topology maps, or any technical diagram requiring official vendor icons. Produces visually appealing, well-labeled XML files compatible with draw.io desktop and web.
---

# Draw.io Cloud Architecture Diagram Generator

Generate professional architecture diagrams as `.drawio` XML files using official cloud provider shapes.

## Core Principles

1. **Always use official shapes** - Never use generic rectangles for cloud services
2. **Label extensively** - Every component, connection, and group needs descriptive labels
3. **Visual hierarchy** - Use groups/containers to show logical boundaries (VPCs, regions, clusters)
4. **Consistent styling** - Match vendor color schemes and icon sizes

## Quick Reference

### Shape Libraries by Provider

| Provider | Shape Prefix | Container Group |
|----------|--------------|-----------------|
| AWS | `mxgraph.aws4.*` | `mxgraph.aws4.group` |
| Azure | `mxgraph.azure.*` | `mxgraph.mscae.enterprise.*` |
| GCP | `mxgraph.gcp2.*` | `mxgraph.gcp2.google_cloud_platform` |
| Kubernetes | `mxgraph.kubernetes.*` | `mxgraph.kubernetes.cluster` |

For detailed shape references, see:
- [references/aws-shapes.md](references/aws-shapes.md) - AWS service icons and groups
- [references/azure-shapes.md](references/azure-shapes.md) - Azure service icons
- [references/kubernetes-shapes.md](references/kubernetes-shapes.md) - K8s components
- [references/styling-guide.md](references/styling-guide.md) - Colors, fonts, connectors

## XML Structure

Every diagram follows this structure:

```xml
<mxfile host="app.diagrams.net" modified="2025-01-01T00:00:00.000Z" agent="Claude" version="24.0.0">
  <diagram id="diagram-1" name="Architecture">
    <mxGraphModel dx="1434" dy="780" grid="1" gridSize="10" guides="1" tooltips="1" 
                  connect="1" arrows="1" fold="1" page="1" pageScale="1" 
                  pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        <!-- Containers/Groups first (background) -->
        <!-- Service icons second -->
        <!-- Connectors last (foreground) -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

## Element Ordering (Critical)

Render order in draw.io is determined by XML order. Place elements in this sequence:

1. **Groups/Containers** - VPCs, regions, availability zones, clusters (background)
2. **Service Icons** - Individual resources within containers
3. **Connectors/Arrows** - Connections between services (foreground)

## Creating Service Icons

### AWS Service Icon Pattern

```xml
<mxCell id="lambda-1" value="ProcessOrders&#xa;Lambda" 
  style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F78E04;gradientDirection=north;fillColor=#D05C17;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.lambda;" 
  vertex="1" parent="1">
  <mxGeometry x="200" y="150" width="60" height="60" as="geometry"/>
</mxCell>
```

Key attributes:
- `value` - Label text (use `&#xa;` for line breaks)
- `resIcon` - Specific AWS service (e.g., `mxgraph.aws4.lambda`)
- `fillColor`/`gradientColor` - AWS category colors
- `verticalLabelPosition=bottom` - Label below icon

### Kubernetes Component Pattern

```xml
<mxCell id="pod-1" value="api-server&#xa;Pod" 
  style="sketch=0;html=1;dashed=0;whitespace=wrap;fillColor=#326CE5;strokeColor=#ffffff;points=[[0.5,0,0],[0.5,1,0]];verticalLabelPosition=bottom;verticalAlign=top;align=center;fontSize=12;shape=mxgraph.kubernetes.icon2;prIcon=pod" 
  vertex="1" parent="1">
  <mxGeometry x="300" y="200" width="50" height="48" as="geometry"/>
</mxCell>
```

## Creating Containers/Groups

### AWS VPC Container

```xml
<mxCell id="vpc-1" value="Production VPC&#xa;10.0.0.0/16" 
  style="points=[[0,0],[0.25,0],[0.5,0],[0.75,0],[1,0],[1,0.25],[1,0.5],[1,0.75],[1,1],[0.75,1],[0.5,1],[0.25,1],[0,1],[0,0.75],[0,0.5],[0,0.25]];outlineConnect=0;gradientColor=none;html=1;whiteSpace=wrap;fontSize=12;fontStyle=0;container=1;pointerEvents=0;collapsible=0;recursiveResize=0;shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_vpc;strokeColor=#8C4FFF;fillColor=none;verticalAlign=top;align=left;spacingLeft=30;fontColor=#8C4FFF;dashed=0;" 
  vertex="1" parent="1">
  <mxGeometry x="50" y="50" width="600" height="400" as="geometry"/>
</mxCell>
```

### AWS Availability Zone

```xml
<mxCell id="az-1" value="us-east-1a" 
  style="fillColor=none;strokeColor=#147EBA;dashed=1;verticalAlign=top;fontStyle=0;fontColor=#147EBA;whiteSpace=wrap;html=1;" 
  vertex="1" parent="vpc-1">
  <mxGeometry x="20" y="40" width="260" height="340" as="geometry"/>
</mxCell>
```

## Creating Connectors

### Basic Arrow

```xml
<mxCell id="conn-1" value="HTTPS" 
  style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#232F3E;strokeWidth=2;fontColor=#232F3E;fontSize=11;" 
  edge="1" parent="1" source="alb-1" target="lambda-1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

### Dashed Arrow (Optional/Async)

```xml
<mxCell id="conn-2" value="async" 
  style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#666666;strokeWidth=2;dashed=1;fontColor=#666666;fontSize=11;" 
  edge="1" parent="1" source="lambda-1" target="sqs-1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

## Labeling Best Practices

1. **Service labels**: Include service name + purpose (e.g., "OrderProcessor\nLambda")
2. **Connection labels**: Protocol or data flow description (e.g., "HTTPS", "Events", "API calls")
3. **Container labels**: Environment + network info (e.g., "Production VPC\n10.0.0.0/16")
4. **Use `&#xa;` for line breaks** in XML value attributes

## Standard Icon Sizes

| Element Type | Width | Height |
|--------------|-------|--------|
| Service icons | 60 | 60 |
| Small icons | 48 | 48 |
| Group icons | 78 | 78 |
| Containers | Variable | Variable |

## Workflow

1. **Identify components** - List all services, groups, and connections
2. **Plan layout** - Sketch logical flow (left-to-right or top-to-bottom)
3. **Consult shape references** - Look up exact shape names for each service
4. **Build XML** - Containers → Services → Connectors
5. **Add labels** - Descriptive names for everything
6. **Review spacing** - Ensure 40-60px gaps between elements

## Output

Save as `.drawio` file. Users can open in:
- draw.io desktop app
- app.diagrams.net (web)
- VS Code with Draw.io extension

For examples of complete diagrams, see [examples/](examples/).
