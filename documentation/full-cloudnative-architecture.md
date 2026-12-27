# Full Cloud-Native Application Deployment Architecture

## Overview

`CloudNative Application Deployment Architecture` (`87353ce1-ea34-4644-b498-af2686d623dc`) is a **13-component, 23-relationship** multi-tier Kubernetes reference architecture built in **Meshery Playground (Kanvas Designer)** and stored as a **public** design on Meshery Cloud (`technology: kubernetes`, version `0.0.7`).

This document accurately reflects the **exported YAML (`CloudNative_Application_Deployment_Architecture.yml`, `74,788` bytes, `v0.0.6`)**.

## Relationship Topology (From Export)

```mermaid
flowchart TD
    subgraph NS["Namespace: default (hierarchical inventory parent)"]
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

## Export Analysis vs. Meshery Cloud Metadata

| Field | Meshery Cloud Public Page | Exported YAML File |
|---|---|---|
| Name | `CloudNative Application Deployment Architecture` | `CloudNative Application Deployment Architecture` |
| Design ID | `87353ce1-ea34-4644-b498-af2686d623dc` | `87353ce1-ea34-4644-b498-af2686d623dc` |
| Version | `0.0.7` | `0.0.6` |
| Schema | — | `designs.meshery.io/v1beta3` |
| Technology | `kubernetes` | `kubernetes` (`v1.38.0-rc.1`) |
| Components | — | `13` |
| Relationships | — | `23` (`12` network, `1` reference, `10` inventory) |

## Observed Notes & Honest Caveats

1. **Structural Skeleton:** The exported component specs are currently empty placeholders (`spec: {}`, `metadata.namespace: default`). Fill in container images, ports, Ingress rules, selectors, volume claims, and secret placeholders (via secure secret management) before applying to a live Kubernetes cluster.
2. **Duplicate Network Edges:** The export contains two identical sets of 6 `Service -> Deployment` network edges (`12` total).
3. **Standalone `Namespace` & `IngressClass`:** `namespace-jg` and `ingress-class-td` are present on the canvas without outgoing hierarchical/reference edges in the export.
4. **Playground Authorization Error Diagnosed:** Opening `https://playground.meshery.io/extension/meshmap?mode=design&design=87353ce1-ea34-4644-b498-af2686d623dc` under Organization **`Meshery`** (role `meshmap`) returns:
   - `Oops! You don't have the required permissions to access this page.`
   - `Authorization Required` — `Missing requisite key` — **`View Extensions`** (`Extensibility`, `Extensions`).
   - Meanwhile, **`Configuration > Designs`** loads normally without this error, and the sidebar lists `Extensions` as locked/disabled while `Kanvas` is enabled.
5. **Meshery Catalog Status:** Although visibility is **`public`** on Meshery Cloud, the design is **not yet published** to the official [Meshery Catalog](https://meshery.io/catalog/designs/) (`0 Published Designs` on profile; Catalog search returns `No designs match`).

## Evidence Screenshots

- Public Meshery Cloud Design Page: [`../screenshots/full-design-cloud-page.png`](../screenshots/full-design-cloud-page.png)
- Both Designs on Meshery Cloud Profile: [`../screenshots/meshery-cloud-both-designs.png`](../screenshots/meshery-cloud-both-designs.png)
- Kanvas Authorization Error Diagnosis: [`../screenshots/kanvas-auth-error-diagnosis.png`](../screenshots/kanvas-auth-error-diagnosis.png)
- Catalog Search Status (`No designs match`): [`../screenshots/catalog-search-status.png`](../screenshots/catalog-search-status.png)
