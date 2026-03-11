% Azure Container Apps and Azure Container Apps Environments
% Technical whitepaper for cloud architects, platform engineers, and senior developers
% March 10, 2026

# Azure Container Apps and Azure Container Apps Environments

## Purpose and audience

This whitepaper is written for cloud architects, platform engineers, and senior developers who need an implementation-focused understanding of Azure Container Apps (ACA) and Azure Container Apps environments. It emphasizes service internals, architecture decisions, networking, scaling, security, deployment, and migration patterns rather than product marketing.

The paper reflects Azure Container Apps capabilities and documentation current as of March 10, 2026 and is intentionally written in the style of an architecture guide: what the platform is, how it behaves, where it fits, and how to design for production.

## 1. Executive Summary

Azure Container Apps is Azure's managed platform for running containerized applications without exposing the operational surface area of a Kubernetes cluster. It gives teams a container-native execution model—images, revisions, replicas, scale rules, ingress, service discovery, and sidecars—while hiding most cluster management concerns such as control-plane lifecycle, node maintenance, and orchestrator upgrades.

ACA solves a specific set of problems that many organizations encounter after the first wave of container adoption:

- They want the portability and packaging model of containers.
- They want autoscaling for HTTP and event-driven workloads.
- They want to avoid operating Kubernetes directly for every workload.
- They need progressive delivery, traffic splitting, and revision rollback.
- They need an easier path from App Service, VM-hosted containers, or ad hoc orchestrators into a more cloud-native operational model.

In the Azure container landscape, ACA sits between App Service and AKS. It is more container-native and more event-driven than App Service, but significantly less operationally flexible than AKS. Compared with Azure Container Instances, ACA adds a durable application platform model: revisions, ingress, autoscaling, internal service discovery, environment-level networking, jobs, and optional Dapr integration.

As an architectural rule of thumb:

- Use **Azure Container Apps** when you need microservices, APIs, background workers, event-driven processing, scale-to-zero economics, or containerized workloads that benefit from Kubernetes-style primitives without a customer-managed cluster.
- Use **AKS** when you need direct Kubernetes API access, custom controllers, service mesh selection, node-level controls, privileged workloads, custom CNI strategies, or deep platform extensibility.
- Use **App Service** when your problem is primarily “run a web app or API” and the container is only a packaging format, not an operational abstraction.
- Use **Azure Container Instances** for simple or short-lived container execution where you do not need a higher-level application model.

For most new ACA deployments, the recommended default is a **workload profiles environment**. That model supports both consumption-style execution and dedicated compute profiles in the same environment, enabling teams to place bursty workloads and predictable workloads behind a common environment boundary while still optimizing cost, network topology, and performance.

## 2. Azure Container Apps Overview

### What Azure Container Apps is

Azure Container Apps is a managed application platform for Linux containers that abstracts the operational mechanics of Kubernetes while preserving the application-facing concepts that matter to platform and application teams. A container app is deployed from an OCI image, runs one or more replicas, exposes optional ingress, can use secrets and managed identities, and can scale according to HTTP or event-driven demand.

ACA is not “Kubernetes hidden behind a portal” in the simplistic sense. It is a higher-level opinionated platform built on Kubernetes-related technologies with an intentionally narrowed control surface. That distinction matters architecturally: you benefit from Kubernetes-grade scheduling, scaling, and resiliency patterns, but you do not receive arbitrary access to every Kubernetes object or extension point.

### Underlying technologies

ACA is assembled from several foundational technologies.

#### Kubernetes

Kubernetes provides the orchestration substrate. Replica scheduling, rolling application changes, health-driven replacement, and multi-instance placement all follow patterns familiar to Kubernetes operators. However, ACA hides the Kubernetes API and node fleet. Architects should think in terms of *revisions, replicas, workload profiles, ingress, and scale rules* rather than in terms of namespaces, deployments, daemonsets, or cluster add-ons.

#### KEDA

KEDA is the event-driven autoscaling engine behind ACA's scaling model. HTTP traffic, Service Bus queues, Event Hubs, Kafka, Redis, CPU, memory, and many other trigger types are implemented through KEDA-driven scale rules. This is what allows ACA to act as a serverless container platform instead of only an always-on hosting service.

#### Dapr

Dapr is optional but strategically important. When enabled, Dapr sidecars provide application building blocks such as service invocation, pub/sub, state management, bindings, actors, secrets, configuration, workflows, and distributed tracing. ACA uses Dapr in a managed form, which makes it practical to adopt microservice building blocks without operating sidecar lifecycle or component plumbing yourself.

#### Envoy

Envoy underpins ingress and request routing capabilities. It is responsible for edge proxy behavior such as TLS termination, routing, traffic splitting between revisions, and session affinity. ACA environments also use ingress infrastructure for north-south routing and, depending on configuration, east-west traffic paths.

### Control plane vs data plane

A useful mental model is to separate ACA into **control plane** and **data plane**.

| Plane | Responsibilities | Typical examples |
|---|---|---|
| Control plane | Resource management, deployment intent, environment configuration, identity/RBAC, revision creation, policy enforcement, platform lifecycle | Azure Resource Manager, Microsoft.App resource provider, portal/CLI/Bicep/Terraform operations |
| Data plane | Running containers, replicas, sidecars, ingress, scale evaluation, request routing, logs/metrics emission | Replicas, Envoy ingress, Dapr sidecars, scale-out activity, network flows to dependencies |

Architecturally, this matters because the resources you configure in ARM/Bicep/Terraform are **declarative intent**, while the environment executes that intent by scheduling and managing replicas. Most operational failures therefore fall into one of two buckets:

1. **Control plane/configuration failures**  
   Bad image reference, missing secret, invalid scale rule, RBAC or Key Vault permissions, environment quota issues.

2. **Data plane/runtime failures**  
   Slow startup, failing probes, dependency connectivity problems, saturation, Dapr component initialization errors, replica crashes.

### The serverless container concept

ACA's serverless model is not “no servers exist.” It means the customer is not expected to manage the servers and is billed against application or profile consumption rather than cluster ownership alone. The characteristics that make ACA “serverless” in practice are:

- scale based on demand rather than fixed VM pools,
- scale-to-zero for compatible workloads,
- automatic resource provisioning and balancing,
- event-driven activation,
- infrastructure patching and failover handled by the platform.

This is particularly important for microservices and workers that sit idle for long periods but must respond quickly to bursts of traffic or messages.

### Consumption vs dedicated compute in ACA

ACA terminology can be confusing unless you separate **environment type** from **compute plan/profile choice**:

- **Workload profiles environment (recommended default)**  
  The current default environment type. It includes a built-in consumption profile and can also host dedicated workload profiles. New deployments should normally start here.
- **Consumption-only environment (legacy)**  
  A legacy environment type that supports only the consumption model.

Inside a workload profiles environment, you can mix compute behavior:

- **Consumption profile** for bursty, pay-per-use, scale-to-zero services.
- **Dedicated workload profiles** for predictable throughput, larger resource shapes, stricter compute isolation, and environments that need custom networking features with stable performance characteristics.
- In current documentation, Azure also exposes specialized profile categories such as GPU-related options and, in some regions, flexible profiles; these are extensions of the workload-profile model rather than a separate platform.

### Component architecture

```text
+-----------------------------------------------------------------------------------+
|                               Azure control plane                                 |
|-----------------------------------------------------------------------------------|
| Azure Resource Manager | Microsoft.App RP | RBAC | Policy | CI/CD | IaC tools    |
+----------------------------------------------+------------------------------------+
                                               |
                                               | creates / updates
                                               v
+-----------------------------------------------------------------------------------+
|                    Azure Container Apps Environment (regional boundary)            |
|-----------------------------------------------------------------------------------|
| Shared environment services:                                                       |
| - Virtual network boundary / connectivity                                          |
| - Envoy-based ingress                                                              |
| - Logging / metrics destination                                                    |
| - Scale infrastructure                                                             |
| - Optional Dapr environment components                                             |
| - Workload profiles (Consumption, Dedicated, specialized profiles)                 |
|                                                                                   |
|   +------------------------+    +------------------------+    +------------------+ |
|   | Container App A        |    | Container App B        |    | Container Job(s) | |
|   | Revision(s)            |    | Revision(s)            |    | Event/schedule   | |
|   | Replica(s)             |    | Replica(s)             |    | executions        | |
|   | Dapr sidecar optional  |    | Dapr sidecar optional  |    |                  | |
|   +------------------------+    +------------------------+    +------------------+ |
+-----------------------------------------------------------------------------------+
        |                         |                              |
        +----------- north-south ingress / east-west calls -----+
                                  |
                                  v
                  Databases, queues, storage, Key Vault, APIs, SaaS
```

### Design implications

Three architectural implications follow immediately:

1. **The environment is the real platform boundary.**  
   Apps are not standalone units in ACA; they live inside an environment that determines network topology, logging destination, and shared infrastructure behavior.

2. **Scale is app-specific, but infrastructure is shared.**  
   Each app scales independently, but ingress, networking, and observability are coordinated at environment level.

3. **The right level of abstraction is higher than Kubernetes, lower than traditional PaaS.**  
   ACA is most effective when teams embrace containers, immutable revisions, scale rules, and externalized state instead of trying to replicate VM- or IIS-style hosting patterns.

## 3. Azure Container Apps Environment Architecture

### What an ACA environment is

An Azure Container Apps environment is the foundational deployment boundary for ACA. It is a secure, regional boundary that contains one or more container apps and jobs. The environment owns the shared infrastructure that the apps rely on: networking, ingress, shared logging configuration, Dapr component scope, and scaling infrastructure.

A good way to think about the environment is:

> **Container App = deployable application unit**  
> **Container Apps Environment = shared execution and isolation boundary**

### Why environments exist

Environments exist because many of the concerns in container platforms are not app-local. They must be decided and provisioned once for a related group of workloads:

- What network topology do the workloads use?
- Is ingress public or private?
- Which Log Analytics workspace or telemetry destination should collect logs?
- Do these apps need to resolve and call one another internally?
- Do these workloads share Dapr components?
- Should they run on consumption compute, dedicated compute, or both?
- What is the blast radius for policy, deployment mistakes, or infrastructure change?

Without the environment abstraction, every application would need to solve these concerns independently, which would produce inconsistency and operational sprawl.

### Isolation boundaries

An ACA environment is an isolation boundary, but not an absolute security boundary in the sense of a dedicated single-tenant subscription-wide runtime. Architects should interpret environment isolation in four layers:

1. **Network isolation**  
   The environment is backed by a virtual network boundary. Apps in the same environment share that boundary and can communicate internally without leaving it.

2. **Operational isolation**  
   Logs, ingress infrastructure, shared Dapr components, and environment-level settings are common to the environment. Operational mistakes in one app do not directly change another app's configuration, but the environment is still a shared runtime domain.

3. **Lifecycle isolation**  
   Separate environments are the cleanest way to isolate dev/test/prod, separate business units, separate regulatory zones, or separate trust boundaries.

