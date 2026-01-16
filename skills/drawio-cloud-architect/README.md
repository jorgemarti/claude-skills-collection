# drawio-cloud-architect

Generate professional draw.io architecture diagrams using official cloud provider shape libraries.

## Features

- **Official Shapes**: AWS, Azure, GCP, Kubernetes icons (not generic rectangles)
- **Extensive Labeling**: Every component, connection, and group gets descriptive labels
- **Visual Hierarchy**: Proper use of groups/containers for VPCs, regions, clusters
- **Vendor Colors**: Correct color schemes matching each cloud provider's style guide

## Supported Providers

| Provider | Shape Library | Coverage |
|----------|---------------|----------|
| AWS | `mxgraph.aws4.*` | 70+ services including Security Hub, CloudTrail, EKS, Control Tower |
| Azure | `mxgraph.azure.*` | Compute, networking, security, databases |
| Kubernetes | `mxgraph.kubernetes.*` | Workloads, services, RBAC, infrastructure |
| GCP | `mxgraph.gcp2.*` | Core services |

## Usage Examples

Once installed, Claude will automatically use this skill when you ask for architecture diagrams:

```
Create an AWS architecture diagram showing our CloudTrail setup 
with centralized logging across multiple accounts

Draw a Kubernetes security architecture showing RBAC and network policies

Generate an Azure hub-spoke network diagram with Sentinel integration
```

## Files

```
drawio-cloud-architect/
├── SKILL.md                              # Core instructions
├── references/
│   ├── aws-shapes.md                     # AWS service icons & groups
│   ├── azure-shapes.md                   # Azure service icons
│   ├── kubernetes-shapes.md              # K8s components
│   └── styling-guide.md                  # Colors, fonts, connectors
└── examples/
    └── aws-cloudtrail-architecture.md    # Complete working example
```

## Output

Generates `.drawio` XML files that can be opened in:
- draw.io desktop app
- [app.diagrams.net](https://app.diagrams.net) (web)
- VS Code with Draw.io Integration extension

## Example Output

The skill generates XML like this:

```xml
<mxCell id="lambda-1" value="ProcessOrders&#xa;Lambda" 
  style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F78E04;
         gradientDirection=north;fillColor=#D05C17;strokeColor=#ffffff;
         verticalLabelPosition=bottom;verticalAlign=top;align=center;
         html=1;fontSize=12;aspect=fixed;shape=mxgraph.aws4.resourceIcon;
         resIcon=mxgraph.aws4.lambda;" 
  vertex="1" parent="1">
  <mxGeometry x="200" y="150" width="60" height="60" as="geometry"/>
</mxCell>
```

## Related

- [draw.io AWS Shapes Documentation](https://www.drawio.com/blog/aws-diagrams)
- [draw.io Shape Libraries](https://www.drawio.com/blog/shape-libraries)
