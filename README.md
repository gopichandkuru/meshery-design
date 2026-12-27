# Meshery Design — Cloud-Native Web Application Architecture

This repository stores my **Meshery Designs**, architecture documentation, validation results, and evidence created in the **Meshery Playground** (`https://playground.meshery.io/`) as part of the **LFX Mentorship — Meshery (2026 Term 3)** prerequisites.

## Design Overview

- **Design Name:** `GopiChand-CloudNative-WebApp`
- **Design Version:** `0.0.10` (`designs.meshery.io/v1beta3`)
- **Playground URL:** [Open in Meshery Playground](https://playground.meshery.io/extension/meshmap?mode=design&design=962713b3-329f-41ee-94ed-dec4e76327e5)
- **Original Export:** [`designs/cloudnative-webapp/GopiChand-CloudNative-WebApp.yml`](designs/cloudnative-webapp/GopiChand-CloudNative-WebApp.yml)
- **Meshery Cloud Profile:** [Gopi Chand on Meshery Cloud](https://cloud.meshery.io/user/6729cfd3-2451-489b-8c7f-effa139275a5)
- **Public Design on Meshery Cloud:** `CloudNative Application Deployment Architecture` (listed under [Meshery Cloud Designs](https://cloud.meshery.io/user/6729cfd3-2451-489b-8c7f-effa139275a5))

## Architecture

```mermaid
flowchart TD
    Service["Kubernetes Service"] -->|Network Edge| Deployment["Kubernetes Deployment (nginx:alpine, 3 replicas)"]
    Deployment -->|Hierarchical Alias| Container["Container (web, port 80)"]
    ConfigMap["Kubernetes ConfigMap"] -.->|Edge Annotation| Deployment
    Namespace["Kubernetes Namespace (default)"] --- Deployment
```

See [`documentation/architecture.md`](documentation/architecture.md) for component roles, relationship types, and suggested next refinements.

## Components Included

The exported Meshery Design contains **5 Kubernetes components**, **0 annotations**, and **3 approved relationships**:

| Kind | Display Name | Notes |
|---|---|---|
| `Namespace` | Kubernetes Namespace | Targets `default` namespace |
| `Deployment` | `deployment-oo` | `apps/v1` Deployment running `nginx:alpine` (3 replicas, port `80/TCP`) |
| `Container` | `web` | Aliased container inside the Deployment template |
| `Service` | Kubernetes Service | Exposes the web workload |
| `ConfigMap` | `config-map-nj` | Connected via edge annotation |

## Validation Results

Validated directly inside **Kanvas Designer** (`Actions > Validate`):

- **Summary:** `5 components and 0 annotations`
- **Errors:** `0 errors`
- **Message:** `No validation errors.`

![Validation Passed](screenshots/validation-passed.png)

## Screenshots

### Kanvas Designer Canvas
![Kanvas Design](screenshots/kanvas-design.png)

### Design Details
![Design Details](screenshots/design-details.png)

### Layer5 / Meshery Badges Earned
- **Design Pioneer (`first-design`):** [View badge](https://cloud.meshery.io/user/6729cfd3-2451-489b-8c7f-effa139275a5?tab=badges&badge=first-design)
- **Certified Meshery Contributor (`certified-meshery-contributor`):** [View badge](https://cloud.meshery.io/user/6729cfd3-2451-489b-8c7f-effa139275a5?tab=badges&badge=certified-meshery-contributor)

![Meshery Badges](screenshots/meshery-badges.png)

## How to Import into Meshery

### Option 1: Meshery UI / Playground
1. Open [Meshery Playground](https://playground.meshery.io/) (or your local Meshery instance).
2. Navigate to **Configuration > Designs**.
3. Click **Import Design** and upload `designs/cloudnative-webapp/GopiChand-CloudNative-WebApp.yml`.
4. Open the design in **Kanvas Designer** or run **Action > Validate Design**.

### Option 2: `mesheryctl` CLI
```bash
mesheryctl design import -f designs/cloudnative-webapp/GopiChand-CloudNative-WebApp.yml -n "GopiChand-CloudNative-WebApp"
mesheryctl design view "GopiChand-CloudNative-WebApp"
```

## Repository Structure

```text
meshery-design/
├── README.md
├── LICENSE
├── designs/
│   └── cloudnative-webapp/
│       ├── GopiChand-CloudNative-WebApp.yml
│       └── README.md
├── documentation/
│   └── architecture.md
└── screenshots/
    ├── kanvas-design.png
    ├── validation-passed.png
    ├── design-details.png
    ├── meshery-badges.png
    ├── first-design-badge.png
    └── meshery-cloud-designs.png
```