4. **Compute isolation**  
   Workload profiles can provide stronger compute isolation, especially dedicated profiles. However, the strongest and simplest blast-radius boundary is still a separate environment.

### Regional scope

Each environment is regional. Every app and job inside the environment runs in the same Azure region as the environment resource. This has several consequences:

- latency between apps inside the same environment is minimized;
- data residency and regional compliance decisions are made at environment creation;
- a region outage affects the entire environment;
- multi-region architecture requires **multiple environments**, usually one per region.

This makes environment design one of the first regional topology decisions in an ACA adoption program.

### Resource sharing

Apps in the same environment share several major resources or behaviors:

- the environment VNet boundary,
- the environment ingress infrastructure,
- the default internal service discovery namespace,
- the logging destination,
- Dapr components defined at environment scope,
- scale infrastructure,
- workload profile inventory.

This shared model is why teams should not create one environment per microservice by default. Doing so destroys many of ACA's benefits and multiplies operational overhead.

### How environments provide networking

The environment owns the network boundary and determines whether workloads are reachable through a public VIP or only through an internal load-balanced VIP. If you bring your own VNet, the environment attaches to a dedicated delegated subnet that cannot be shared with unrelated services. The environment also defines whether advanced networking options such as UDR-based egress control, private endpoints, and NAT Gateway egress are available.

### How environments provide observability

The environment is the default observability hub. Logs from all apps in the environment are written to the environment's logging destination. System logs, console logs, scale activity, and Dapr sidecar logs land in a common operational plane. This is extremely convenient for platform teams but also means environment boundaries should reflect operational ownership.

### How environments provide security boundaries

Security architecture in ACA is often misread as an app-only concern. In practice, some of the most important security controls are environmental:

- internal-only vs public exposure,
- private networking strategy,
- egress control,
- shared ingress certificates and DNS patterns,
- peer-to-peer traffic encryption settings,
- environment-level Dapr component exposure,
- subscription, resource group, and environment RBAC boundaries.

### How environments provide scaling infrastructure

Scale rules are attached at the app level, but the runtime that evaluates and satisfies those rules is environment-level infrastructure. In workload profiles environments, this includes the mapping of replicas to the appropriate compute pools. In other words, the app expresses desired behavior, but the environment provides the capacity model that makes scale-out possible.

### Environment architecture diagram

```text
+----------------------------------------------------------------------------------+
|             Azure Container Apps Environment (single region, shared boundary)    |
|----------------------------------------------------------------------------------|
| Network boundary                                                                  |
|  - Azure-managed VNet or customer VNet                                            |
|  - External VIP or internal VIP                                                   |
|  - DNS / private DNS / private endpoints                                          |
|                                                                                   |
| Shared platform services                                                          |
|  - Envoy ingress                                                                  |
|  - Scale infrastructure                                                           |
|  - Log destination (Log Analytics / Azure Monitor)                                |
|  - Dapr components (optional)                                                     |
|                                                                                   |
| Compute pools                                                                      |
|  - Consumption profile                                                            |
|  - Dedicated workload profile(s)                                                  |
|  - Specialized profile(s) where applicable                                        |
|                                                                                   |
| Applications                                                                      |
|  - API apps                                                                       |
|  - Background workers                                                             |
|  - Event-driven processors                                                        |
|  - Jobs                                                                           |
+----------------------------------------------------------------------------------+
```

### Environment types

ACA currently exposes two environment types that matter architecturally.

#### Workload profiles environment

This is the default and recommended environment type for new deployments. It supports:

- the built-in consumption profile,
- optional dedicated workload profiles,
- advanced networking features such as UDR and NAT Gateway,
- private endpoints,
- improved IP allocation and networking flexibility,
- current feature investment.

This is the correct default unless you have a narrow reason to retain a consumption-only environment.

#### Consumption-only environment

This is the legacy environment type. It exists for compatibility and simple consumption-based scenarios, but it lacks several modern networking and compute options. Its role in new platform design is limited.

### Workload profiles environment vs consumption-only environment

| Dimension | Workload profiles environment | Consumption-only environment |
|---|---|---|
| Strategic status | Recommended default for new deployments | Legacy model |
| Compute options | Built-in consumption plus optional dedicated/specialized profiles | Consumption only |
| Networking | Supports advanced networking, including NAT Gateway/UDR scenarios | More limited networking model |
| Private endpoints | Supported | Not the primary modern path |
| Custom egress control | Supported | Limited |
| Cost model | Can mix consumption economics with profile-based dedicated costs | Pure per-app consumption |
| Use case | Most production platforms, mixed workload estates, private networking, enterprise landing zones | Simpler legacy deployments or narrowly scoped consumption-only use cases |

### Environment strategy guidance

A practical environment strategy is usually one of the following:

#### Pattern A: one environment per lifecycle stage

- `aca-dev`
- `aca-test`
- `aca-prod`

This is the simplest safe baseline and works for many teams.

#### Pattern B: one environment per trust zone

- public-facing environment
- internal-only environment
- regulated/private-data environment

This model is better when network topology and security differ significantly.

#### Pattern C: one environment per platform domain

- digital channels platform
- integration platform
- data processing platform

Use this when separate platform teams own their own environments, policies, and observability domains.

### When to create multiple environments

Create separate environments when any of the following are true:

- workloads must never share network trust,
- prod and non-prod must be strongly isolated,
- different teams need separate operational ownership,
- different egress or private connectivity models are required,
- regulatory controls require separate boundaries,
- separate regional deployments are required,
- independent blast-radius control is more valuable than internal service discovery convenience.

### When not to create multiple environments

Do **not** create separate environments only because:

- every microservice wants its own resource,
- each team prefers visual separation,
- you want a different app URL per service,
- you assume “microservice” implies “separate environment.”

That approach increases cost, DNS complexity, CI/CD surface area, and platform sprawl.

### Key architectural conclusion

The environment is the primary architectural unit in ACA. If you choose the wrong environment strategy, every later decision—networking, identity, ingress, DNS, scaling, rollout, and operations—becomes harder. The best ACA platforms spend as much time designing the **environment topology** as they do designing the applications inside it.

## 4. Networking Architecture

Networking is the most important design area in ACA after environment strategy. Many production issues that teams blame on “the platform” are actually consequences of environment-level network design decisions made too early or without enough detail.

### Environment virtual networks

Every ACA environment is backed by a virtual network boundary. At creation time you choose between:

- an **Azure-managed network**, where Microsoft creates and manages the environment network boundary for you, or
- an **existing customer virtual network**, where you provide a dedicated delegated subnet.

This choice is not cosmetic. It shapes what you can do later. If you need any of the following, design with a customer VNet from day one:

- private access to databases or other services through private endpoints,
- NSGs, Application Gateway, or Azure Firewall,
- UDR-based outbound control,
- NAT Gateway for fixed outbound egress,
- enterprise hub-and-spoke integration.

A common mistake is to start with the simplest network option and later discover that private access or deterministic egress is required. Because the environment network type cannot be changed after creation, that usually means creating a new environment and redeploying apps.

### Subnet planning

When you supply your own VNet, ACA requires a subnet dedicated to the environment and delegated to `Microsoft.App/environments`. The subnet cannot be shared with unrelated workloads. Subnet sizing matters because replicas, workload profiles, and zero-downtime deployments consume IP space. Architects should size subnets conservatively and leave room for future growth, blue/green deployments, and jobs.

A good practice is to over-provision rather than to optimize subnet size aggressively. IP exhaustion in ACA is a platform-design error, not a runtime tuning issue.

### Internal vs external environments

At environment level, ACA supports two broad accessibility models:

#### External environment

The environment has a public-facing virtual IP for inbound traffic. Container apps with external ingress can be exposed directly to the internet. This is the standard model for public APIs and web workloads.

#### Internal environment

The environment is fronted by an internal load balancer with a private IP from the VNet. All ingress remains private unless you intentionally expose it through an upstream reverse proxy or gateway such as:

- Azure Front Door Premium with Private Link,
- Azure Application Gateway,
- Azure API Management,
- private corporate network access through ExpressRoute or VPN.

An internal environment is the preferred architecture for internal enterprise APIs, back-office systems, regulated workloads, and service estates where you want the north-south boundary to be controlled by a dedicated API or WAF layer.

### Public ingress

Ingress is configured per app, not just per environment. In an external environment, an app can still be configured with internal-only ingress. Public ingress is appropriate when the app itself is a first-class edge workload, such as:

- a public API,
- a web frontend,
- a public webhook receiver.

Even then, many enterprise platforms prefer to put a dedicated edge service in front of ACA to centralize WAF, certificate management, bot protection, global routing, and API governance.

### Private ingress

Private ingress is achieved through internal environments and internal app ingress, often combined with private DNS and upstream gateways. In ACA, private access patterns are typically one of these:

1. **Internal environment only**  
   Apps are addressable inside the VNet and from peered/on-prem networks.

2. **External environment with internal app ingress**  
   Some apps are public, some remain environment-internal only.

3. **Private endpoint to the environment**  
   A private endpoint exposes the environment through Azure Private Link. This is supported in workload profiles environments and requires public network access to be disabled.

A critical nuance: private endpoints apply at the **environment level**, not per individual app.

### Internal service-to-service communication

Apps in the same environment can communicate internally without leaving the environment boundary. The common options are:

- app name, for example `http://orders-api`
- the app's default environment-scoped FQDN
- a custom domain
- Dapr service invocation URLs when Dapr is enabled

When you use app name or the default environment FQDN for calls inside the same environment, the traffic stays inside the environment. This is the preferred model for east-west service calls.

#### Practical service discovery guidance

Use the following default rules:

- Use **app name** for simple HTTP service-to-service calls inside one environment.
- Use **Dapr service invocation** when you want retries, mTLS, tracing, or loose coupling between service addresses and call semantics.
- Use **custom domains** only when there is a strong operational reason, such as shared internal naming policy or cross-environment DNS consistency.

### DNS resolution

ACA gives each app a default FQDN within the environment namespace. In private patterns, architects often need additional DNS work:

- private DNS zones for private endpoints,
- custom private zones for internal environments,
- wildcard or app-specific records for custom domains,
- corporate DNS forwarding for on-premises access.

This becomes especially important when combining ACA with API Management or Application Gateway in a hub-and-spoke design. Connectivity might be correct while name resolution is not, and teams often diagnose that as a network issue when it is really a DNS design issue.

### Private endpoints

Private endpoints provide private-network clients access to ACA through Private Link. This is useful when you want to remove public exposure entirely while still allowing clients from selected VNets to reach the environment. Typical use cases include:

- internal line-of-business APIs,
- regulated backends,
- east-west platform calls from services outside the environment,
- partner access through controlled private connectivity.

Private endpoint design considerations:

- it is an environment-level feature;
- public network access must be disabled;
- private DNS must be configured correctly;
- it fits naturally into hub-and-spoke enterprise networking.

### NAT and outbound networking

Outbound traffic design matters as much as inbound design. Many workloads must call external SaaS systems, partner APIs, or PaaS services that require allowlisting.

