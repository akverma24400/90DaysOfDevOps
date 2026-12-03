# Day 82 – EKS Networking with Gateway API and Persistent Storage

## Overview

Today’s challenge focused on improving application networking and storage in Amazon EKS using Gateway API, Envoy Gateway, cert-manager, and AWS persistent storage.

The objective was to understand how external traffic reaches Kubernetes applications, how HTTPS can be configured, and how persistent storage protects application data.

## Objectives

- Understand Kubernetes Gateway API and its advantages over Ingress.
- Install and configure Envoy Gateway.
- Create Gateway API resources for application traffic.
- Understand session persistence using cookies.
- Install cert-manager for TLS certificate management.
- Explore AWS EBS persistent volumes for MySQL and Ollama.
- Understand application scaling using Horizontal Pod Autoscaler (HPA).

## Implementation Summary

### 1. EKS Cluster Connectivity

Connected to the existing Amazon EKS cluster and verified that all three worker nodes were in the Ready state.

### 2. Envoy Gateway Installation

Installed Envoy Gateway using Helm in the `envoy-gateway-system` namespace.

Envoy Gateway acts as the traffic-management layer, allowing external requests to reach services running inside the Kubernetes cluster.

### 3. Gateway API Configuration

Configured the Gateway API resources:

- **GatewayClass:** Defines the Gateway controller.
- **Gateway:** Defines how external traffic enters the cluster.
- **HTTPRoute:** Defines how incoming HTTP requests are routed to application services.
- **BackendTrafficPolicy:** Used to configure backend traffic behaviour and session persistence.

The Gateway reached the `PROGRAMMED=True` state and received an AWS load balancer address.

### 4. Session Persistence

Explored session persistence using cookie-based affinity.

Session persistence helps route requests from the same client to the same backend instance, which can be useful for applications that maintain user sessions.

The configured cookie name was `BANKAPP_AFFINITY`, with a one-hour session duration.

### 5. cert-manager Installation

Installed cert-manager using the official Jetstack Helm chart.

cert-manager automates TLS certificate management in Kubernetes and can integrate with Let's Encrypt to obtain and renew certificates.

**Verification note:** The installation was successful, but successful Let's Encrypt certificate issuance and HTTPS access still need to be verified.

### 6. Persistent Storage with AWS EBS

Explored how Kubernetes PersistentVolumes and PersistentVolumeClaims provide storage to stateful applications.

AWS EBS can provide persistent block storage for workloads such as MySQL and Ollama. This helps preserve application data independently of individual pod lifecycles.

**Verification note:** EBS provisioning and data persistence after pod deletion should be tested before marking this objective complete.

### 7. Application Scaling

Studied Horizontal Pod Autoscaler (HPA), which adjusts the number of application replicas based on resource utilization.

Monitoring tools such as Kubernetes Metrics Server help provide resource usage information for scaling decisions.

## Architecture Overview

External Users → AWS Load Balancer → Envoy Gateway → Gateway API → Application Services → MySQL / Ollama

Persistent storage is provided separately through AWS EBS volumes connected to stateful workloads.

## Key Learnings

- Understood the role of Gateway API in Kubernetes networking.
- Learned how Envoy Gateway manages incoming application traffic.
- Understood the responsibilities of GatewayClass, Gateway, and HTTPRoute.
- Explored cookie-based session persistence.
- Learned how cert-manager automates TLS certificate management.
- Understood the role of PersistentVolumes and PersistentVolumeClaims.
- Explored AWS EBS as persistent storage for Kubernetes workloads.
- Learned how HPA supports automatic application scaling.

## Conclusion

Day 82 provided practical exposure to Kubernetes networking and storage on Amazon EKS. Installing Envoy Gateway and cert-manager helped build an understanding of modern traffic management and certificate automation.

The challenge also introduced persistent storage and application scaling concepts that are important when running stateful and production-oriented workloads on Kubernetes.

**Next Step:** Complete the pending validation of HTTPS certificate issuance, EBS data persistence, and HPA scaling before considering all objectives verified.

---

**Learning Track:** 90DaysOfDevOps – UDAAN Batch 11  
**Focus:** Amazon EKS | Gateway API | Envoy Gateway | cert-manager | AWS EBS