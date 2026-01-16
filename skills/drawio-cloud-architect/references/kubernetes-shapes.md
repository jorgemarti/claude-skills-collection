# Kubernetes Shape Reference

Complete reference for Kubernetes shapes in draw.io using the `mxgraph.kubernetes.*` library.

## Table of Contents
- [Workload Resources](#workload-resources)
- [Service Resources](#service-resources)
- [Config & Storage](#config--storage)
- [Cluster Resources](#cluster-resources)
- [Infrastructure](#infrastructure)
- [Container Shape Template](#container-shape-template)

## Kubernetes Blue

All K8s shapes use the official Kubernetes blue: `#326CE5`

## Workload Resources

| Resource | prIcon Value | Description |
|----------|--------------|-------------|
| Pod | `pod` | Basic workload unit |
| Deployment | `deploy` | Manages ReplicaSets |
| ReplicaSet | `rs` | Maintains pod replicas |
| StatefulSet | `sts` | Stateful workloads |
| DaemonSet | `ds` | One pod per node |
| Job | `job` | Run-to-completion |
| CronJob | `cronjob` | Scheduled jobs |

### Pod Example

```xml
<mxCell id="pod-1" value="api-server&#xa;Pod" 
  style="sketch=0;html=1;dashed=0;whitespace=wrap;fillColor=#326CE5;strokeColor=#ffffff;points=[[0.5,0,0],[0.5,1,0]];verticalLabelPosition=bottom;verticalAlign=top;align=center;fontSize=12;fontColor=#232F3E;shape=mxgraph.kubernetes.icon2;prIcon=pod" 
  vertex="1" parent="1">
  <mxGeometry x="200" y="150" width="50" height="48" as="geometry"/>
</mxCell>
```

### Deployment Example

```xml
<mxCell id="deploy-1" value="nginx-deployment" 
  style="sketch=0;html=1;dashed=0;whitespace=wrap;fillColor=#326CE5;strokeColor=#ffffff;points=[[0.5,0,0],[0.5,1,0]];verticalLabelPosition=bottom;verticalAlign=top;align=center;fontSize=12;fontColor=#232F3E;shape=mxgraph.kubernetes.icon2;prIcon=deploy" 
  vertex="1" parent="1">
  <mxGeometry x="300" y="150" width="50" height="48" as="geometry"/>
</mxCell>
```

## Service Resources

| Resource | prIcon Value | Description |
|----------|--------------|-------------|
| Service | `svc` | Network abstraction |
| Ingress | `ing` | HTTP routing |
| Endpoint | `ep` | Pod IP addresses |
| Network Policy | `netpol` | Pod network rules |

### Service Example

```xml
<mxCell id="svc-1" value="api-service&#xa;ClusterIP" 
  style="sketch=0;html=1;dashed=0;whitespace=wrap;fillColor=#326CE5;strokeColor=#ffffff;points=[[0.5,0,0],[0.5,1,0]];verticalLabelPosition=bottom;verticalAlign=top;align=center;fontSize=12;fontColor=#232F3E;shape=mxgraph.kubernetes.icon2;prIcon=svc" 
  vertex="1" parent="1">
  <mxGeometry x="400" y="150" width="50" height="48" as="geometry"/>
</mxCell>
```

### Ingress Example

```xml
<mxCell id="ing-1" value="api-ingress&#xa;nginx" 
  style="sketch=0;html=1;dashed=0;whitespace=wrap;fillColor=#326CE5;strokeColor=#ffffff;points=[[0.5,0,0],[0.5,1,0]];verticalLabelPosition=bottom;verticalAlign=top;align=center;fontSize=12;fontColor=#232F3E;shape=mxgraph.kubernetes.icon2;prIcon=ing" 
  vertex="1" parent="1">
  <mxGeometry x="100" y="150" width="50" height="48" as="geometry"/>
</mxCell>
```

## Config & Storage

| Resource | prIcon Value | Description |
|----------|--------------|-------------|
| ConfigMap | `cm` | Configuration data |
| Secret | `secret` | Sensitive data |
| PersistentVolume | `pv` | Storage volume |
| PersistentVolumeClaim | `pvc` | Storage request |
| StorageClass | `sc` | Storage provisioner |

### Secret Example

```xml
<mxCell id="secret-1" value="db-credentials&#xa;Secret" 
  style="sketch=0;html=1;dashed=0;whitespace=wrap;fillColor=#326CE5;strokeColor=#ffffff;points=[[0.5,0,0],[0.5,1,0]];verticalLabelPosition=bottom;verticalAlign=top;align=center;fontSize=12;fontColor=#232F3E;shape=mxgraph.kubernetes.icon2;prIcon=secret" 
  vertex="1" parent="1">
  <mxGeometry x="500" y="150" width="50" height="48" as="geometry"/>
</mxCell>
```

## Cluster Resources

| Resource | prIcon Value | Description |
|----------|--------------|-------------|
| Namespace | `ns` | Resource isolation |
| Node | `node` | Worker machine |
| ServiceAccount | `sa` | Pod identity |
| Role | `role` | Namespace permissions |
| ClusterRole | `c-role` | Cluster permissions |
| RoleBinding | `rb` | Role assignment |
| ClusterRoleBinding | `crb` | Cluster role assignment |

### Namespace Container

```xml
<mxCell id="ns-1" value="production" 
  style="rounded=0;whiteSpace=wrap;html=1;dashed=1;strokeColor=#326CE5;fillColor=#E8F0FE;fontColor=#326CE5;verticalAlign=top;align=left;spacingLeft=10;fontSize=12;fontStyle=1;" 
  vertex="1" parent="1">
  <mxGeometry x="50" y="50" width="400" height="300" as="geometry"/>
</mxCell>
```

### Node Example

```xml
<mxCell id="node-1" value="worker-node-1" 
  style="sketch=0;html=1;dashed=0;whitespace=wrap;fillColor=#326CE5;strokeColor=#ffffff;points=[[0.5,0,0],[0.5,1,0]];verticalLabelPosition=bottom;verticalAlign=top;align=center;fontSize=12;fontColor=#232F3E;shape=mxgraph.kubernetes.icon2;prIcon=node" 
  vertex="1" parent="1">
  <mxGeometry x="600" y="150" width="50" height="48" as="geometry"/>
</mxCell>
```

## Infrastructure

| Resource | prIcon Value | Description |
|----------|--------------|-------------|
| Control Plane | `control_plane` | Master components |
| API Server | `api` | K8s API |
| Scheduler | `sched` | Pod scheduling |
| Controller Manager | `c-m` | Controllers |
| etcd | `etcd` | State store |
| kubelet | `kubelet` | Node agent |
| kube-proxy | `k-proxy` | Network proxy |

### Cluster Container

```xml
<mxCell id="cluster-1" value="eks-production" 
  style="rounded=1;whiteSpace=wrap;html=1;dashed=0;strokeColor=#326CE5;strokeWidth=2;fillColor=none;fontColor=#326CE5;verticalAlign=top;align=left;spacingLeft=10;fontSize=14;fontStyle=1;" 
  vertex="1" parent="1">
  <mxGeometry x="20" y="20" width="800" height="500" as="geometry"/>
</mxCell>
```

## Container Shape Template

Generic template for any K8s resource:

```xml
<mxCell id="RESOURCE_ID" value="Resource Name&#xa;Type" 
  style="sketch=0;html=1;dashed=0;whitespace=wrap;fillColor=#326CE5;strokeColor=#ffffff;points=[[0.5,0,0],[0.5,1,0]];verticalLabelPosition=bottom;verticalAlign=top;align=center;fontSize=12;fontColor=#232F3E;shape=mxgraph.kubernetes.icon2;prIcon=ICON_NAME" 
  vertex="1" parent="PARENT_ID">
  <mxGeometry x="X" y="Y" width="50" height="48" as="geometry"/>
</mxCell>
```

## Security Resources (for RBAC diagrams)

| Resource | prIcon Value | Use Case |
|----------|--------------|----------|
| ServiceAccount | `sa` | Workload identity |
| Role | `role` | Namespace-scoped permissions |
| ClusterRole | `c-role` | Cluster-wide permissions |
| RoleBinding | `rb` | Binds Role to subjects |
| ClusterRoleBinding | `crb` | Binds ClusterRole to subjects |

## Common Kubernetes Patterns

### Basic Application Stack

```
Ingress → Service → Deployment → Pods
                         ↓
              ConfigMap / Secret
```

### EKS Security Architecture

```
AWS Account
├── EKS Cluster
│   ├── Control Plane (managed)
│   │   └── OIDC Provider → IAM Roles
│   └── Data Plane
│       ├── Managed Node Group
│       │   └── EC2 Instances
│       └── Fargate Profiles
├── VPC
│   ├── Public Subnets (ALB)
│   └── Private Subnets (Nodes)
└── Security
    ├── Security Groups
    ├── Network Policies
    └── Pod Security Standards
```

### Namespace Isolation Pattern

```
Namespace: prod
├── NetworkPolicy (default deny)
├── ResourceQuota
├── LimitRange
├── ServiceAccount (app-sa)
│   └── RoleBinding → Role
└── Deployments
    └── Pods (using app-sa)
```

## Kubescape/Security Shapes

For security posture diagrams, combine K8s shapes with:

| Concept | Visualization |
|---------|---------------|
| Failing Control | Red border or ❌ overlay |
| Passing Control | Green border or ✓ overlay |
| Warning | Yellow/orange border |
| Network Flow | Dashed arrows |
| Blocked Traffic | Red X on arrow |