#### Default outbound behavior

If you do not provide a custom VNet/egress design, outbound connectivity uses the platform-managed path. This is easy but not deterministic for enterprise allowlisting.

#### NAT Gateway

For deterministic egress, attach ACA to a customer VNet in a workload profiles environment and route outbound internet access through a NAT Gateway. This provides a stable outbound IP model and keeps workloads private.

#### UDR and Azure Firewall

If your architecture requires inspection, forced tunneling, or explicit allowlisting, use UDRs to route outbound traffic through Azure Firewall or a network virtual appliance. This enables a zero-trust or controlled-egress posture, but it also requires platform dependency allowlists for services such as:

- container registry access,
- managed identity endpoints,
- Key Vault,
- platform update paths.

This is one of the most sensitive configurations in ACA. An over-restrictive firewall can break image pulls, secret retrieval, or platform operations.

### Integration with Azure services

ACA integrates cleanly with Azure data and messaging services, but production designs should prefer **private** access patterns wherever feasible.

Recommended connectivity patterns:

| Dependency | Preferred pattern |
|---|---|
| Azure SQL / PostgreSQL / MySQL | Private endpoint + managed identity where supported |
| Azure Storage | Private endpoint + managed identity |
| Azure Key Vault | Private endpoint + managed identity |
| Service Bus / Event Hubs | Managed identity; private networking if required by policy |
| Azure Container Registry | Managed identity for pull; private networking if enterprise policy requires it |
| Redis / Cosmos DB / search services | Private endpoint and regional colocation where possible |

### Ingress processing model

ACA environments include scalable edge ingress infrastructure. In default mode, the ingress proxy tier scales independently from app replicas and performs:

- TLS termination,
- routing to active revisions,
- load balancing,
- optional session affinity.

For higher-scale scenarios, ACA also supports premium ingress behavior on dedicated workload profiles, which is useful when the edge tier itself needs stronger scaling or predictable capacity. This is a niche but valuable option for large north-south traffic estates.

### Peer-to-peer encryption inside the environment

ACA can encrypt internal environment traffic. In addition, Dapr service invocation provides automatic mTLS between Dapr-enabled apps. The consequence is that architects can choose different security depths for east-west communication:

- plain internal HTTP within trusted boundaries,
- environment-level peer-to-peer TLS,
- Dapr mTLS with additional service invocation semantics,
- application-level TLS when end-to-end encryption to the container is required.

### Client certificate authentication

ACA ingress supports client certificate modes such as ignore, accept, and require. This is useful for mutual TLS at the application boundary. Incoming requests pass through Envoy, and client certificate information is forwarded to the application in a controlled header model. This is usually combined with an internal environment or an upstream enterprise gateway for high-assurance partner integrations.

### Networking flow diagrams

#### Public web and microservices pattern

```text
User / Browser
     |
     v
+-------------------+
| Front Door / WAF  |
+-------------------+
     |
     v
+-------------------------------------------------------------+
| ACA Environment (external or private-backed edge pattern)   |
|                                                             |
|  +-----------+     +-----------+     +-------------------+  |
|  | Web / BFF | --> | Orders API| --> | Inventory API     |  |
|  +-----------+     +-----------+     +-------------------+  |
|         \                 |                     /            |
|          \                v                    /             |
|           \-----> internal worker / pubsub ---/             |
+-------------------------------------------------------------+
                     |                 |
                     v                 v
             Azure SQL / Cosmos   Service Bus / Event Hubs
           (private endpoint)       (managed identity)
```

#### Internal enterprise API pattern

```text
Corporate clients / on-prem apps
            |
       ExpressRoute / VPN
            |
            v
+-----------------------------+
| Hub VNet                    |
| API Management / App GW     |
+-----------------------------+
            |
            v
+-------------------------------------------------------+
| Spoke VNet                                             |
| Internal ACA Environment (private VIP only)            |
|  - hr-api                                              |
|  - payroll-api                                         |
|  - identity-sync-worker                                |
+-------------------------------------------------------+
            |
            +-----> Key Vault (private endpoint)
            +-----> Azure SQL (private endpoint)
            +-----> Storage / Service Bus (private access)
```

### Networking design recommendations

1. Design the environment topology first, then app ingress second.
2. Use customer VNets early when enterprise networking is likely.
3. Prefer internal service-to-service calls by app name or Dapr invocation.
4. Use internal environments for enterprise APIs unless there is a compelling reason to expose ACA directly.
5. Treat DNS as part of the application architecture, not a post-deployment task.
6. Plan outbound egress explicitly if partners or external systems require IP allowlisting.
7. Assume private endpoint deployments will also require DNS and gateway design work.

## 5. Scaling Model

ACA's scaling behavior is one of its strongest architectural differentiators. It combines HTTP-aware serverless scaling with KEDA-based event-driven scaling and revision-aware deployment behavior.

### Core scaling concepts

Each container app defines:

- `minReplicas`
- `maxReplicas`
- one or more scale rules

Replicas are the running instances of the app. ACA creates or removes replicas based on the active scale rules. By default, if ingress is enabled and no custom rule is supplied, ACA applies an HTTP-based scale rule. If ingress is disabled and you also do not define a custom rule or `minReplicas`, the app can scale to zero and have no trigger to start again.

### KEDA-based scaling

ACA uses KEDA for declarative autoscaling. The architecturally important idea is that scaling can be based on **external system state**, not only on host utilization. That is what makes ACA suitable for queue processors and event-driven systems.

Scale rule categories include:

- HTTP
- TCP
- Custom

Custom rules cover:

- CPU
- Memory
- Azure Service Bus
- Azure Event Hubs
- Azure Storage queues
- Kafka
- Redis
- many other KEDA-supported systems

When multiple scale rules are defined, scale-out occurs when a rule condition is met. This means you can combine traffic-based and backlog-based behavior, but you should do so intentionally to avoid confusing or competing scaling behavior.

### HTTP scaling

HTTP scaling is built in and easy to adopt. ACA evaluates concurrent HTTP load and adds replicas as request concurrency rises. The most important knob is `concurrentRequests`, which expresses how many concurrent requests a replica should absorb before scale-out occurs.

Example YAML fragment:

```yaml
template:
  scale:
    minReplicas: 0
    maxReplicas: 50
    rules:
      - name: http-scale
        http:
          metadata:
            concurrentRequests: "40"
```

Interpretation:

- at zero traffic, the app can scale to zero;
- when traffic appears, ACA activates a replica;
- when average concurrency exceeds roughly 40 requests per replica, more replicas are added;
- scale-in occurs when concurrency drops.

#### When HTTP scaling works well

- stateless APIs,
- web frontends,
- backend-for-frontend services,
- webhook receivers,
- lightweight synchronous services.

#### When HTTP scaling is insufficient by itself

- workloads with long-running in-process background tasks,
- queue processors,
- services whose critical work happens after the HTTP response,
- systems with bursty backlog but low front-door request rate.

### Event-driven scaling

Event-driven scaling is where ACA becomes particularly powerful. A message backlog or event lag can wake a scale-to-zero application and expand it precisely when there is work to do.

### Queue-based scaling with Azure Service Bus

A typical Service Bus queue worker scales on queue depth.

```yaml
template:
  scale:
    minReplicas: 0
    maxReplicas: 20
    rules:
      - name: sb-orders
        custom:
          type: azure-servicebus
          metadata:
            queueName: orders
            namespace: sb-prod-01
            messageCount: "25"
          identity: system
```

Interpretation:

- `messageCount: "25"` means one replica is desirable per ~25 active messages;
- at zero messages, replicas can drop to zero;
- with 250 queued messages, the runtime can scale toward 10 replicas subject to `maxReplicas`.

Architectural guidance:

- choose `messageCount` based on **per-replica throughput**, not guesswork;
- use managed identity rather than connection strings whenever possible;
- ensure the worker is idempotent because retries and parallelism can create duplicate delivery scenarios.

### Event Hubs scaling

Event Hubs consumers scale on unprocessed event pressure rather than simple queue depth.

```yaml
template:
  scale:
    minReplicas: 0
    maxReplicas: 16
    rules:
      - name: eh-telemetry
        custom:
          type: azure-eventhub
          metadata:
            eventHubName: telemetry
            consumerGroup: processor
            unprocessedEventThreshold: "500"
            storageAccountName: stcheckpointprod
            blobContainer: checkpoints
          identity: system
```

Interpretation:

- the scaler tries to keep roughly 500 unprocessed events per replica;
- checkpoint storage is part of the scaling picture, not only the application picture;
- partition count still forms an upper bound on useful consumer parallelism.

### CPU and memory scaling

CPU and memory scaling are available but should be used with care.

```yaml
template:
  scale:
    minReplicas: 1
    maxReplicas: 8
    rules:
      - name: cpu-rule
        custom:
          type: cpu
          metadata:
            type: Utilization
            value: "70"
```

These rules are useful when:

- there is no clean external event source,
- the workload is CPU-bound or memory-bound,
- you need additional protection against saturation.

However, CPU and memory rules do **not** behave like true serverless triggers. They are best used for already-running workloads, not as the primary activation mechanism for scale-to-zero systems.

### Scale-to-zero

Scale-to-zero is one of ACA's core economic and operational benefits. When a compatible app has no traffic or no work and `minReplicas` is set to zero, ACA can reduce it to zero running replicas.

This is ideal for:

- infrequently used internal tools,
- bursty APIs,
- scheduled or queue-driven workers,
- development environments,
- cost-sensitive event processors.

But scale-to-zero is not free architecturally. It introduces:

- cold starts,
- first-request latency,
- image pull timing,
- runtime initialization costs,
- dependency warm-up effects,
- Dapr sidecar start-up overhead where used.

### Revision-based scaling

Scaling is revision-aware. A new revision can have different scaling rules from the previous one. In multiple revision mode, each revision can have its own traffic percentage and its own scale behavior. This makes progressive delivery possible, but it also means architects must remember that a “deployment change” can alter both code and scale dynamics.

### Replica lifecycle

A container app replica typically follows this lifecycle:

```text
Trigger occurs
   |
   v
Scale rule evaluates positive
   |
   v
Replica scheduled
   |
   v
Image pulled / container created
   |
   v
Startup logic runs
   |
   v
Probes pass
   |
   v
Replica becomes ready
   |
   v
Receives traffic or processes messages
   |
   v
Idle period / scale-in decision
   |
   v
Replica terminated
```

This model explains many operational symptoms:

- slow image pulls delay activation,
- failing readiness probes delay traffic,
- a worker that completes too fast may cause oscillation if thresholds are poorly chosen,
- cold starts are a lifecycle phenomenon, not only a performance bug.

### Cold start considerations

Cold start is the first thing end users notice and the last thing many teams model explicitly. In ACA, cold start depends on several factors:

- image size,
- registry latency,
- runtime initialization cost,
- JIT/CLR or framework startup,
- health probe timing,
- Dapr sidecar startup,
- dependency handshakes,
- whether the environment already has warm capacity.

#### Cold start mitigation strategies

