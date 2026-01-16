# AWS Shape Reference

Complete reference for AWS shapes in draw.io using the `mxgraph.aws4.*` library.

## Table of Contents
- [Service Icons (resIcon)](#service-icons-resicon)
- [Group Containers (grIcon)](#group-containers-gricon)
- [Category Colors](#category-colors)
- [Complete Service Icon Template](#complete-service-icon-template)

## Service Icons (resIcon)

Use with `shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.<service>`

### Security, Identity & Compliance
| Service | resIcon Value | Fill Color | Gradient |
|---------|---------------|------------|----------|
| IAM | `iam` | #DD344C | #FF6B9A |
| IAM Identity Center | `iam_identity_center` | #DD344C | #FF6B9A |
| Cognito | `cognito` | #DD344C | #FF6B9A |
| Secrets Manager | `secrets_manager` | #DD344C | #FF6B9A |
| KMS | `key_management_service` | #DD344C | #FF6B9A |
| WAF | `waf` | #DD344C | #FF6B9A |
| Shield | `shield` | #DD344C | #FF6B9A |
| GuardDuty | `guardduty` | #DD344C | #FF6B9A |
| Security Hub | `security_hub` | #DD344C | #FF6B9A |
| Inspector | `inspector` | #DD344C | #FF6B9A |
| Macie | `macie` | #DD344C | #FF6B9A |
| Detective | `detective` | #DD344C | #FF6B9A |
| CloudTrail | `cloudtrail` | #DD344C | #FF6B9A |
| Config | `config` | #DD344C | #FF6B9A |
| Certificate Manager | `certificate_manager` | #DD344C | #FF6B9A |
| Firewall Manager | `firewall_manager` | #DD344C | #FF6B9A |
| Network Firewall | `network_firewall` | #DD344C | #FF6B9A |
| Resource Access Manager | `resource_access_manager` | #DD344C | #FF6B9A |

### Compute
| Service | resIcon Value | Fill Color | Gradient |
|---------|---------------|------------|----------|
| EC2 | `ec2` | #D05C17 | #F78E04 |
| Lambda | `lambda` | #D05C17 | #F78E04 |
| ECS | `ecs` | #D05C17 | #F78E04 |
| EKS | `eks` | #D05C17 | #F78E04 |
| Fargate | `fargate` | #D05C17 | #F78E04 |
| Batch | `batch` | #D05C17 | #F78E04 |
| Lightsail | `lightsail` | #D05C17 | #F78E04 |
| App Runner | `app_runner` | #D05C17 | #F78E04 |

### Networking & Content Delivery
| Service | resIcon Value | Fill Color | Gradient |
|---------|---------------|------------|----------|
| VPC | `vpc` | #8C4FFF | #C49CF1 |
| CloudFront | `cloudfront` | #8C4FFF | #C49CF1 |
| Route 53 | `route_53` | #8C4FFF | #C49CF1 |
| API Gateway | `api_gateway` | #8C4FFF | #C49CF1 |
| Direct Connect | `direct_connect` | #8C4FFF | #C49CF1 |
| Transit Gateway | `transit_gateway` | #8C4FFF | #C49CF1 |
| Elastic Load Balancing | `elastic_load_balancing` | #8C4FFF | #C49CF1 |
| App Mesh | `app_mesh` | #8C4FFF | #C49CF1 |
| PrivateLink | `privatelink` | #8C4FFF | #C49CF1 |
| Global Accelerator | `global_accelerator` | #8C4FFF | #C49CF1 |

### Storage
| Service | resIcon Value | Fill Color | Gradient |
|---------|---------------|------------|----------|
| S3 | `s3` | #277116 | #60A337 |
| EBS | `elastic_block_store` | #277116 | #60A337 |
| EFS | `elastic_file_system` | #277116 | #60A337 |
| FSx | `fsx` | #277116 | #60A337 |
| S3 Glacier | `s3_glacier` | #277116 | #60A337 |
| Storage Gateway | `storage_gateway` | #277116 | #60A337 |
| Backup | `backup` | #277116 | #60A337 |

### Database
| Service | resIcon Value | Fill Color | Gradient |
|---------|---------------|------------|----------|
| RDS | `rds` | #2E73B8 | #5294CF |
| DynamoDB | `dynamodb` | #2E73B8 | #5294CF |
| ElastiCache | `elasticache` | #2E73B8 | #5294CF |
| Aurora | `aurora` | #2E73B8 | #5294CF |
| Redshift | `redshift` | #2E73B8 | #5294CF |
| DocumentDB | `documentdb` | #2E73B8 | #5294CF |
| Neptune | `neptune` | #2E73B8 | #5294CF |
| Timestream | `timestream` | #2E73B8 | #5294CF |

### Management & Governance
| Service | resIcon Value | Fill Color | Gradient |
|---------|---------------|------------|----------|
| CloudWatch | `cloudwatch` | #BC1356 | #F34482 |
| CloudFormation | `cloudformation` | #BC1356 | #F34482 |
| Systems Manager | `systems_manager` | #BC1356 | #F34482 |
| Control Tower | `control_tower` | #BC1356 | #F34482 |
| Organizations | `organizations` | #BC1356 | #F34482 |
| Service Catalog | `service_catalog` | #BC1356 | #F34482 |
| Trusted Advisor | `trusted_advisor` | #BC1356 | #F34482 |
| Well-Architected Tool | `well_architected_tool` | #BC1356 | #F34482 |
| Resource Explorer | `resource_explorer` | #BC1356 | #F34482 |

### Application Integration
| Service | resIcon Value | Fill Color | Gradient |
|---------|---------------|------------|----------|
| SNS | `sns` | #BC1356 | #F34482 |
| SQS | `sqs` | #BC1356 | #F34482 |
| EventBridge | `eventbridge` | #BC1356 | #F34482 |
| Step Functions | `step_functions` | #BC1356 | #F34482 |
| AppSync | `appsync` | #BC1356 | #F34482 |
| MQ | `mq` | #BC1356 | #F34482 |

### Analytics
| Service | resIcon Value | Fill Color | Gradient |
|---------|---------------|------------|----------|
| Athena | `athena` | #8C4FFF | #C49CF1 |
| Kinesis | `kinesis` | #8C4FFF | #C49CF1 |
| Glue | `glue` | #8C4FFF | #C49CF1 |
| Lake Formation | `lake_formation` | #8C4FFF | #C49CF1 |
| OpenSearch | `opensearch_service` | #8C4FFF | #C49CF1 |
| QuickSight | `quicksight` | #8C4FFF | #C49CF1 |
| Data Pipeline | `data_pipeline` | #8C4FFF | #C49CF1 |

### Developer Tools
| Service | resIcon Value | Fill Color | Gradient |
|---------|---------------|------------|----------|
| CodeCommit | `codecommit` | #2E73B8 | #5294CF |
| CodeBuild | `codebuild` | #2E73B8 | #5294CF |
| CodeDeploy | `codedeploy` | #2E73B8 | #5294CF |
| CodePipeline | `codepipeline` | #2E73B8 | #5294CF |
| X-Ray | `x_ray` | #2E73B8 | #5294CF |

## Group Containers (grIcon)

Use with `shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.<group>`

| Group Type | grIcon Value | Stroke Color | Description |
|------------|--------------|--------------|-------------|
| AWS Cloud | `group_aws_cloud_alt` | #232F3E | Top-level AWS boundary |
| Region | `group_region` | #147EBA | AWS Region |
| VPC | `group_vpc` | #8C4FFF | Virtual Private Cloud |
| Availability Zone | `group_availability_zone` | #147EBA | AZ (use dashed stroke) |
| Security Group | `group_security_group` | #DD344C | Security group boundary |
| Subnet Public | `group_public_subnet` | #7AA116 | Public subnet |
| Subnet Private | `group_private_subnet` | #147EBA | Private subnet |
| Account | `group_account` | #232F3E | AWS Account |
| Auto Scaling | `group_auto_scaling_group` | #D86613 | ASG boundary |
| EC2 Instance Contents | `group_ec2_instance_contents` | #D86613 | Instance detail |
| Spot Fleet | `group_spot_fleet` | #D86613 | Spot instances |
| Corporate Datacenter | `group_corporate_data_center` | #7D8998 | On-premises |
| Generic Group | `group_generic` | #232F3E | Generic container |

## Category Colors

AWS organizes services by color-coded categories:

| Category | Fill Color | Gradient Color |
|----------|------------|----------------|
| Compute (Orange) | #D05C17 | #F78E04 |
| Storage (Green) | #277116 | #60A337 |
| Database (Blue) | #2E73B8 | #5294CF |
| Security (Red) | #DD344C | #FF6B9A |
| Networking (Purple) | #8C4FFF | #C49CF1 |
| Management (Pink) | #BC1356 | #F34482 |
| Analytics (Purple) | #8C4FFF | #C49CF1 |
| Integration (Pink) | #BC1356 | #F34482 |

## Complete Service Icon Template

```xml
<mxCell id="SERVICE_ID" value="Service Name&#xa;Description" 
  style="sketch=0;points=[[0,0,0],[0.25,0,0],[0.5,0,0],[0.75,0,0],[1,0,0],[0,1,0],[0.25,1,0],[0.5,1,0],[0.75,1,0],[1,1,0],[0,0.25,0],[0,0.5,0],[0,0.75,0],[1,0.25,0],[1,0.5,0],[1,0.75,0]];outlineConnect=0;fontColor=#232F3E;gradientColor=GRADIENT_COLOR;gradientDirection=north;fillColor=FILL_COLOR;strokeColor=#ffffff;dashed=0;verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;fontSize=12;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.SERVICE_NAME;" 
  vertex="1" parent="PARENT_ID">
  <mxGeometry x="X" y="Y" width="60" height="60" as="geometry"/>
</mxCell>
```

## Complete Group Container Template

```xml
<mxCell id="GROUP_ID" value="Group Label" 
  style="points=[[0,0],[0.25,0],[0.5,0],[0.75,0],[1,0],[1,0.25],[1,0.5],[1,0.75],[1,1],[0.75,1],[0.5,1],[0.25,1],[0,1],[0,0.75],[0,0.5],[0,0.25]];outlineConnect=0;gradientColor=none;html=1;whiteSpace=wrap;fontSize=12;fontStyle=0;container=1;pointerEvents=0;collapsible=0;recursiveResize=0;shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.GROUP_NAME;strokeColor=STROKE_COLOR;fillColor=none;verticalAlign=top;align=left;spacingLeft=30;fontColor=STROKE_COLOR;dashed=0;" 
  vertex="1" parent="PARENT_ID">
  <mxGeometry x="X" y="Y" width="WIDTH" height="HEIGHT" as="geometry"/>
</mxCell>
```

## Common Patterns

### Multi-Account with Control Tower

```
Organizations (root)
├── Management Account
│   ├── Control Tower
│   ├── CloudTrail (org trail)
│   └── Config (aggregator)
├── Log Archive Account
│   ├── S3 (CloudTrail logs)
│   └── S3 (Config logs)
├── Audit Account
│   ├── Security Hub
│   ├── GuardDuty (admin)
│   └── CloudWatch
└── Workload Accounts
    ├── Security Hub (member)
    └── GuardDuty (member)
```

### Security Monitoring Stack

```
CloudTrail → S3 → EventBridge → Lambda → Security Hub
                                      ↓
                               CloudWatch Logs
```
