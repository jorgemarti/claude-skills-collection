# Azure Shape Reference

Complete reference for Azure shapes in draw.io using the `mxgraph.azure.*` and `mxgraph.mscae.*` libraries.

## Table of Contents
- [Service Icons](#service-icons)
- [Group Containers](#group-containers)
- [Azure Colors](#azure-colors)

## Service Icons

Azure uses multiple shape prefixes. Most modern icons use `mxgraph.azure.*`.

### Security
| Service | Shape | Style Snippet |
|---------|-------|---------------|
| Key Vault | `mxgraph.azure.key_vault` | `shape=mxgraph.azure.key_vault` |
| Azure AD | `mxgraph.azure.azure_active_directory` | `shape=mxgraph.azure.azure_active_directory` |
| Security Center | `mxgraph.azure.security_center` | `shape=mxgraph.azure.security_center` |
| Sentinel | `mxgraph.azure.sentinel` | `shape=mxgraph.azure.sentinel` |
| Defender | `mxgraph.azure.defender` | `shape=mxgraph.azure.defender` |
| Firewall | `mxgraph.azure.firewall` | `shape=mxgraph.azure.firewall` |
| Application Gateway | `mxgraph.azure.application_gateway` | `shape=mxgraph.azure.application_gateway` |
| DDoS Protection | `mxgraph.azure.ddos_protection_plans` | `shape=mxgraph.azure.ddos_protection_plans` |
| Private Link | `mxgraph.azure.private_link` | `shape=mxgraph.azure.private_link` |
| Bastion | `mxgraph.azure.bastion` | `shape=mxgraph.azure.bastion` |

### Compute
| Service | Shape | Style Snippet |
|---------|-------|---------------|
| Virtual Machine | `mxgraph.azure.virtual_machine` | `shape=mxgraph.azure.virtual_machine` |
| VM Scale Set | `mxgraph.azure.vm_scale_set` | `shape=mxgraph.azure.vm_scale_set` |
| App Service | `mxgraph.azure.app_services` | `shape=mxgraph.azure.app_services` |
| Function App | `mxgraph.azure.function_apps` | `shape=mxgraph.azure.function_apps` |
| Container Instances | `mxgraph.azure.container_instances` | `shape=mxgraph.azure.container_instances` |
| AKS | `mxgraph.azure.kubernetes_services` | `shape=mxgraph.azure.kubernetes_services` |
| Container Registry | `mxgraph.azure.container_registries` | `shape=mxgraph.azure.container_registries` |
| Batch | `mxgraph.azure.batch_accounts` | `shape=mxgraph.azure.batch_accounts` |

### Networking
| Service | Shape | Style Snippet |
|---------|-------|---------------|
| Virtual Network | `mxgraph.azure.virtual_network` | `shape=mxgraph.azure.virtual_network` |
| Subnet | `mxgraph.azure.subnet` | `shape=mxgraph.azure.subnet` |
| Load Balancer | `mxgraph.azure.load_balancer` | `shape=mxgraph.azure.load_balancer` |
| Traffic Manager | `mxgraph.azure.traffic_manager` | `shape=mxgraph.azure.traffic_manager` |
| VPN Gateway | `mxgraph.azure.vpn_gateway` | `shape=mxgraph.azure.vpn_gateway` |
| ExpressRoute | `mxgraph.azure.expressroute_circuits` | `shape=mxgraph.azure.expressroute_circuits` |
| DNS Zone | `mxgraph.azure.dns` | `shape=mxgraph.azure.dns` |
| Front Door | `mxgraph.azure.front_doors` | `shape=mxgraph.azure.front_doors` |
| CDN | `mxgraph.azure.cdn_profiles` | `shape=mxgraph.azure.cdn_profiles` |
| Private Endpoint | `mxgraph.azure.private_endpoint` | `shape=mxgraph.azure.private_endpoint` |
| Network Security Group | `mxgraph.azure.network_security_groups` | `shape=mxgraph.azure.network_security_groups` |

### Storage
| Service | Shape | Style Snippet |
|---------|-------|---------------|
| Storage Account | `mxgraph.azure.storage` | `shape=mxgraph.azure.storage` |
| Blob Storage | `mxgraph.azure.blob_storage` | `shape=mxgraph.azure.blob_storage` |
| File Storage | `mxgraph.azure.file_storage` | `shape=mxgraph.azure.file_storage` |
| Queue Storage | `mxgraph.azure.queue_storage` | `shape=mxgraph.azure.queue_storage` |
| Table Storage | `mxgraph.azure.table_storage` | `shape=mxgraph.azure.table_storage` |
| Data Lake | `mxgraph.azure.data_lake_storage` | `shape=mxgraph.azure.data_lake_storage` |
| Managed Disks | `mxgraph.azure.managed_disks` | `shape=mxgraph.azure.managed_disks` |

### Database
| Service | Shape | Style Snippet |
|---------|-------|---------------|
| SQL Database | `mxgraph.azure.sql_database` | `shape=mxgraph.azure.sql_database` |
| SQL Server | `mxgraph.azure.sql_server` | `shape=mxgraph.azure.sql_server` |
| Cosmos DB | `mxgraph.azure.cosmos_db` | `shape=mxgraph.azure.cosmos_db` |
| PostgreSQL | `mxgraph.azure.database_for_postgresql` | `shape=mxgraph.azure.database_for_postgresql` |
| MySQL | `mxgraph.azure.database_for_mysql` | `shape=mxgraph.azure.database_for_mysql` |
| Redis Cache | `mxgraph.azure.cache_for_redis` | `shape=mxgraph.azure.cache_for_redis` |
| Synapse | `mxgraph.azure.synapse_analytics` | `shape=mxgraph.azure.synapse_analytics` |

### Management & Governance
| Service | Shape | Style Snippet |
|---------|-------|---------------|
| Monitor | `mxgraph.azure.monitor` | `shape=mxgraph.azure.monitor` |
| Log Analytics | `mxgraph.azure.log_analytics_workspaces` | `shape=mxgraph.azure.log_analytics_workspaces` |
| Policy | `mxgraph.azure.policy` | `shape=mxgraph.azure.policy` |
| Resource Groups | `mxgraph.azure.resource_groups` | `shape=mxgraph.azure.resource_groups` |
| Management Groups | `mxgraph.azure.management_groups` | `shape=mxgraph.azure.management_groups` |
| Subscriptions | `mxgraph.azure.subscriptions` | `shape=mxgraph.azure.subscriptions` |
| Cost Management | `mxgraph.azure.cost_management` | `shape=mxgraph.azure.cost_management` |
| Automation | `mxgraph.azure.automation_accounts` | `shape=mxgraph.azure.automation_accounts` |

### Integration
| Service | Shape | Style Snippet |
|---------|-------|---------------|
| Event Hubs | `mxgraph.azure.event_hubs` | `shape=mxgraph.azure.event_hubs` |
| Service Bus | `mxgraph.azure.service_bus` | `shape=mxgraph.azure.service_bus` |
| Event Grid | `mxgraph.azure.event_grid_domains` | `shape=mxgraph.azure.event_grid_domains` |
| Logic Apps | `mxgraph.azure.logic_apps` | `shape=mxgraph.azure.logic_apps` |
| API Management | `mxgraph.azure.api_management` | `shape=mxgraph.azure.api_management` |

## Group Containers

### Azure Subscription Container

```xml
<mxCell id="sub-1" value="Production Subscription" 
  style="rounded=0;whiteSpace=wrap;html=1;dashed=1;strokeColor=#0078D4;fillColor=none;fontColor=#0078D4;verticalAlign=top;align=left;spacingLeft=10;fontSize=12;" 
  vertex="1" parent="1">
  <mxGeometry x="40" y="40" width="700" height="500" as="geometry"/>
</mxCell>
```

### Resource Group Container

```xml
<mxCell id="rg-1" value="rg-security-prod" 
  style="rounded=1;whiteSpace=wrap;html=1;dashed=0;strokeColor=#767676;fillColor=#F2F2F2;fontColor=#767676;verticalAlign=top;align=left;spacingLeft=10;fontSize=12;" 
  vertex="1" parent="sub-1">
  <mxGeometry x="20" y="40" width="300" height="200" as="geometry"/>
</mxCell>
```

### Virtual Network Container

```xml
<mxCell id="vnet-1" value="vnet-hub-prod&#xa;10.0.0.0/16" 
  style="rounded=0;whiteSpace=wrap;html=1;dashed=0;strokeColor=#3B8BEB;fillColor=none;fontColor=#3B8BEB;verticalAlign=top;align=left;spacingLeft=10;fontSize=12;" 
  vertex="1" parent="rg-1">
  <mxGeometry x="10" y="30" width="280" height="160" as="geometry"/>
</mxCell>
```

## Azure Colors

| Category | Primary Color | Usage |
|----------|---------------|-------|
| Azure Blue | #0078D4 | Primary brand, networking |
| Security Red | #D13438 | Security services |
| Compute Orange | #F25022 | VMs, compute |
| Storage Green | #7FBA00 | Storage accounts |
| Database Blue | #00BCF2 | Databases |
| Integration Purple | #8661C5 | Messaging, integration |
| DevOps Blue | #0078D4 | DevOps services |

## Complete Service Icon Template

```xml
<mxCell id="SERVICE_ID" value="Service Name" 
  style="aspect=fixed;html=1;points=[];align=center;image;fontSize=12;image=img/lib/azure2/SERVICE_PATH.svg;verticalLabelPosition=bottom;verticalAlign=top;" 
  vertex="1" parent="PARENT_ID">
  <mxGeometry x="X" y="Y" width="48" height="48" as="geometry"/>
</mxCell>
```

Alternative using mxgraph shapes:

```xml
<mxCell id="SERVICE_ID" value="Service Name" 
  style="sketch=0;html=1;dashed=0;fillColor=#0078D4;strokeColor=none;shape=mxgraph.azure.SERVICE_NAME;verticalLabelPosition=bottom;verticalAlign=top;align=center;fontSize=12;fontColor=#232F3E;" 
  vertex="1" parent="PARENT_ID">
  <mxGeometry x="X" y="Y" width="50" height="50" as="geometry"/>
</mxCell>
```

## Common Azure Patterns

### Hub-Spoke Network

```
Hub VNet
├── Azure Firewall
├── VPN Gateway
├── Bastion
└── Peering to Spoke VNets

Spoke VNets
├── Application Gateway
├── AKS Cluster
└── Private Endpoints
```

### Security Monitoring

```
Resources → Diagnostic Settings → Log Analytics
                                      ↓
                               Azure Sentinel
                                      ↓
                               Logic Apps (SOAR)
```