1. **Keep images small**  
   Multi-stage builds, minimal base images, and elimination of unnecessary packages matter.

2. **Separate edge from heavy workers**  
   Do not put slow-starting data processing logic in the same container as your HTTP ingress path.

3. **Use `minReplicas: 1` for latency-critical services**  
   Scale-to-zero is an economic feature, not a requirement.

4. **Tune startup, readiness, and liveness probes**  
   If the app needs time, tell the platform.

5. **Proactively warm the app when traffic is predictable**  
   For example, a scheduled ping or job before business hours.

6. **Use dedicated or specialized compute when steady low-latency matters more than burst economics**

### Scaling examples by workload type

| Workload | Best primary scaler | Typical min/max pattern | Notes |
|---|---|---|---|
| Public API | HTTP | `0..N` or `1..N` | Use `1..N` if p95 latency matters |
| Web frontend | HTTP | `1..N` | User-facing apps often keep one warm replica |
| Queue worker | Service Bus / Queue / Kafka | `0..N` | Design for idempotence |
| Event processor | Event Hubs | `0..N` | Parallelism still limited by partitions and downstream sinks |
| Cron-style batch | Jobs + schedule | N/A | Prefer ACA Jobs rather than long-idle always-on workers |
| Stream enrichment | Event-driven + dedicated compute | `1..N` or dedicated | Use dedicated profiles if steady throughput is predictable |

### Jobs vs always-on workers

ACA Jobs are often a better fit than long-running apps for finite-duration work such as:

- scheduled cleanup,
- batch processing,
- periodic reconciliation,
- event-driven execution that should terminate when the unit of work is complete.

Use an app when work is continuous or request-driven. Use a job when work is **finite**.

### Scaling design recommendations

1. Match the scaler to the business workload, not to the easiest UI option.
2. Use HTTP scaling for synchronous request/response workloads.
3. Use event scalers for backlog-driven work.
4. Avoid CPU-only scaling for queue systems when a queue scaler exists.
5. Treat `minReplicas` as a latency decision, not only a cost decision.
6. Benchmark one replica first; then set scale thresholds from real throughput.
7. Design workers to be idempotent, restart-safe, and tolerant of parallelism.

## 6. Revisions and Deployment Model

ACA's revision model is central to safe deployment. A revision is an immutable snapshot of the app template and runtime configuration that defines how a specific version of the app runs.

### What creates a new revision

Changes to revision-scoped settings create a new revision. Typical examples include:

- container image changes,
- environment variable changes that live in the template,
- scale rule changes,
- resource changes,
- probe changes,
- command/args changes.

By contrast, some app-level configuration changes do **not** create a new revision, such as secret value updates or traffic-splitting rules. This distinction matters because deployment automation should be explicit about whether the goal is to create a new release or to change application-wide configuration.

### Single vs multiple revision mode

#### Single revision mode

Single revision mode is the default. ACA deploys a new revision, waits until it is ready, and then cuts traffic over. This is the simplest safe mode and is appropriate for most line-of-business APIs and web apps.

#### Multiple revision mode

Multiple revision mode allows more than one active revision at a time. This enables:

- blue/green deployment,
- canary rollout,
- A/B testing,
- manual rollback,
- side-by-side validation.

### Traffic splitting

In multiple revision mode, traffic can be distributed across active revisions. Example:

- revision A: 80%
- revision B: 20%

This is especially useful when performance characteristics or downstream effects are uncertain. Architects should pair traffic splitting with strong observability, because the value is not in the feature itself but in the ability to compare error rate, latency, and resource behavior under real traffic.

### Revision labels

Revision labels provide stable URLs that map to a chosen revision. They are useful for pre-production validation, smoke testing, blue/green slot-like workflows, or partner validation before full traffic movement.

### Blue/green deployment workflow

```text
Current production revision (blue) -----100% traffic-----> users

Deploy new revision (green)
        |
        +--> validate with label / dedicated test path
        |
        +--> shift 0% -> 100% when healthy
        |
        +--> keep old revision for fast rollback
```

Practical sequence:

1. deploy new revision in multiple revision mode,
2. keep traffic at 0% initially,
3. validate through label or controlled test route,
4. move all production traffic to green,
5. deactivate blue after confidence is established.

### Canary deployment workflow

A canary rollout in ACA usually looks like:

1. deploy revision B,
2. send 5% traffic to B,
3. observe error rate, latency, and saturation,
4. move to 20%,
5. move to 50%,
6. move to 100%,
7. deactivate A later.

### Rollbacks

Rollback is operationally simple because the previous revision still exists. In a rollback, you do not rebuild the old image or rerun the pipeline; you move traffic back to the known-good revision. This is one of ACA's biggest operational benefits compared with less structured container platforms.

### Deployment examples

#### Azure CLI example: create or update revision

```bash
az containerapp update \
  --name orders-api \
  --resource-group rg-platform-prod \
  --image acrprod.azurecr.io/orders-api:2026.03.10.1
```

#### Azure CLI example: canary traffic split

```bash
az containerapp ingress traffic set \
  --name orders-api \
  --resource-group rg-platform-prod \
  --revision-weight orders-api--rev-a=90 orders-api--rev-b=10
```

### Recommended deployment patterns

| Pattern | Best fit | Notes |
|---|---|---|
| Single revision | Standard business APIs and low-risk internal services | Lowest operational complexity |
| Blue/green | High-confidence cutover with easy rollback | Great for schema-compatible releases |
| Canary | Performance-sensitive or risky releases | Requires good telemetry and release discipline |
| Label-based validation | Platform teams and shared services | Useful before shifting any public traffic |

### Deployment design recommendations

- Default to single revision mode unless progressive delivery adds real value.
- Use multiple revision mode for shared platforms, critical APIs, or releases with nontrivial risk.
- Separate database migration strategy from revision strategy; ACA revisions do not solve schema compatibility by themselves.
- Keep immutable image tags. Never use `latest` in production pipelines.
- Build deployment automation around the concepts of **deploy**, **validate**, **shift traffic**, and **rollback**.

## 7. Observability and Monitoring

A production ACA platform should treat observability as part of application architecture, not as a post-deployment checkbox. ACA gives you a strong starting point because environments centralize logging and integrate naturally with Azure Monitor.

### Observability surfaces in ACA

ACA exposes several telemetry layers:

- container console logs,
- system logs,
- metrics,
- distributed traces,
- application performance telemetry,
- Dapr sidecar logs and traces.

### Azure Monitor and Log Analytics

The default operational model is to send ACA environment logs to Log Analytics through Azure Monitor. Because the environment is the logging boundary, all apps in the same environment write to the same destination. This makes cross-service diagnostics much easier.

Typical data categories include:

- `ContainerAppConsoleLogs`  
  Application stdout/stderr, including useful startup and runtime messages.

- `ContainerAppSystemLogs`  
  Platform events such as revision provisioning, scaling events, domain binding, mount issues, Dapr component errors, and ingress-related changes.

This distinction is important. Many platform issues never appear in the app logs because the container is not even healthy enough to start normally; they only appear in system logs.

### Metrics

ACA emits metrics that can be explored in Azure Monitor Metrics Explorer. These are useful for:

- request rate,
- response latency,
- CPU/memory usage,
- replica count,
- networking behavior.

Architects should define a standard metric pack for each service class. For example:

- edge APIs: requests, p95 latency, 5xx rate, replica count;
- workers: queue lag, execution count, failure count, CPU, memory;
- jobs: execution duration, retry count, success/failure rate.

### Application Insights

Application Insights is the recommended APM layer for ACA workloads on Azure. It is especially valuable for:

- dependency call tracking,
- distributed traces,
- exception analysis,
- request breakdowns,
- application map,
- performance regression detection.

For Dapr-enabled systems, Application Insights becomes even more useful because service-to-service paths can be traced across microservices rather than inferred from logs.

### Distributed tracing

Distributed tracing in ACA usually comes from one of two patterns:

1. **Application-level OpenTelemetry/Application Insights instrumentation**
2. **Dapr-assisted microservice tracing** when Dapr is enabled and App Insights is configured

An important nuance: enabling the managed OpenTelemetry agent in the environment does not automatically instrument your application code. The application still needs proper instrumentation or an SDK/exporter strategy. The managed agent simplifies export, not observability design.

### Dapr and tracing

If you use Dapr service invocation, pub/sub, or bindings, Dapr contributes useful trace context. This is one of the most practical reasons to adopt Dapr in ACA microservices: communication, retries, and tracing all improve together.

### Container logs

A practical logging standard for ACA apps should include:

- structured JSON logging where possible,
- correlation IDs,
- request IDs,
- tenant or business context where appropriate,
- clear startup-phase log lines,
- dependency health summaries,
- graceful shutdown logs.

Because replicas are ephemeral, logs must assume that local state disappears. Do not treat container-local files as your operational log sink.

### Sample KQL queries

#### Recent console errors

```kusto
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s has "error" or Log_s has "exception"
| project TimeGenerated, ContainerAppName_s, RevisionName_s, Log_s
| order by TimeGenerated desc
```

#### Revision provisioning problems

```kusto
ContainerAppSystemLogs_CL
| where TimeGenerated > ago(24h)
| where Reason_s has "Revision" or Log_s has "provision"
| project TimeGenerated, ContainerAppName_s, RevisionName_s, Reason_s, Log_s
| order by TimeGenerated desc
```

### Alerting model

A good ACA alerting model includes all three of these categories:

1. **Platform alerts**  
   Revision failures, replica count collapse, unhealthy environment conditions.

2. **Application alerts**  
   Error rate, latency, unhandled exceptions, health endpoint failures.

3. **Business alerts**  
   Queue backlog, dropped events, failed processing workflows, tenant-impacting SLA breaches.

### Best practices

- Use one Log Analytics workspace per major operational domain or lifecycle boundary.
- Instrument apps for distributed tracing before you need production debugging.
- Standardize log schemas across services.
- Alert on symptoms users feel: latency, failures, backlog growth, and unavailable revisions.
- Include system logs in dashboards; do not rely only on app logs.
- Build release dashboards that compare the new revision against the previous one during rollout.
- For internal microservice estates, use Application Map or service topology views to reveal dependency hot spots.

### Observability maturity model for ACA

| Level | Characteristics |
|---|---|
| Basic | Console logs only, ad hoc portal troubleshooting |
| Good | Log Analytics + metrics + alerts |
| Strong | Application Insights + distributed tracing + revision-aware dashboards |
| Platform grade | Standard telemetry contracts, SLO dashboards, release validation, business telemetry, automated incident runbooks |

## 8. Security Architecture

ACA security is best understood as a combination of **platform controls**, **identity architecture**, **network design**, and **software supply chain practices**.

### Managed identities

Managed identities should be the default authentication mechanism for ACA apps. Both system-assigned and user-assigned identities are supported.

Use managed identities for:

- Azure Key Vault access,
- Azure SQL access where supported,
- Azure Storage access,
- Service Bus or Event Hubs access,
- Azure Container Registry image pull,
- other Microsoft Entra protected services.

