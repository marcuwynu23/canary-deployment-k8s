# Kubernetes Canary Deployment Sample

This repository contains a simple, visual, and fully-functional example of a **Canary Deployment** on Kubernetes using your custom container images.

A Canary deployment is a release strategy that minimizes risk by slowly rolling out the new version to a small subset of users (the "canary") before deploying it to the entire infrastructure.

- **Stable** (v1) is the currently running version (3 replicas).
- **Canary** (v2) is the new version being tested (1 replica).
- A **Service** routes traffic to both environments based on shared labels, achieving a 75% / 25% traffic split.

### What is a Canary Deployment?
In a Canary deployment, a small percentage of users are routed to a new release (v2) while the majority continue to use the stable version (v1). This allows DevOps/SRE teams to monitor telemetry, error rates, and system resources of the new release under real-world traffic. If the canary environment behaves correctly, the deployment is promoted (scaled up to 100% of traffic). If issues are detected, traffic is immediately redirected away from the canary, impacting only a tiny fraction of users.

### Key Use Cases
* **Risk Minimization**: Safely test changes on a real audience with minimal impact if something fails.
* **Performance Testing**: Measure load times, resource utilization (CPU/memory), and memory leaks under actual production load before full rollout.
* **A/B Testing & Gating**: Route traffic to new features to collect user engagement statistics and feedback.

### Real-world Adoption
Canary releases are extremely popular among high-scale web platforms:
* **Facebook (Meta)**: Facebook deploys changes progressively using a multi-tier canary strategy, rolling out new code first to internal employees, then to 1% of the public, and gradually to all regions.
* **Google**: Routinely uses progressive rollouts to update services across its global network, verifying service-level indicators (SLIs) at each stage.
* **Netflix**: Combines canary deployments with automated canary analysis (ACA) using Spinnaker to compare canary cluster metrics against stable baseline metrics.
* **Spotify**: Employs canary deployments to safely run feature flags and A/B test new features on limited user segments.

---

## Architecture Overview

This project uses the following images:
- **Backend API**: `ghcr.io/marcuwynu23/express-typescript-sample:latest` (running on port `3000`)
- **Frontend App**: `ghcr.io/marcuwynu23/vite-app-sample:latest` (running on port `80`)

```mermaid
graph TD
    %% Styling with solid backgrounds and high-contrast text
    classDef client fill:#722ed1,color:#fff,stroke:#3f1268,stroke-width:2px;
    classDef router fill:#faad14,color:#000,stroke:#d48806,stroke-width:2px;
    classDef stableEnv fill:#1890ff,color:#fff,stroke:#096dd9,stroke-width:2px;
    classDef canaryEnv fill:#fadb14,color:#000,stroke:#d4b106,stroke-width:2px;

    %% Nodes
    Client[User / Client]:::client
    F_Service[frontend-active-service<br/>NodePort: 30080]:::router
    B_Service[backend-active-service<br/>ClusterIP: 3000]:::router
    
    subgraph Stable Environment [Stable Environment - Active v1]
        F_Stable[frontend-stable<br/>Deployment - Port 80]:::stableEnv
        B_Stable[backend-stable<br/>Deployment - Port 3000]:::stableEnv
    end

    subgraph Canary Environment [Canary Environment - Standby v2]
        F_Canary[frontend-canary<br/>Deployment - Port 80]:::canaryEnv
        B_Canary[backend-canary<br/>Deployment - Port 3000]:::canaryEnv
    end

    %% Connections
    Client -->|Access Web App| F_Service
    
    F_Service ==>|75% Traffic / Selector: app=frontend| F_Stable
    F_Service -->|25% Traffic / Selector: app=frontend| F_Canary
    
    F_Stable -->|API Calls| B_Service
    F_Canary -->|API Calls| B_Service

    B_Service ==>|75% Traffic / Selector: app=backend| B_Stable
    B_Service -->|25% Traffic / Selector: app=backend| B_Canary

    %% Link styles for visual clarity
    linkStyle 1 stroke:#1890ff,stroke-width:3px;
    linkStyle 2 stroke:#faad14,stroke-width:2px,stroke-dasharray: 5 5;
    linkStyle 5 stroke:#1890ff,stroke-width:3px;
    linkStyle 6 stroke:#faad14,stroke-width:2px,stroke-dasharray: 5 5;
```

---

## Step-by-Step Guide

### 1. Deploy the Stable (v1) Environment

First, apply the Stable deployments and the active services:

```bash
# Deploy the Stable (v1) environment deployments (3 replicas)
kubectl apply -f stable/

# Deploy the active services (initially pointing only to Stable as Canary is not yet running)
kubectl apply -f services/
```

Check the status of the pods:
```bash
kubectl get pods -l app=frontend
kubectl get pods -l app=backend
```

### 2. Verify and Access Stable

Access the frontend application via NodePort `30080` (e.g. `http://localhost:30080` or `http://<minikube-ip>:30080`). You should see the application styled in **Blue** representing the stable environment.

### 3. Deploy the Canary (v2) Environment

Now, deploy the Canary version of your application. Note that since the active services selector targets `app: frontend` and `app: backend`, the canary pods will immediately start receiving a fraction of the traffic (1 out of 4 requests, i.e., 25%).

```bash
# Deploy the Canary (v2) environment (1 replica)
kubectl apply -f canary/
```

Validate that the Canary pods are running:
```bash
kubectl get pods -l version=canary
```

### 4. Verify Traffic Distribution

Refresh your browser or run a loop of curl requests:

```bash
# Run a request loop to observe traffic distribution
for i in {1..10}; do curl -s http://localhost:30080 | grep -o "stable\|canary"; done
```

You will notice approximately 25% of the responses returning **Canary** (with the gold/yellow visual theme) and 75% returning **Stable** (with the blue theme).

### 5. Promote the Canary (Rollout to 100%)

Once you have verified that the Canary deployment is healthy and stable, you can promote it to 100% of production.

To promote, perform a rolling update on the Stable deployment to update its version to the new configuration:

```bash
# Update stable deployments to use the new version's properties
kubectl set env deployment/backend-stable VERSION=stable-promoted APP_COLOR=gold
kubectl set env deployment/frontend-stable VERSION=stable-promoted APP_COLOR=gold
```

Finally, clean up the canary deployment:
```bash
# Delete the canary resources
kubectl delete -f canary/
```

### 6. Rollback (If needed)

If you detect any issues with the Canary release, you can rollback immediately by deleting the canary deployment, removing it from the active services:

```bash
# Delete the Canary (v2) environment
kubectl delete -f canary/
```

Traffic will instantly route 100% back to the Stable environment with no downtime.
