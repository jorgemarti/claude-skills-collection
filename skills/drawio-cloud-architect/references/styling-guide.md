# Styling Guide

Comprehensive styling reference for professional draw.io diagrams.

## Table of Contents
- [Color Palettes](#color-palettes)
- [Typography](#typography)
- [Connector Styles](#connector-styles)
- [Container Styles](#container-styles)
- [Status Indicators](#status-indicators)

## Color Palettes

### AWS Category Colors

| Category | Fill | Gradient | Stroke | Font |
|----------|------|----------|--------|------|
| Compute | #D05C17 | #F78E04 | #ffffff | #232F3E |
| Storage | #277116 | #60A337 | #ffffff | #232F3E |
| Database | #2E73B8 | #5294CF | #ffffff | #232F3E |
| Security | #DD344C | #FF6B9A | #ffffff | #232F3E |
| Networking | #8C4FFF | #C49CF1 | #ffffff | #232F3E |
| Management | #BC1356 | #F34482 | #ffffff | #232F3E |

### Azure Colors

| Category | Color | Hex |
|----------|-------|-----|
| Primary Blue | Azure Blue | #0078D4 |
| Compute | Orange | #F25022 |
| Storage | Green | #7FBA00 |
| Security | Red | #D13438 |
| Networking | Light Blue | #00BCF2 |

### Kubernetes Colors

| Element | Color | Hex |
|---------|-------|-----|
| Primary | Kubernetes Blue | #326CE5 |
| Background | Light Blue | #E8F0FE |
| Text | Dark Gray | #232F3E |
| White (icons) | White | #ffffff |

### GCP Colors

| Category | Color | Hex |
|----------|-------|-----|
| Compute | Blue | #4285F4 |
| Storage | Blue | #4285F4 |
| Big Data | Red | #EA4335 |
| Networking | Purple | #9334E6 |
| AI/ML | Green | #34A853 |

### Neutral/Generic Colors

| Use | Color | Hex |
|-----|-------|-----|
| On-premises | Gray | #7D8998 |
| External/Internet | Orange | #FF9900 |
| User/Client | Blue | #3B8BEB |
| Generic background | Light Gray | #F5F5F5 |
| Borders | Medium Gray | #CCCCCC |

## Typography

### Font Settings

```
fontFamily=Helvetica;
fontSize=12;
fontColor=#232F3E;
```

### Label Sizes

| Element | Font Size | Style |
|---------|-----------|-------|
| Diagram title | 18px | Bold |
| Group/Container | 14px | Bold |
| Service icon | 12px | Regular |
| Connector label | 11px | Regular |
| Annotation | 10px | Italic |

### Line Breaks in Labels

Use `&#xa;` for line breaks in XML:

```xml
value="Primary Name&#xa;Secondary Info"
```

Example:
```xml
value="api-gateway&#xa;REST API"
```

## Connector Styles

### Standard Arrow (Synchronous)

```xml
style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#232F3E;strokeWidth=2;fontColor=#232F3E;fontSize=11;"
```

### Dashed Arrow (Asynchronous/Optional)

```xml
style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#666666;strokeWidth=2;dashed=1;fontColor=#666666;fontSize=11;"
```

### Bidirectional Arrow

```xml
style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#232F3E;strokeWidth=2;startArrow=classic;endArrow=classic;fontColor=#232F3E;fontSize=11;"
```

### No Arrow (Association)

```xml
style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#999999;strokeWidth=1;endArrow=none;fontColor=#666666;fontSize=11;"
```

### Curved Connector

```xml
style="edgeStyle=entityRelationEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#232F3E;strokeWidth=2;curved=1;fontColor=#232F3E;fontSize=11;"
```

### Security/Encrypted Connection (Green)

```xml
style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#277116;strokeWidth=2;fontColor=#277116;fontSize=11;"
```

### Warning/Insecure Connection (Red)

```xml
style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#DD344C;strokeWidth=2;fontColor=#DD344C;fontSize=11;"
```

### Complete Connector Example

```xml
<mxCell id="conn-1" value="HTTPS/443" 
  style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#232F3E;strokeWidth=2;fontColor=#232F3E;fontSize=11;" 
  edge="1" parent="1" source="source-id" target="target-id">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

## Container Styles

### Solid Border (Primary Groups)

```xml
style="rounded=0;whiteSpace=wrap;html=1;dashed=0;strokeColor=#COLOR;strokeWidth=2;fillColor=none;fontColor=#COLOR;verticalAlign=top;align=left;spacingLeft=10;fontSize=12;"
```

### Dashed Border (Logical Groups)

```xml
style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 4;strokeColor=#COLOR;fillColor=none;fontColor=#COLOR;verticalAlign=top;align=left;spacingLeft=10;fontSize=12;"
```

### Filled Background (Highlighted)

```xml
style="rounded=0;whiteSpace=wrap;html=1;dashed=0;strokeColor=#COLOR;fillColor=#LIGHT_COLOR;fontColor=#COLOR;verticalAlign=top;align=left;spacingLeft=10;fontSize=12;"
```

### Rounded Container

```xml
style="rounded=1;whiteSpace=wrap;html=1;dashed=0;strokeColor=#COLOR;fillColor=none;fontColor=#COLOR;verticalAlign=top;align=left;spacingLeft=10;fontSize=12;arcSize=10;"
```

## Status Indicators

### Traffic Light Colors

| Status | Color | Hex |
|--------|-------|-----|
| Success/Healthy | Green | #277116 |
| Warning/Degraded | Orange | #FF9900 |
| Error/Unhealthy | Red | #DD344C |
| Unknown/Pending | Gray | #7D8998 |
| Info | Blue | #2E73B8 |

### Badge/Overlay Pattern

For adding status badges to icons:

```xml
<!-- Status badge overlay -->
<mxCell id="badge-1" value="✓" 
  style="ellipse;whiteSpace=wrap;html=1;aspect=fixed;fillColor=#277116;strokeColor=none;fontColor=#ffffff;fontSize=10;fontStyle=1;" 
  vertex="1" parent="1">
  <mxGeometry x="ICON_X+40" y="ICON_Y-5" width="20" height="20" as="geometry"/>
</mxCell>
```

### Security Compliance Indicators

| Status | Symbol | Color |
|--------|--------|-------|
| Compliant | ✓ | Green #277116 |
| Non-compliant | ✗ | Red #DD344C |
| Warning | ⚠ | Orange #FF9900 |
| Encrypted | 🔒 | Green #277116 |
| Unencrypted | 🔓 | Red #DD344C |

## Layout Guidelines

### Spacing

| Element | Recommended Gap |
|---------|-----------------|
| Between icons | 40-60px |
| Icon to container edge | 20-30px |
| Container padding | 20px |
| Between containers | 30-50px |

### Standard Icon Sizes

| Type | Width | Height |
|------|-------|--------|
| Service icons | 60px | 60px |
| Small icons | 48px | 48px |
| Group icons | 78px | 78px |
| K8s icons | 50px | 48px |

### Flow Direction

- **Left to Right**: User → Application → Database
- **Top to Bottom**: Internet → Load Balancer → Servers
- **Outside to Inside**: External → DMZ → Internal

## Data Flow Conventions

### Arrow Labels

| Flow Type | Label Examples |
|-----------|----------------|
| HTTP/HTTPS | "HTTPS/443", "REST API", "GET /api" |
| Database | "SQL", "Query", "Read/Write" |
| Messaging | "Events", "Messages", "Pub/Sub" |
| Authentication | "OAuth", "SAML", "JWT" |
| Logging | "Logs", "Metrics", "Traces" |

### Protocol Colors

| Protocol | Color | Use |
|----------|-------|-----|
| HTTPS | Green | Encrypted web traffic |
| HTTP | Orange | Unencrypted (warning) |
| Internal | Gray | VPC/cluster internal |
| External | Blue | Public internet |