Architectural guidance:

- use **system-assigned identity** for app-specific access when the identity lifecycle should follow the app;
- use **user-assigned identity** when multiple apps share the same least-privilege role set or when identity lifecycle must be decoupled from the app.

### Secret management

ACA supports secrets at the app level. Secrets are not revision-scoped, which is operationally useful: updating a secret does not necessarily imply a new revision. However, storing production secrets directly in the container app resource should not be the primary design for mature platforms.

Recommended hierarchy:

1. **Managed identity instead of a secret**
2. **Key Vault reference**
3. **Direct ACA secret only when necessary**

### Azure Key Vault integration

ACA can retrieve secret values from Azure Key Vault by using a managed identity. This is the recommended pattern for production secrets such as connection strings, third-party API credentials, signing keys, or certificates.

Design rules:

- grant only the specific secret access needed,
- prefer RBAC-based Key Vault access over broad legacy access policies,
- rotate secrets in Key Vault and treat ACA as a consumer, not the authority,
- pair Key Vault with private endpoints where network isolation is required.

### Network isolation

Network isolation in ACA is primarily an environment design exercise. The secure baseline is:

- private or internal environment where feasible,
- customer-managed VNet,
- private endpoints to stateful dependencies,
- controlled egress through NAT Gateway or Azure Firewall if required by policy,
- upstream edge/WAF service for public exposure.

### mTLS and client certificate strategies

ACA supports multiple layers of transport security.

#### Dapr mTLS

If Dapr service invocation is enabled, Dapr automatically uses mTLS for service-to-service communication. This is one of the simplest ways to strengthen east-west security in a microservices estate.

#### Peer-to-peer TLS inside the environment

ACA can encrypt traffic within the environment with platform-managed certificates. This is useful when the environment itself is a security boundary and you want encryption of internal traffic without implementing full application-level TLS everywhere.

#### Client certificate authentication

Ingress can be configured to accept or require client certificates. This is appropriate for B2B APIs, internal enterprise integrations, and regulated workloads where mutual authentication at the boundary is required.

### Dapr security

Dapr is helpful, but it changes the security model. Dapr components are environment-level resources and can be shared or scoped to selected apps. That means architects must treat Dapr components like platform assets:

- scope components only to the apps that need them,
- use managed identities for component access where possible,
- avoid over-broad shared secret stores,
- review Dapr component metadata and secret references like any other privileged configuration.

### Role-based access control

Use Azure RBAC to separate roles such as:

- platform operators who manage environments,
- application deployment pipelines that update container apps,
- security teams that manage policy and diagnostic settings,
- developers with read or deployment access to selected apps only.

A simple but effective model is:

- environment-level ownership for platform team,
- app-level deployment rights for application pipeline identities,
- no human standing access to production secrets,
- separate CI and CD identities.

For image pulls from Azure Container Registry, assign the ACA identity the **AcrPull** role rather than enabling registry admin credentials.

### Supply chain security

A secure ACA platform begins before the image is deployed.

Recommended controls:

- build images in a controlled CI/CD pipeline,
- use unique immutable tags (for example, Git SHA),
- avoid `latest`,
- scan images in ACR,
- track base image freshness,
- minimize image contents,
- prefer trusted base images such as Microsoft Container Registry images for Microsoft stacks where appropriate.

Azure Container Registry with ACR Tasks can help automate builds, including base-image-driven rebuilds. Microsoft Defender for Cloud can scan ACR images for vulnerabilities and surface remediation guidance.

### Image scanning

Defender for Cloud integrates with ACR to scan pushed and imported images and provide vulnerability findings. Operationally, this means the security gate should be **before deployment** whenever possible:

1. build image,
2. scan image,
3. evaluate policy threshold,
4. deploy only if acceptable.

In more advanced platforms, the digest that passed scanning is the same digest promoted to production.

### Recommended secure architecture

```text
Internet / partners / internal clients
                |
                v
+---------------------------------------+
| Front Door / Application Gateway /    |
| API Management (WAF, auth, policy)    |
+---------------------------------------+
                |
                v
+---------------------------------------------------------+
| ACA Environment (customer VNet, preferably internal)    |
|---------------------------------------------------------|
| Apps use managed identities                              |
| Secrets come from Key Vault                              |
| Dapr components scoped only to required apps             |
| Internal TLS / Dapr mTLS as needed                       |
+---------------------------------------------------------+
       |                |                   |
       v                v                   v
  Key Vault PE      SQL / Storage PE    Service Bus / EH
       |
       v
  RBAC / secret rotation

Outbound internet (if needed)
       |
       v
 NAT Gateway or Azure Firewall with explicit allow rules

Image pipeline
       |
       v
 ACR -> Defender scanning -> immutable deployment
```

### Secure-by-default checklist

- [ ] Use a workload profiles environment in a customer VNet for production.
- [ ] Prefer internal environments unless direct public exposure is required.
- [ ] Use managed identity for Azure service access.
- [ ] Use Key Vault references for production secrets.
- [ ] Assign least-privilege roles, including `AcrPull`.
- [ ] Scan container images before promotion.
- [ ] Avoid `latest`; deploy immutable tags or digests.
- [ ] Scope Dapr components narrowly.
- [ ] Use private endpoints for stateful dependencies where possible.
- [ ] Use an edge gateway/WAF for internet-facing systems.
- [ ] Tune probes and revision rollout to avoid accidental self-denial during deployment.

## 9. Storage and State

ACA is optimized for stateless application execution. That does not mean it cannot use storage; it means persistent state should usually live **outside** the replica.

### Ephemeral container storage

ACA supports ephemeral local storage. This is appropriate for:

- temporary files,
- scratch working directories,
- transient decompression,
- short-lived caches,
- intermediate processing artifacts.

However, it is not durable. Data is lost when the container or replica stops.

ACA distinguishes two common ephemeral patterns:

- **container-scoped storage**: tied to one container instance;
- **replica-scoped storage** (similar to `EmptyDir` behavior): shared among containers in the same replica for the life of that replica.

Design consequence: never place business state, durable uploads, or processing checkpoints only on ephemeral storage.

### Azure Files mounting

For persistent shared filesystem semantics, ACA supports Azure Files mounts (SMB and NFS). This is useful when applications require:

- shared file access across replicas,
- mounted configuration or content,
- compatibility with frameworks that expect a filesystem.

Use Azure Files carefully. It is a useful compatibility feature, but it should not become an excuse to avoid cloud-native state design. Many applications perform better and scale more predictably when durable data is modeled in object storage or databases instead of a shared mounted filesystem.

### External data stores

The default persistent-state pattern in ACA is to use external services such as:

- Azure SQL Database,
- Azure Cosmos DB,
- Azure Database for PostgreSQL / MySQL,
- Azure Storage blobs/tables/queues,
- Azure Cache for Redis,
- Service Bus or Event Hubs for durable asynchronous handoff.

### State management patterns

#### Pattern 1: stateless HTTP service

- requests are processed synchronously,
- durable state is stored in a database,
- replicas can come and go freely.

This is the preferred pattern for most APIs.

#### Pattern 2: event-driven worker

- messages represent units of work,
- checkpoint or completion state lives in a durable store,
- worker replicas remain disposable.

This is the preferred pattern for queue processors.

#### Pattern 3: distributed cache or session state

- session or hot data is externalized to Redis or similar,
- web tier remains stateless,
- scale-out becomes straightforward.

#### Pattern 4: filesystem compatibility bridge

- app uses Azure Files temporarily during migration,
- durable state is later moved to more cloud-native stores.

This is common during monolith migrations.

### Dapr state stores

Dapr adds a powerful abstraction for state in ACA. Dapr state stores are pluggable and can use backends such as Azure Blob Storage, Redis, Cosmos DB, SQL-based stores, and others. Dapr state management also supports:

- optimistic concurrency through ETags,
- consistency options,
- bulk and transactional operations in supported backends.

Architecturally, Dapr state stores are useful when you want to standardize application code across environments or swap implementations without rewriting the application. They are less useful when the application already depends heavily on database-specific capabilities and should own those concerns directly.

### Storage decision table

| Need | Best fit |
|---|---|
| Temporary scratch space | Ephemeral container storage |
| Shared but durable file semantics | Azure Files |
| Durable relational data | Azure SQL / PostgreSQL / MySQL |
| Global scale JSON/document state | Cosmos DB |
| Session/cache | Redis |
| Pluggable app-level state abstraction | Dapr state store |
| Durable async work queue | Service Bus / Storage Queue / Kafka/Event Hubs depending on pattern |

### Storage design recommendations

- Keep the app tier stateless wherever possible.
- Treat local storage as disposable.
- Prefer durable external stores over mounted fileshares for business data.
- Use managed identity and private networking for stateful dependencies.
- For migrated monoliths, use Azure Files as a bridge, not a final state architecture unless the workload genuinely requires it.

## 10. Azure Container Apps vs Other Azure Container Platforms

ACA is most useful when selected deliberately rather than as the default answer to “we have containers.” The key comparison is not feature count but **operational model**.

| Platform | Operational model | Strengths | Limitations | Best fit |
|---|---|---|---|---|
| Azure Container Apps | Managed serverless container platform with revisions, autoscaling, ingress, jobs, optional Dapr | Minimal ops, HTTP + event scaling, scale-to-zero, progressive delivery, internal service discovery | No direct Kubernetes API, less platform extensibility than AKS | APIs, microservices, workers, event processing, platform teams avoiding cluster ownership |
| Azure Kubernetes Service | Managed Kubernetes cluster | Full Kubernetes control, ecosystem extensibility, custom controllers, advanced networking and security | Highest operational and platform engineering burden | Enterprise platform engineering, custom operators, service mesh, specialized Kubernetes workloads |
| Azure Container Instances | Simple container execution primitive | Very fast to start, minimal setup, useful as a building block | No full app platform: limited orchestration, no revision model, fewer platform features | One-off jobs, simple isolated containers, plumbing inside larger systems |
| Azure App Service | PaaS for web apps and APIs; can run custom containers | Mature web/app platform, simple developer experience, strong web-centric features | Less event-driven and less container-native as an operational model | Standard web apps and APIs where the container is packaging, not the platform |

### When to use ACA

Use ACA when you need the following combination:

- container packaging,
- horizontal scaling,
- per-service revisions,
- event-driven scale,
- internal service-to-service communication,
- jobs and background workers,
- lower operational overhead than AKS.

ACA is often the best answer for modern application estates that want microservices or containerized APIs but do not need Kubernetes as a product in itself.

### When to use AKS

Use AKS when the platform team needs Kubernetes as an extensible substrate:

- custom CRDs or operators,
- service mesh choice and policy control,
- daemonsets and node agents,
- specialized admission control,
- privileged workloads,
- deep CNI or storage customization,
- existing Kubernetes operating model at scale.

The deciding question is: **Do you need Kubernetes control, or do you only need a place to run containerized applications well?**

### When to use Azure Container Instances

