# Example: AWS Multi-Account CloudTrail Security Architecture

This example demonstrates a CloudTrail logging architecture for a multi-account AWS Organization.

## Complete XML

Save this as `cloudtrail-architecture.drawio`:

```xml
<mxfile host="app.diagrams.net" modified="2025-01-16T00:00:00.000Z" agent="Claude" version="24.0.0">
  <diagram id="cloudtrail-arch" name="CloudTrail Security Architecture">
    <mxGraphModel dx="1434" dy="780" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        
        <!-- AWS Organization Container -->
        <mxCell id="org-1" value="AWS Organization" 
          style="points=[[0,0],[0.25,0],[0.5,0],[0.75,0],[1,0],[1,0.25],[1,0.5],[1,0.75],[1,1],[0.75,1],[0.5,1],[0.25,1],[0,1],[0,0.75],[0,0.5],[0,0.25]];outlineConnect=0;gradientColor=none;html=1;whiteSpace=wrap;fontSize=14;fontStyle=1;container=1;pointerEvents=0;collapsible=0;recursiveResize=0;shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_aws_cloud_alt;strokeColor=#232F3E;fillColor=none;verticalAlign=top;align=left;spacingLeft=30;fontColor=#232F3E;dashed=0;" 
          vertex="1" parent="1">
          <mxGeometry x="40" y="40" width="1080" height="500" as="geometry"/>
        </mxCell>
        
        <!-- Management Account -->
        <mxCell id="mgmt-acct" value="Management Account" 
          style="points=[[0,0],[0.25,0],[0.5,0],[0.75,0],[1,0],[1,0.25],[1,0.5],[1,0.75],[1,1],[0.75,1],[0.5,1],[0.25,1],[0,1],[0,0.75],[0,0.5],[0,0.25]];outlineConnect=0;gradientColor=none;html=1;whiteSpace=wrap;fontSize=12;fontStyle=0;container=1;pointerEvents=0;collapsible=0;recursiveResize=0;shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_account;strokeColor=#232F3E;fillColor=none;verticalAlign=top;align=left;spacingLeft=30;fontColor=#232F3E;dashed=0;" 
          vertex="1" parent="org-1">
          <mxGeometry x="20" y="50" width="300" height="160" as="geometry"/>
        </mxCell>
        
        <!-- Control Tower -->
        <mxCell id="ct-1" value="Control Tower" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F34482;gradientDirection=north;fillColor=#BC1356;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.control_tower;" 
          vertex="1" parent="mgmt-acct">
          <mxGeometry x="30" y="50" width="60" height="60" as="geometry"/>
        </mxCell>
        
        <!-- Organizations -->
        <mxCell id="orgs-1" value="Organizations" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F34482;gradientDirection=north;fillColor=#BC1356;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.organizations;" 
          vertex="1" parent="mgmt-acct">
          <mxGeometry x="120" y="50" width="60" height="60" as="geometry"/>
        </mxCell>
        
        <!-- CloudTrail Org Trail -->
        <mxCell id="trail-1" value="Org Trail" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#FF6B9A;gradientDirection=north;fillColor=#DD344C;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.cloudtrail;" 
          vertex="1" parent="mgmt-acct">
          <mxGeometry x="210" y="50" width="60" height="60" as="geometry"/>
        </mxCell>
        
        <!-- Log Archive Account -->
        <mxCell id="log-acct" value="Log Archive Account" 
          style="points=[[0,0],[0.25,0],[0.5,0],[0.75,0],[1,0],[1,0.25],[1,0.5],[1,0.75],[1,1],[0.75,1],[0.5,1],[0.25,1],[0,1],[0,0.75],[0,0.5],[0,0.25]];outlineConnect=0;gradientColor=none;html=1;whiteSpace=wrap;fontSize=12;fontStyle=0;container=1;pointerEvents=0;collapsible=0;recursiveResize=0;shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_account;strokeColor=#232F3E;fillColor=none;verticalAlign=top;align=left;spacingLeft=30;fontColor=#232F3E;dashed=0;" 
          vertex="1" parent="org-1">
          <mxGeometry x="380" y="50" width="300" height="160" as="geometry"/>
        </mxCell>
        
        <!-- S3 CloudTrail Bucket -->
        <mxCell id="s3-trail" value="CloudTrail Logs" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#60A337;gradientDirection=north;fillColor=#277116;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.s3;" 
          vertex="1" parent="log-acct">
          <mxGeometry x="30" y="50" width="60" height="60" as="geometry"/>
        </mxCell>
        
        <!-- CloudWatch Logs -->
        <mxCell id="cwl-1" value="CloudWatch" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F34482;gradientDirection=north;fillColor=#BC1356;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.cloudwatch;" 
          vertex="1" parent="log-acct">
          <mxGeometry x="120" y="50" width="60" height="60" as="geometry"/>
        </mxCell>
        
        <!-- Athena -->
        <mxCell id="athena-1" value="Athena" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#C49CF1;gradientDirection=north;fillColor=#8C4FFF;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.athena;" 
          vertex="1" parent="log-acct">
          <mxGeometry x="210" y="50" width="60" height="60" as="geometry"/>
        </mxCell>
        
        <!-- Audit Account -->
        <mxCell id="audit-acct" value="Audit Account" 
          style="points=[[0,0],[0.25,0],[0.5,0],[0.75,0],[1,0],[1,0.25],[1,0.5],[1,0.75],[1,1],[0.75,1],[0.5,1],[0.25,1],[0,1],[0,0.75],[0,0.5],[0,0.25]];outlineConnect=0;gradientColor=none;html=1;whiteSpace=wrap;fontSize=12;fontStyle=0;container=1;pointerEvents=0;collapsible=0;recursiveResize=0;shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_account;strokeColor=#232F3E;fillColor=none;verticalAlign=top;align=left;spacingLeft=30;fontColor=#232F3E;dashed=0;" 
          vertex="1" parent="org-1">
          <mxGeometry x="740" y="50" width="300" height="160" as="geometry"/>
        </mxCell>
        
        <!-- Security Hub -->
        <mxCell id="sechub-1" value="Security Hub" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#FF6B9A;gradientDirection=north;fillColor=#DD344C;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.security_hub;" 
          vertex="1" parent="audit-acct">
          <mxGeometry x="30" y="50" width="60" height="60" as="geometry"/>
        </mxCell>
        
        <!-- GuardDuty -->
        <mxCell id="gd-1" value="GuardDuty" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#FF6B9A;gradientDirection=north;fillColor=#DD344C;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.guardduty;" 
          vertex="1" parent="audit-acct">
          <mxGeometry x="120" y="50" width="60" height="60" as="geometry"/>
        </mxCell>
        
        <!-- EventBridge -->
        <mxCell id="eb-1" value="EventBridge" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F34482;gradientDirection=north;fillColor=#BC1356;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.eventbridge;" 
          vertex="1" parent="audit-acct">
          <mxGeometry x="210" y="50" width="60" height="60" as="geometry"/>
        </mxCell>
        
        <!-- Workload Accounts Section -->
        <mxCell id="wl-section" value="Workload Accounts (191)" 
          style="fillColor=none;strokeColor=#147EBA;dashed=1;verticalAlign=top;fontStyle=1;fontColor=#147EBA;whiteSpace=wrap;html=1;" 
          vertex="1" parent="org-1">
          <mxGeometry x="20" y="260" width="520" height="180" as="geometry"/>
        </mxCell>
        
        <!-- Sample workload services -->
        <mxCell id="ec2-1" value="EC2" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F78E04;gradientDirection=north;fillColor=#D05C17;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=11;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.ec2;" 
          vertex="1" parent="org-1">
          <mxGeometry x="50" y="320" width="50" height="50" as="geometry"/>
        </mxCell>
        
        <mxCell id="lambda-1" value="Lambda" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F78E04;gradientDirection=north;fillColor=#D05C17;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=11;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.lambda;" 
          vertex="1" parent="org-1">
          <mxGeometry x="130" y="320" width="50" height="50" as="geometry"/>
        </mxCell>
        
        <mxCell id="eks-1" value="EKS" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F78E04;gradientDirection=north;fillColor=#D05C17;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=11;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.eks;" 
          vertex="1" parent="org-1">
          <mxGeometry x="210" y="320" width="50" height="50" as="geometry"/>
        </mxCell>
        
        <mxCell id="rds-1" value="RDS" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#5294CF;gradientDirection=north;fillColor=#2E73B8;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=11;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.rds;" 
          vertex="1" parent="org-1">
          <mxGeometry x="290" y="320" width="50" height="50" as="geometry"/>
        </mxCell>
        
        <mxCell id="s3-wl" value="S3" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#60A337;gradientDirection=north;fillColor=#277116;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=11;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.s3;" 
          vertex="1" parent="org-1">
          <mxGeometry x="370" y="320" width="50" height="50" as="geometry"/>
        </mxCell>
        
        <mxCell id="more-label" value="+ more..." 
          style="text;html=1;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;whiteSpace=wrap;rounded=0;fontSize=12;fontColor=#666666;fontStyle=2;" 
          vertex="1" parent="org-1">
          <mxGeometry x="440" y="330" width="70" height="30" as="geometry"/>
        </mxCell>
        
        <!-- External SIEM -->
        <mxCell id="siem-1" value="Splunk / SIEM" 
          style="rounded=1;whiteSpace=wrap;html=1;strokeColor=#7D8998;strokeWidth=2;fillColor=#F5F5F5;fontColor=#232F3E;verticalAlign=middle;align=center;fontSize=12;" 
          vertex="1" parent="org-1">
          <mxGeometry x="600" y="320" width="100" height="50" as="geometry"/>
        </mxCell>
        
        <!-- SNS -->
        <mxCell id="sns-1" value="SNS Alerts" 
          style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=#F34482;gradientDirection=north;fillColor=#BC1356;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=11;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.sns;" 
          vertex="1" parent="org-1">
          <mxGeometry x="760" y="310" width="50" height="50" as="geometry"/>
        </mxCell>
        
        <!-- CONNECTORS -->
        
        <!-- Trail to S3 -->
        <mxCell id="conn-1" value="Logs" 
          style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#277116;strokeWidth=2;fontColor=#277116;fontSize=11;" 
          edge="1" parent="org-1" source="trail-1" target="s3-trail">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- S3 to CloudWatch -->
        <mxCell id="conn-2" value="Stream" 
          style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#232F3E;strokeWidth=2;fontColor=#232F3E;fontSize=11;" 
          edge="1" parent="org-1" source="s3-trail" target="cwl-1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- S3 to Athena -->
        <mxCell id="conn-3" value="Query" 
          style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#8C4FFF;strokeWidth=2;dashed=1;fontColor=#8C4FFF;fontSize=11;" 
          edge="1" parent="org-1" source="s3-trail" target="athena-1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- CloudWatch to EventBridge -->
        <mxCell id="conn-4" value="Metric Filters" 
          style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#BC1356;strokeWidth=2;fontColor=#BC1356;fontSize=11;" 
          edge="1" parent="org-1" source="cwl-1" target="eb-1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- GuardDuty to Security Hub -->
        <mxCell id="conn-5" value="Findings" 
          style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#DD344C;strokeWidth=2;fontColor=#DD344C;fontSize=11;entryX=0.5;entryY=1;entryDx=0;entryDy=0;entryPerimeter=0;exitX=0;exitY=0.5;exitDx=0;exitDy=0;exitPerimeter=0;" 
          edge="1" parent="org-1" source="gd-1" target="sechub-1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- Security Hub to EventBridge -->
        <mxCell id="conn-6" value="Events" 
          style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#DD344C;strokeWidth=2;fontColor=#DD344C;fontSize=11;" 
          edge="1" parent="org-1" source="sechub-1" target="eb-1">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="800" y="160"/>
              <mxPoint x="800" y="100"/>
              <mxPoint x="960" y="100"/>
            </Array>
          </mxGeometry>
        </mxCell>
        
        <!-- EventBridge to SNS -->
        <mxCell id="conn-7" value="Alert" 
          style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#BC1356;strokeWidth=2;fontColor=#BC1356;fontSize=11;" 
          edge="1" parent="org-1" source="eb-1" target="sns-1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- EventBridge to SIEM -->
        <mxCell id="conn-8" value="Forward" 
          style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#7D8998;strokeWidth=2;dashed=1;fontColor=#7D8998;fontSize=11;" 
          edge="1" parent="org-1" source="eb-1" target="siem-1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- Workloads to Trail -->
        <mxCell id="conn-9" value="API Calls" 
          style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#666666;strokeWidth=1;dashed=1;fontColor=#666666;fontSize=10;" 
          edge="1" parent="org-1" source="wl-section" target="trail-1">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="280" y="240"/>
              <mxPoint x="260" y="240"/>
            </Array>
          </mxGeometry>
        </mxCell>
        
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

## Key Components

| Component | Account | Purpose |
|-----------|---------|---------|
| Organization Trail | Management | Captures API calls from all accounts |
| S3 Bucket | Log Archive | Centralized, immutable log storage |
| CloudWatch Logs | Log Archive | Real-time log streaming for alerting |
| Athena | Log Archive | Ad-hoc investigation queries |
| Security Hub | Audit | Aggregated security findings |
| GuardDuty | Audit | Threat detection |
| EventBridge | Audit | Alert routing and automation |

## Data Flow

1. **Collection**: All workload accounts generate CloudTrail events via Organization Trail
2. **Storage**: Logs delivered to centralized S3 bucket in Log Archive account
3. **Streaming**: CloudWatch Logs receives real-time copy for alerting
4. **Investigation**: Athena queries S3 directly for forensic analysis
5. **Alerting**: EventBridge rules trigger on patterns → SNS notifications
6. **Integration**: Optional forwarding to external SIEM
