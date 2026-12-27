# Meshery Designs — Cloud-Native Kubernetes Architectures

This repository stores my genuine **Meshery Designs**, architecture documentation, validation results, screenshots, and diagnostic evidence created in **Meshery Playground** (`https://playground.meshery.io/`) for the **LFX Mentorship — Meshery (2026 Term 3)** prerequisites.

> **Important Profile Note:** Both designs and earned badges belong to my **Meshery Cloud** profile:
> **[Gopi Chand (`6729cfd3-2451-489b-8c7f-effa139275a5`)](https://cloud.meshery.io/user/6729cfd3-2451-489b-8c7f-effa139275a5)**.

## Designs Included (Comparison)

| Attribute | Full Multi-Tier Architecture | Validated Starter WebApp |
|---|---|---|
| **Name** | `CloudNative Application Deployment Architecture` | `GopiChand-CloudNative-WebApp` |
| **Design ID** | `87353ce1-ea34-4644-b498-af2686d623dc` | `962713b3-329f-41ee-94ed-dec4e76327e5` |
| **Export File** | [`CloudNative_Application_Deployment_Architecture.yml`](designs/cloudnative-application-deployment/CloudNative_Application_Deployment_Architecture.yml) | [`GopiChand-CloudNative-WebApp.yml`](designs/cloudnative-webapp/GopiChand-CloudNative-WebApp.yml) |
| **File Size / Lines** | `74,788` bytes / `2,609` lines | `15,723` bytes / `565` lines |
| **Schema Version** | `designs.meshery.io/v1beta3` | `designs.meshery.io/v1beta3` |
| **Export / Cloud Version** | `0.0.6` export / `0.0.7` Cloud page | `0.0.10` export / `0.0.13` Cloud page |
| **Technology Metadata** | `kubernetes` | `kubernetes` |
| **Visibility** | **`public`** (Meshery Cloud) | `private` (Meshery Cloud) |
| **Components** | **`13`** (`Namespace` ×2, `Ingress`, `IngressClass`, `Service` ×3, `Deployment` ×2, `ConfigMap`, `Secret`, `StatefulSet`, `PersistentVolumeClaim`) | **`5`** (`Namespace`, `Deployment`, `Container`, `Service`, `ConfigMap`) |
| **Relationships** | **`23`** approved (`12` network, `1` reference, `10` inventory) | **`3`** approved (`1` alias, `1` network, `1` annotation) |
| **File Structure / Secret Scan** | Verified (`0` sensitive credential strings) | Verified (`0` sensitive credential strings) |
| **Meshery UI Validation** | Blocked on direct Kanvas URL (`Missing requisite key: View Extensions`) | **PASSED — `0 errors`** (`No validation errors.`) |
| **Official Catalog Status** | Public on Meshery Cloud; **not yet published** on `meshery.io/catalog` | Private; not published |
| **Live Cluster Deployment** | Not deployed (structural reference export) | Not deployed |
| **Links** | [Meshery Cloud Page](https://cloud.meshery.io/catalog/content/design/cloudnative-application-deployment-architecture-87353ce1-ea34-4644-b498-af2686d623dc) · [Playground URL](https://playground.meshery.io/extension/meshmap?mode=design&design=87353ce1-ea34-4644-b498-af2686d623dc) | [Meshery Cloud Page](https://cloud.meshery.io/catalog/content/design/gopichand-cloudnative-webapp-962713b3-329f-41ee-94ed-dec4e76327e5) · [Playground URL](https://playground.meshery.io/extension/meshmap?mode=design&design=962713b3-329f-41ee-94ed-dec4e76327e5) |

## Architecture Diagrams

### 1. Full Multi-Tier Architecture (`CloudNative Application Deployment Architecture`)
Detailed export analysis: [`documentation/full-cloudnative-architecture.md`](documentation/full-cloudnative-architecture.md) and [`designs/cloudnative-application-deployment/README.md`](designs/cloudnative-application-deployment/README.md).

```mermaid
flowchart TD
    subgraph NS["Namespace: default"]
        Ingress["Ingress (ingress-pl)"]
        SvcBU["Service (service-bu)"]
        SvcYY["Service (service-yy)"]
        SvcDB["Service (service-db)"]
        DepQT["Deployment (deployment-qt)"]
        DepON["Deployment (deployment-on)"]
        CM["ConfigMap (config-map-bm)"]
        Sec["Secret (secret-dy)"]
        STS["StatefulSet (stateful-set-kh)"]
        PVC["PersistentVolumeClaim (persistent-volume-claim-ac)"]
    end

    IC["IngressClass (ingress-class-td)"]
    NS2["Namespace (namespace-jg)"]

    SvcBU -->|network edge| DepQT
    SvcBU -->|network edge| DepON
    SvcYY -->|network edge| DepQT
    SvcYY -->|network edge| DepON
    SvcDB -->|network edge| DepQT
    SvcDB -->|network edge| DepON
    PVC -->|reference edge| STS
```

### 2. Validated Starter WebApp (`GopiChand-CloudNative-WebApp`)
Detailed analysis: [`documentation/architecture.md`](documentation/architecture.md) and [`designs/cloudnative-webapp/README.md`](designs/cloudnative-webapp/README.md).

```mermaid
flowchart TD
    Service["Service (service-by)"] -->|Network Edge| Deployment["Deployment (deployment-oo: nginx:alpine, 3 replicas)"]
    Deployment -->|Hierarchical Alias| Container["Container (web, port 80)"]
    ConfigMap["ConfigMap (config-map-nj)"] -.->|Edge Annotation| Deployment
    Namespace["Namespace (default)"] --- Deployment
```

## Earned Badges (Meshery Cloud Profile)

Both badges are verified on [`Gopi Chand` (`6729cfd3-2451-489b-8c7f-effa139275a5`)](https://cloud.meshery.io/user/6729cfd3-2451-489b-8c7f-effa139275a5?tab=badges) *(no award dates are displayed by Meshery Cloud)*:

1. **First Design (`Design Pioneer`):** [View badge](https://cloud.meshery.io/user/6729cfd3-2451-489b-8c7f-effa139275a5?tab=badges&badge=first-design)
2. **Certified Meshery Contributor (`certified-meshery-contributor`):** [View badge](https://cloud.meshery.io/user/6729cfd3-2451-489b-8c7f-effa139275a5?tab=badges&badge=certified-meshery-contributor)

![Verified Meshery Badges](screenshots/meshery-badges-verified.png)

## Genuine Evidence Screenshots

### Both Designs on Meshery Cloud
![Both Designs on Meshery Cloud](screenshots/meshery-cloud-both-designs.png)

### Full Architecture Public Page (Meshery Cloud)
![Full Design Public Page](screenshots/full-design-cloud-page.png)

### Starter Design — Kanvas Canvas & Validation (`0 errors`)
![Kanvas Validation Passed](screenshots/validation-passed.png)
![Kanvas Design](screenshots/kanvas-design.png)

### Authorization Error Diagnosis (Direct Kanvas Route)
Opening `playground.meshery.io/extension/meshmap?mode=design&design=87353ce1-ea34-4644-b498-af2686d623dc` under Organization **`Meshery`** (role `meshmap`) returns **`Authorization Required` — `Missing requisite key` (`View Extensions`)**:
![Kanvas Auth Error Diagnosis](screenshots/kanvas-auth-error-diagnosis.png)

### Official Meshery Catalog Search (`No designs match`)
![Catalog Search Status](screenshots/catalog-search-status.png)

## How to Import Either Design into Meshery

### Option 1: Meshery UI / Playground
1. Open [Meshery Playground](https://playground.meshery.io/) (or a local Meshery instance).
2. Navigate to **Configuration > Designs**.
3. Click **Import Design** and upload either YAML file:
   - `designs/cloudnative-application-deployment/CloudNative_Application_Deployment_Architecture.yml`
   - `designs/cloudnative-webapp/GopiChand-CloudNative-WebApp.yml`
4. Open the imported design in **Kanvas Designer** or run **Action > Validate Design**.

### Option 2: `mesheryctl` CLI
```bash
mesheryctl design import -f designs/cloudnative-application-deployment/CloudNative_Application_Deployment_Architecture.yml -n "CloudNative Application Deployment Architecture"
mesheryctl design import -f designs/cloudnative-webapp/GopiChand-CloudNative-WebApp.yml -n "GopiChand-CloudNative-WebApp"
```

## Repository Structure

```text
meshery-design/
├── README.md
├── LICENSE
├── designs/
│   ├── cloudnative-application-deployment/
│   │   ├── CloudNative_Application_Deployment_Architecture.yml
│   │   └── README.md
│   └── cloudnative-webapp/
│       ├── GopiChand-CloudNative-WebApp.yml
│       └── README.md
├── documentation/
│   ├── architecture.md
│   └── full-cloudnative-architecture.md
└── screenshots/
    ├── catalog-search-status.png
    ├── design-details.png
    ├── first-design-badge.png
    ├── full-design-cloud-page.png
    ├── kanvas-auth-error-diagnosis.png
    ├── kanvas-design.png
    ├── meshery-badges-verified.png
    ├── meshery-badges.png
    ├── meshery-cloud-both-designs.png
    ├── meshery-cloud-designs.png
    └── validation-passed.png
```