Use ACI when your problem is “run this container” rather than “operate this application.” ACI can be valuable for utility execution, but it is not a substitute for ACA when you need revisions, ingress, scaling, or service topology.

### When to use App Service

Use App Service when:

- your workload is fundamentally a web app or API,
- you want strong PaaS web features,
- event-driven serverless container activation is not central,
- the team does not want to reason about scale rules, revisions, or internal service discovery.

### Architecture decision guidance

Use this simple decision path:

```text
Need direct Kubernetes primitives or deep cluster extensibility?
    -> AKS

Need only simple container execution with minimal app platform features?
    -> ACI

Need standard web/API hosting with strong PaaS features and minimal container concerns?
    -> App Service

Need container-native app platform features, event-driven scaling, revisions, and lower ops?
    -> ACA
```

### Common decision mistakes

- Choosing AKS because “containers imply Kubernetes” even when no team wants to operate it.
- Choosing ACA for workloads that truly need Kubernetes extensions or privileged access.
- Choosing App Service for event-driven workers that benefit from queue-based scale-to-zero.
- Choosing ACI and then rebuilding app-platform features manually.

## 11. Migration Guide: Moving an Existing Application to Azure Container Apps

This section provides a detailed migration path from an existing application to ACA. The goal is not only to “get it running,” but to move it into a production-grade Azure operating model.

### Migration strategy overview

A sound ACA migration usually follows this path:

```text
Assess application
   ->
Containerize
   ->
Create image pipeline
   ->
Create ACA environment
   ->
Deploy first app revision
   ->
Externalize config/state
   ->
Add scaling and observability
   ->
Harden networking and security
   ->
Progressive cutover
```

### Step 1 — Application Assessment

Before writing a Dockerfile, classify the application.

#### Monolith vs microservices

A monolith can run well on ACA if it is stateless enough and can be containerized cleanly. There is no rule that says ACA is only for microservices. However, the migration path differs:

- **Monolith**: start with lift-and-containerize, then progressively split if justified.
- **Microservices**: map services into a shared environment and standardize ingress, identity, and telemetry.

#### Stateful vs stateless

This is usually the decisive factor.

- **Stateless** components are natural ACA candidates.
- **Stateful** workloads can still run on ACA, but only if state is externalized or handled through durable services such as databases, Azure Files, or queue-driven workflows.

#### Dependencies

Create an explicit dependency inventory:

- databases,
- caches,
- file shares,
- message brokers,
- internal APIs,
- identity providers,
- background schedulers,
- certificates and secrets,
- OS-level dependencies,
- startup scripts.

ACA migrations fail most often because the application container starts, but the dependency model was not redesigned.

#### Runtime requirements

Validate the runtime against ACA assumptions:

- Linux `amd64` image available?
- Any need for privileged containers?
- Any dependency on host-level access?
- Any requirement for unsupported probe or networking semantics?
- Any fixed local filesystem assumptions?
- Any long start-up behavior that requires probe tuning?

#### Assessment checklist

| Area | Questions | Migration implication |
|---|---|---|
| Process model | Is the app an HTTP server, worker, scheduler, or mixed workload? | May need split into separate ACA apps/jobs |
| State | Does it persist to local disk or in-memory session? | Externalize state before scale-out |
| Dependencies | Which services must be reachable at startup and runtime? | Drives VNet, DNS, secret, and identity design |
| Background work | Does the web app run jobs after response? | Move to queue + worker/job |
| Startup time | Can the app start in seconds, or does it require heavy warm-up? | Tune probes / consider `minReplicas` |
| OS assumptions | Does it assume Windows or host access? | Might not fit ACA directly |
| Scaling model | Is load request-driven or backlog-driven? | Choose HTTP vs event scaling |
| Security | How are secrets, certs, and credentials handled today? | Replace with managed identity / Key Vault |

#### Assessment outcomes

A strong assessment usually leads to one of these migration shapes:

1. **Direct lift into one ACA app**  
   Best for stateless monoliths or standard APIs.

2. **Split edge from background processing**  
   Web/API becomes one ACA app; background tasks move to worker apps or jobs.

3. **Strangler migration**  
   Existing monolith stays partially intact while new services are introduced in ACA incrementally.

4. **Replatform with adjacent modernization**  
   Session state, filesystem, or credential handling is reworked as part of the container migration.

### Step 2 — Containerization

The first success criterion is a production-quality image, not just a runnable one.

#### Containerization principles

- Use multi-stage builds.
- Run only the compiled/runtime output in the final image.
- Keep the image small and deterministic.
- Make configuration come from environment variables or secrets.
- Expose a clear port.
- Implement health endpoints.
- Do not write durable state to the local container filesystem.

#### .NET Dockerfile example

```dockerfile
# build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY *.sln .
COPY src/MyApi/*.csproj ./src/MyApi/
RUN dotnet restore ./src/MyApi/MyApi.csproj

COPY src/MyApi/. ./src/MyApi/
RUN dotnet publish ./src/MyApi/MyApi.csproj -c Release -o /app/publish /p:UseAppHost=false

# runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app/publish ./

ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "MyApi.dll"]
```

#### Python Dockerfile example

```dockerfile
FROM python:3.12-slim AS base

WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8080
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

#### Node.js Dockerfile example

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY --from=build /app/dist ./dist

ENV PORT=8080
EXPOSE 8080

CMD ["node", "dist/server.js"]
```

#### Containerization pitfalls to fix before ACA deployment

- app binds only to `localhost` instead of `0.0.0.0`;
- app expects a writable persistent filesystem;
- secrets are embedded in config files;
- health endpoints are missing;
- container start command relies on shell behavior that is not portable;
- image uses `latest`;
- one container performs both API traffic and background daemon work with no separation.

### Step 3 — Container Registry Setup

Azure Container Registry should be the default image registry for ACA on Azure.

#### Why ACR

- native Azure integration,
- managed identity for image pull,
- close affinity with ACA,
- controlled supply chain,
- image scanning and promotion workflows,
- ACR Tasks support.

#### Basic setup sequence

```bash
az acr create \
  --resource-group rg-platform-prod \
  --name acrplatformprod \
  --sku Premium
```

Use Premium when you need enterprise features such as geo-replication or stronger performance characteristics for larger images.

#### Build and push flow

```bash
az acr build \
  --registry acrplatformprod \
  --image orders-api:2026.03.10.1 \
  .
```

ACR Tasks are useful when you want Azure-hosted builds and automatic rebuilds on base image updates.

#### CI/CD integration patterns

Common patterns:

- **GitHub Actions** using `azure/container-apps-deploy-action`
- **Azure DevOps** using Azure Container Apps tasks
- **ACR Tasks** for registry-native builds
- custom pipeline invoking Docker/BuildKit and `az containerapp` or IaC deployment

Recommended pipeline structure:

```text
source commit
   ->
build image
   ->
run tests
   ->
scan image
   ->
push immutable tag
   ->
deploy to non-prod ACA
   ->
validate
   ->
promote same image digest to prod
```

### Step 4 — Deploying the Container App

#### Azure CLI example

Create the environment first:

```bash
az containerapp env create \
  --name aca-env-prod \
  --resource-group rg-platform-prod \
  --location eastus \
  --logs-workspace-id <LOG_ANALYTICS_WORKSPACE_ID> \
  --logs-workspace-key <LOG_ANALYTICS_WORKSPACE_KEY>
```

Then create the app:

```bash
az containerapp create \
  --name orders-api \
  --resource-group rg-platform-prod \
  --environment aca-env-prod \
  --image acrplatformprod.azurecr.io/orders-api:2026.03.10.1 \
  --target-port 8080 \
  --ingress external \
  --registry-server acrplatformprod.azurecr.io \
  --min-replicas 1 \
  --max-replicas 5
```

For production, replace registry credentials with managed identity-based pull.

#### Bicep example

Use the current stable `Microsoft.App` API version from the ARM/Bicep reference. The exact API version changes over time.

```bicep
param location string = resourceGroup().location
param envName string = 'aca-env-prod'
param appName string = 'orders-api'
param image string
param workspaceId string

resource env 'Microsoft.App/managedEnvironments@<current-stable-version>' = {
  name: envName
  location: location
  properties: {
    appLogsConfiguration: {
      destination: 'log-analytics'
      logAnalyticsConfiguration: {
        customerId: workspaceId
        sharedKey: '<workspace-key>'
      }
    }
  }
}

resource app 'Microsoft.App/containerApps@<current-stable-version>' = {
  name: appName
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    managedEnvironmentId: env.id
    configuration: {
      activeRevisionsMode: 'Single'
      ingress: {
        external: true
        targetPort: 8080
      }
      registries: [
        {
          server: 'acrplatformprod.azurecr.io'
          identity: 'system'
        }
      ]
    }
    template: {
      containers: [
        {
          name: 'orders-api'
          image: image
          resources: {
            cpu: 0.5
            memory: '1Gi'
          }
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 5
      }
    }
  }
}
```

#### Terraform example

```hcl
resource "azurerm_container_app_environment" "env" {
  name                       = "aca-env-prod"
  location                   = azurerm_resource_group.rg.location
  resource_group_name        = azurerm_resource_group.rg.name
  log_analytics_workspace_id = azurerm_log_analytics_workspace.law.id
}

resource "azurerm_container_app" "orders_api" {
  name                         = "orders-api"
  container_app_environment_id = azurerm_container_app_environment.env.id
  resource_group_name          = azurerm_resource_group.rg.name
  revision_mode                = "Single"

  identity {
    type = "SystemAssigned"
  }

  registry {
    server   = azurerm_container_registry.acr.login_server
    identity = "System"
  }

  ingress {
    external_enabled = true
    target_port      = 8080

    traffic_weight {
      percentage      = 100
      latest_revision = true
    }
  }

  template {
    container {
      name   = "orders-api"
      image  = "${azurerm_container_registry.acr.login_server}/orders-api:2026.03.10.1"
      cpu    = 0.5
      memory = "1Gi"
    }

    min_replicas = 1
    max_replicas = 5
  }
}
```

### Step 5 — Configuring Scaling

#### HTTP scaling example

```bash
az containerapp update \
  --name orders-api \
  --resource-group rg-platform-prod \
  --min-replicas 1 \
  --max-replicas 20 \
  --scale-rule-name http-scale \
  --scale-rule-type http \
  --scale-rule-metadata concurrentRequests=40
```

Use this for synchronous APIs.

#### Event-driven scaling example with Service Bus

```bash
az containerapp update \
  --name invoice-worker \
  --resource-group rg-platform-prod \
  --min-replicas 0 \
  --max-replicas 20 \
  --scale-rule-name sb-invoices \
  --scale-rule-type azure-servicebus \
  --scale-rule-metadata queueName=invoices namespace=sb-prod-01 messageCount=20 \
  --scale-rule-identity system
```

This model is better than a web app spawning background threads after requests complete. The HTTP app should enqueue work and return quickly; the worker app should scale on backlog.

### Step 6 — Networking Configuration

#### Internal services

For microservices that should not be internet-facing:

- deploy them with internal ingress only, or
- disable ingress entirely if they are queue-driven.

Use app-name-based calls or Dapr service invocation for communication inside the environment.

#### Private environments

For enterprise internal systems:

- create the environment with an internal VIP,
- place it in a customer VNet,
- expose it through API Management, Front Door Premium + Private Link, or Application Gateway if north-south control is required.

#### VNet integration

If the app needs Key Vault, SQL, storage, or other private endpoint resources, use a customer VNet at environment creation. Do not defer this decision if private connectivity is likely.

### Step 7 — Observability Setup

At minimum:

1. connect environment logs to Log Analytics,
2. instrument the application with Application Insights or OpenTelemetry,
3. configure health probes,
4. create dashboards for request rate, latency, replica count, failures, and dependency performance,
5. create alerts for failed revisions and backlog growth.

Recommended alert pack:

- 5xx rate above threshold,
- p95 latency above threshold,
- worker queue lag above threshold,
- no healthy replicas,
- revision provisioning failure,
- repeated restart/probe failure.

### Step 8 — Production Hardening

#### Resiliency

- set readiness, liveness, and startup probes explicitly;
- use retries and circuit breakers in code;
- keep at least one warm replica for latency-critical APIs;
- use queue buffering between synchronous edge paths and heavy asynchronous work;
- consider zone-redundant environments and minimum replica count greater than one for critical services;
- build a multi-region design if regional failure is in scope.

#### Security

- managed identity everywhere possible,
- Key Vault references for secrets,
- ACR pull via `AcrPull`,
- internal environments or controlled edge services for sensitive systems,
- private endpoints for stateful dependencies,
- image scanning before promotion.

#### High availability

- keep state outside the replica,
- avoid single-replica critical services,
- use revisions for zero-downtime changes,
- plan subnet size for growth and blue/green overlap,
- ensure data stores have their own HA strategy.

### Recommended migration sequence for a typical enterprise API

1. containerize existing API,
2. move secrets to Key Vault,
3. push image to ACR,
4. create workload profiles ACA environment in a customer VNet,
5. deploy API with internal ingress,
6. connect API Management or Front Door/App Gateway as edge,
7. add Application Insights and Log Analytics,
8. externalize sessions/files,
9. add scale rules and probes,
10. cut traffic gradually using revisions,
11. retire old hosting stack.

### Final migration advice

Do not treat ACA migration as only “move to containers.” The real migration is from a server-centric mindset to an application-platform mindset:

- immutable releases instead of in-place edits,
- replicas instead of pets,
- externalized state instead of local persistence,
- identity-based access instead of embedded secrets,
- event-driven background work instead of process-local schedulers,
- environment topology instead of one-off host configuration.

That mindset shift is what makes ACA successful in production.

## 12. Microservices Architecture with ACA

ACA is particularly well aligned to microservice platforms because it natively supports the four runtime shapes most microservice estates need:

- synchronous APIs,
- event-driven services,
- background workers,
- short-lived jobs.

### Why ACA fits microservices well

ACA offers the key primitives a microservice platform requires without demanding full Kubernetes ownership:

- per-service container packaging,
- per-service revisioning,
- service-to-service communication in one environment,
- event-driven autoscaling,
- Dapr for service invocation, pub/sub, state, and tracing,
- environment-level operational consistency.

### Typical microservices deployment model

```text
+-----------------------------------------------------------+
| ACA Environment                                           |
|-----------------------------------------------------------|
|  edge-api     --> business-api --> data-api               |
|      |                 |               |                  |
|      |                 v               v                  |
|      |             Service Bus      Redis / DB            |
|      |                 |                                  |
|      v                 v                                  |
|   Web/BFF          worker(s)                              |
|                                                           |
| Dapr sidecars optional across selected services           |
+-----------------------------------------------------------+
```

### APIs

Use ACA ingress for public or internal APIs. For a larger enterprise platform, put an upstream API layer in front of ACA for:

- central auth,
- policy enforcement,
- throttling,
- WAF,
- versioning,
- developer portal exposure.

### Event-driven services

ACA works especially well for event-driven services because KEDA allows scale to match message volume rather than fixed infrastructure size. This is valuable for:

- order processing,
- notification dispatch,
- integration workflows,
- data enrichment,
- retry and dead-letter handlers.

### Background workers

Workers should be separate ACA apps when:

- they process queues,
- they perform scheduled internal polling,
- they do CPU-heavy work,
- they should scale independently from the HTTP layer.

This separation is one of the most important microservice design improvements teams can make when migrating from monoliths.

### Dapr in microservices

Dapr becomes attractive when the microservice estate needs:

- service discovery plus retries,
- pub/sub without provider-specific SDK coupling everywhere,
- state store abstractions,
- standardized secrets/config building blocks,
- consistent distributed tracing.

A useful rule is to adopt Dapr **where it removes cross-cutting code**, not everywhere automatically.

### Microservices architecture example

```text
Internet / mobile clients
          |
          v
+------------------------+
| Front Door / APIM      |
+------------------------+
          |
          v
+-----------------------------------------------------------+
| ACA Environment                                           |
|-----------------------------------------------------------|
|  frontend -> catalog-api -> inventory-api                 |
|       |           |              |                        |
|       |           |              +--> SQL / Cosmos DB     |
|       |           +--> cart-api --> Redis                 |
|       |                                                |
|       +--> checkout-api ----> Service Bus ----> order-worker
|                                              \-> email-worker
|                                                           |
| Optional Dapr: service invocation, pub/sub, tracing       |
+-----------------------------------------------------------+
```

### Microservices design guidance in ACA

- Group related services in the same environment when they share network and operational boundaries.
- Keep synchronous call chains short; use messaging to break long critical paths.
- Use separate worker apps for asynchronous processing.
- Adopt Dapr selectively where it improves consistency and reduces glue code.
- Standardize probes, logging, identity, and deployment patterns across all services.

## 13. Enterprise Architecture Patterns

ACA can support several enterprise patterns when the environment and network topology are designed deliberately.

### Pattern 1: API backend pattern

**Use case:** internal or external APIs with a clear north-south boundary.

**Design:**

- Front Door, Application Gateway, or API Management at the edge
- ACA hosting the API services
- private endpoints to databases and Key Vault
- revisions used for progressive rollout

```text
Clients -> Edge gateway/WAF -> ACA API services -> DB / Cache / Key Vault
```

**When to use:** digital channels, partner APIs, internal integration APIs, mobile backends.

### Pattern 2: Event-driven microservices

**Use case:** workloads where systems exchange events instead of synchronous calls for most business operations.

**Design:**

- Service Bus or Event Hubs as the event backbone
- ACA apps for producers and consumers
- KEDA-based scaling for subscribers
- Dapr pub/sub if abstraction and tracing are valuable

```text
Producer API -> Service Bus/Event Hubs -> ACA consumer services -> data stores / downstream APIs
```

**Strengths:** high elasticity, good failure isolation, natural scale-to-zero behavior for infrequent consumers.

### Pattern 3: Streaming workloads

**Use case:** telemetry processing, enrichment, or stream fan-out.

**Design:**

- Event Hubs ingestion
- ACA processors scaling on backlog or lag
- dedicated workload profiles where throughput is stable or heavier
- downstream sinks such as storage, databases, or analytics systems

**Guidance:** partitioning and downstream write capacity matter as much as ACA scaling. ACA is only one part of the streaming system.

### Pattern 4: AI inference workloads

ACA now supports GPU-oriented workload options and can host AI inference APIs or background inference workers. This makes ACA relevant for:

- on-demand inference APIs,
- internal model serving,
- multimodal processing workers,
- AI-enhanced business applications.

**Recommended pattern:**

- API gateway at the edge,
- lightweight orchestrator or API service in ACA,
- inference app on specialized/GPU-capable profile as appropriate,
- queue buffer for burst absorption,
- object storage and vector/search dependencies externalized.

**Architectural caution:** inference images are often large and start-up costs can be high. For latency-sensitive inference, keep warm capacity or use dedicated/specialized profiles rather than relying on pure scale-to-zero.

### Pattern 5: Data processing pipelines

**Use case:** scheduled ETL, reconciliation, file processing, or event-driven transformations.

**Design options:**

- ACA Jobs for finite scheduled or event-driven executions,
- ACA worker apps for continuous queue processing,
- storage + queue + database pattern for durable coordination.

```text
Blob upload / Queue message
        |
        v
ACA Job or Worker
        |
        v
Transform / Validate / Enrich
        |
        +--> SQL / Data Lake / Search / downstream APIs
```

### Pattern 6: Internal enterprise APIs

**Use case:** business systems exposed only to internal clients and networks.

**Design:**

- internal ACA environment in a spoke VNet,
- APIM or Application Gateway in hub/spoke pattern,
- private endpoints to dependencies,
- no public network access on the environment.

This pattern is often the best entry point for regulated enterprises adopting ACA.

### Pattern selection guidance

| Pattern | Primary ACA strengths leveraged |
|---|---|
| API backend | Revisions, ingress, autoscaling, simple ops |
| Event-driven microservices | KEDA scaling, scale-to-zero, Dapr pub/sub |
| Streaming | Elastic workers, profile selection, event triggers |
| AI inference | Specialized compute profiles, container packaging, API + worker mix |
| Data pipeline | Jobs, workers, queue-driven execution |
| Internal enterprise APIs | Internal environments, VNet integration, controlled ingress |

## 14. Cost Model

Cost architecture in ACA is driven by two questions:

1. **What environment model are you using?**
2. **How often do your apps need active replicas or dedicated capacity?**

### Consumption pricing

The consumption model bills primarily for app usage rather than provisioned cluster ownership. This is ideal for:

- bursty workloads,
- low-duty-cycle internal apps,
- queue processors that often sit idle,
- development and test systems.

Scale-to-zero is the biggest economic lever. If no replica is running, usage charges can drop to zero for the app.

### Workload profile pricing

In workload profiles environments, you can also add dedicated profiles. This shifts part of the model from pure per-app usage to profile-instance-based cost. Dedicated profiles are often cost-effective when:

- workload is steady,
- multiple services can efficiently share the same dedicated compute pool,
- specialized hardware or stronger isolation is required,
- predictable capacity matters more than lowest idle cost.

### Scale-to-zero economics

Scale-to-zero can dramatically reduce idle spend, but it is only economically sound if the workload tolerates cold start or if the latency penalty is acceptable.

Good candidates:

- internal tools,
- webhook receivers with tolerant clients,
- low-frequency event processors,
- seasonal or business-hours applications.

Poor candidates:

- ultra-low-latency APIs,
- continuously busy services,
- workloads that need warm caches at all times,
- apps with very slow startup.

### Cost optimization strategies

- Use the built-in consumption profile first for bursty services.
- Use dedicated profiles for predictable steady workloads that can pack efficiently together.
- Separate edge APIs from heavy workers so each can use the best scale model.
- Keep images lean to reduce activation and cold-start overhead.
- Set `minReplicas` above zero only for services that truly need it.
- Review queue thresholds so workers scale based on actual per-replica throughput.
- Consolidate related services into the right number of environments; too many environments create unnecessary overhead.
- For public apps, remember that external requests are billable; health probes are not.

### Practical cost heuristics

| Workload shape | Best cost stance |
|---|---|
| Bursty API | Consumption with `minReplicas` 0 or 1 depending on SLA |
| Always-busy internal API | Consider dedicated profile if several services can share it |
| Infrequent worker | Consumption with event-driven scale-to-zero |
| High-throughput processor | Evaluate dedicated profile economics |
| Large AI inference workload | Specialized profile or dedicated capacity if latency and throughput justify it |

## 15. Operational Best Practices

The following checklist summarizes high-value operating practices for ACA.

### Environment strategy

- [ ] Default to workload profiles environments for new deployments.
- [ ] Separate environments by lifecycle, trust zone, or regional boundary—not by microservice.
- [ ] Size subnets generously if using customer VNets.
- [ ] Design DNS and private connectivity before production cutover.

### Scaling configuration

- [ ] Choose scalers that match the workload model.
- [ ] Benchmark per-replica throughput before setting thresholds.
- [ ] Use `minReplicas` strategically for latency-sensitive services.
- [ ] Keep queue workers idempotent and restart-safe.
- [ ] Tune startup, readiness, and liveness probes explicitly.

### Logging and monitoring

- [ ] Route environment logs to Log Analytics.
- [ ] Instrument apps with Application Insights/OpenTelemetry.
- [ ] Alert on user-facing symptoms and backlog growth.
- [ ] Track revision health during releases.
- [ ] Include system logs in incident dashboards.

### CI/CD

- [ ] Build immutable images with unique tags.
- [ ] Scan images before promotion.
- [ ] Use separate identities for build and deploy.
- [ ] Promote the same image digest through environments.
- [ ] Automate rollback through revision traffic movement.

### Deployment strategies

- [ ] Use single revision mode by default.
- [ ] Use canary or blue/green for higher-risk services.
- [ ] Validate revisions before traffic cutover.
- [ ] Keep old revisions available until production confidence is established.

### Security and networking

- [ ] Prefer managed identity over secrets.
- [ ] Use Key Vault references for production secrets.
- [ ] Use internal environments or private ingress where feasible.
- [ ] Route outbound traffic deliberately if allowlisting is required.
- [ ] Put public workloads behind a proper edge/WAF layer when appropriate.

## 16. Common Pitfalls

ACA is a mature platform, but teams still run into recurring design errors.

### 1. Improper environment design

**Problem:** one environment per service or the wrong environment network model.

**Impact:** excessive sprawl, harder service discovery, duplicated telemetry domains, costly redeployments when networking changes later.

**Fix:** design environment boundaries around trust, lifecycle, region, and operational ownership.

### 2. Networking misconfiguration

**Problem:** building production systems in a managed network when private endpoints, NAT, or Azure Firewall are later required.

**Impact:** forced environment rebuild, downtime risk, DNS confusion.

**Fix:** use a customer VNet from the start when enterprise networking is likely.

### 3. Cold start surprises

**Problem:** assuming scale-to-zero is always free.

**Impact:** poor first-request latency, failed partner webhooks, timeouts on business-hours startup.

**Fix:** keep one warm replica for critical services, reduce image size, tune probes, or pre-warm predictable workloads.

### 4. Revision misuse

**Problem:** using multiple revision mode without a traffic-management discipline.

**Impact:** confusion over active code paths, stale revisions, hard-to-explain performance differences.

**Fix:** use a clear release process and deactivate old revisions intentionally.

### 5. Secret management shortcuts

**Problem:** embedding secrets in ACA config instead of managed identity or Key Vault.

**Impact:** difficult rotation, broader blast radius, poor security posture.

**Fix:** managed identity first, Key Vault second, direct secrets only when necessary.

### 6. Web app doing background processing

**Problem:** an HTTP service continues critical work after returning the response.

**Impact:** scale-in and restarts interrupt the work; behavior becomes nondeterministic.

**Fix:** put durable work onto queues and process it in worker apps or jobs.

### 7. Ignoring probes

**Problem:** default or missing probes do not match app startup behavior.

**Impact:** containers restart during warm-up, unhealthy revisions, rollout delays.

**Fix:** define startup, readiness, and liveness probes explicitly for each service.

### 8. State stored locally

**Problem:** app writes business data to local or replica-scoped storage.

**Impact:** data loss during restart, scaling, or failure.

**Fix:** externalize all durable state.

### 9. Weak observability

**Problem:** relying only on portal inspection or raw console logs.

**Impact:** slow incident response, difficult canary validation, poor MTTR.

**Fix:** use Log Analytics, Application Insights, alerts, and release dashboards.

## 17. Reference Architecture

This section provides complete reference architectures for common ACA deployments.

### Reference Architecture 1: Microservices web app

**Scenario:** public digital application with web frontend, APIs, async workers, and private data services.

```text
Users / Mobile Apps
        |
        v
+-----------------------------+
| Azure Front Door + WAF      |
+-----------------------------+
        |
        v
+--------------------------------------------------------------+
| ACA Environment (workload profiles, customer VNet)           |
|--------------------------------------------------------------|
| web-frontend  ---> bff-api ---> orders-api ---> inventory-api|
|       |               |             |              |          |
|       |               |             |              +--> SQL   |
|       |               |             +--> Service Bus          |
|       |               |                               |       |
|       |               +-------------------------------+       |
|       |                                               v       |
|       +------------------------------------------> workers    |
|                                                              |
| Optional Dapr for service invocation/pubsub/tracing          |
+--------------------------------------------------------------+
        |                         |                    |
        v                         v                    v
  Key Vault PE               Redis / Cache        Log Analytics /
  ACR pull with MI           private access       App Insights
```

**Key design points:**

- front-end and BFF remain HTTP-scaled;
- order processing is buffered through Service Bus;
- workers scale on backlog;
- data services are private;
- revisions enable blue/green or canary for APIs;
- one environment keeps service discovery and telemetry simple.

### Reference Architecture 2: Event-driven processing system

**Scenario:** enterprise event processing platform for ingestion, validation, enrichment, and downstream publication.

```text
Devices / Apps / Source Systems
              |
              v
+-------------------------------+
| Event Hubs / Service Bus      |
+-------------------------------+
              |
              v
+--------------------------------------------------------------+
| ACA Environment                                               |
|--------------------------------------------------------------|
| ingest-validator  ---> enrich-worker ---> publish-worker     |
|      ^                    ^                  ^                |
|      |                    |                  |                |
|   KEDA scale           KEDA scale         KEDA scale          |
|   on backlog           on lag/backlog     on queue depth      |
|                                                              |
| Optional ACA Jobs for replay / reconciliation / backfill     |
+--------------------------------------------------------------+
              |                    |                    |
              v                    v                    v
         Data Lake / Blob      SQL / Cosmos         External APIs
              |
              v
    App Insights / Log Analytics / Alerts
```

**Key design points:**

- apps are purely event-driven; ingress may be disabled;
- `minReplicas` can often be zero;
- checkpoint stores and downstream throughput are first-class architecture concerns;
- jobs handle replay and backfill separately from hot-path processing.

### Reference Architecture 3: Internal enterprise APIs

**Scenario:** internal-only APIs for business systems, integrated with corporate networking.

```text
On-prem applications / internal portals
                 |
          ExpressRoute / VPN
                 |
                 v
+-----------------------------------------------+
| Hub VNet                                       |
| API Management or Application Gateway          |
| Inbound policy, auth, rate limit, WAF/policy   |
+-----------------------------------------------+
                 |
                 v
+---------------------------------------------------------------+
| Spoke VNet                                                     |
| Internal ACA Environment (internal VIP, no public exposure)    |
|---------------------------------------------------------------|
| employee-api   payroll-api   vendor-api   sync-worker          |
+---------------------------------------------------------------+
          |               |               |              |
          v               v               v              v
     Key Vault PE      SQL PE       Storage PE      Service Bus PE
```

**Key design points:**

- no direct internet exposure from ACA;
- corporate ingress is centralized;
- private DNS and network routing are mandatory design elements;
- managed identities + Key Vault eliminate embedded credentials.

### Cross-architecture principles

Across all three reference architectures, the same patterns recur:

1. **Environment as boundary**  
   Related services share an environment only when network and operational boundaries align.

2. **Externalized state**  
   Durable state lives outside replicas.

3. **Workload separation**  
   HTTP edge, async workers, and jobs are separate deployment units.

4. **Identity over secrets**  
   Managed identity is the default access method.

5. **Traffic-aware deployment**  
   Revisions and traffic splitting reduce cutover risk.

6. **Observability from day one**  
   Logs, metrics, and traces are part of the architecture.

### Recommended baseline reference stack

For many production estates, the best baseline architecture is:

- **ACA workload profiles environment**
- **customer VNet**
- **internal services by default**
- **Front Door/APIM/Application Gateway for north-south routing**
- **ACR with immutable image tags**
- **managed identity**
- **Key Vault references**
- **Log Analytics + Application Insights**
- **queue-driven async processing**
- **revisions for safe rollout**
- **multi-region only when business continuity requires it**

That baseline captures the main value proposition of ACA: a container-native application platform with strong runtime features and far less operational surface area than a self-managed Kubernetes estate.

## References

The following official sources informed this whitepaper. They are listed to provide provenance and to help readers map sections of the paper back to product documentation and upstream project documentation.

### Microsoft Learn: Azure Container Apps

- Azure Container Apps overview
- Azure Container Apps environments
- Workload profiles in Azure Container Apps
- Consumption-only environment type in Azure Container Apps
- Compute and billing structures in Azure Container Apps
- Azure Container Apps plan types
- Billing in Azure Container Apps
- Networking in Azure Container Apps environment
- Virtual network configuration for Azure Container Apps
- Communicate between apps in Azure Container Apps
- Ingress in Azure Container Apps
- Configure ingress settings on an environment
- Use private endpoints with Azure Container Apps
- Set scaling rules in Azure Container Apps
- Revisions in Azure Container Apps
- Health probes in Azure Container Apps
- Log monitoring, application logging, observability, and OpenTelemetry in Azure Container Apps
- Managed identities in Azure Container Apps
- Manage secrets in Azure Container Apps
- Dapr overview, Dapr components, and Dapr state/pattern documentation for ACA
- Storage mounts and Azure Files in Azure Container Apps
- Jobs in Azure Container Apps
- Reliability in Azure Container Apps
- AI integration with Azure Container Apps

### Microsoft Learn: Related Azure services

- Azure Container Registry and ACR Tasks
- Microsoft Defender for Cloud / Defender for Containers / ACR image scanning
- Azure Monitor, Log Analytics, Application Insights
- Azure API Management private networking
- Azure Front Door with Private Link patterns
- Azure Architecture Center guidance for microservices with Azure Container Apps
- Azure Well-Architected guidance for Azure Container Apps

### Upstream official project documentation

- Kubernetes concepts and cluster architecture
- KEDA documentation
- Dapr documentation
- Envoy documentation
