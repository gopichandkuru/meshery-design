# CloudNative Application Deployment Architecture

Original Meshery Design export downloaded from **Meshery Playground (Kanvas Designer)**.

- **File:** `CloudNative_Application_Deployment_Architecture.yml`
- **File Size:** `74,788` bytes (`2,609` lines)
- **Design ID:** `87353ce1-ea34-4644-b498-af2686d623dc`
- **Schema Version:** `designs.meshery.io/v1beta3`
- **Exported Design Version:** `0.0.6` *(Meshery Cloud public metadata page shows `0.0.7`)*
- **Technology Metadata (Meshery Cloud):** `kubernetes`
- **Visibility (Meshery Cloud):** `public`
- **Official Meshery Catalog Status:** Not published (`0 Published Designs` on profile; searching `meshery.io/catalog/designs/` returns `No designs match`).
- **Meshery Cloud Public URL:** https://cloud.meshery.io/catalog/content/design/cloudnative-application-deployment-architecture-87353ce1-ea34-4644-b498-af2686d623dc
- **Playground Kanvas URL:** https://playground.meshery.io/extension/meshmap?mode=design&design=87353ce1-ea34-4644-b498-af2686d623dc

## Components (13)

| # | Kind | Display Name | Kubernetes Model Version | Component Config in Export |
|---|---|---|---|---|
| 1 | `Namespace` | `namespace-jg` | `v1.38.0-rc.1` | `metadata.namespace: default` |
| 2 | `Ingress` | `ingress-pl` | `v1.38.0-rc.1` | `metadata.namespace: default` |
| 3 | `IngressClass` | `ingress-class-td` | `v1.38.0-rc.1` | `spec: {}` |
| 4 | `Service` | `service-bu` | `v1.38.0-rc.1` | `metadata.namespace: default` |
| 5 | `Service` | `service-yy` | `v1.38.0-rc.1` | `metadata.namespace: default` |
| 6 | `Service` | `service-db` | `v1.38.0-rc.1` | `metadata.namespace: default` |
| 7 | `Namespace` | `default` | *(implicit)* | *(none)* |
| 8 | `Deployment` | `deployment-qt` | `v1.38.0-rc.1` | `metadata.namespace: default`, `spec: {}` |
| 9 | `Deployment` | `deployment-on` | `v1.38.0-rc.1` | `metadata.namespace: default`, `spec: {}` |
| 10 | `ConfigMap` | `config-map-bm` | `v1.38.0-rc.1` | `metadata.namespace: default` |
| 11 | `Secret` | `secret-dy` | `v1.38.0-rc.1` | `metadata.namespace: default` *(no credentials/data)* |
| 12 | `StatefulSet` | `stateful-set-kh` | `v1.38.0-rc.1` | `metadata.namespace: default`, `spec: {}` |
| 13 | `PersistentVolumeClaim` | `persistent-volume-claim-ac` | `v1.38.0-rc.1` | `metadata.namespace: default` |

## Relationships (23 Approved)

| Kind / Type / SubType | Count | Details |
|---|---|---|
| `edge` / `non-binding` / `network` (`approved`) | `12` | Connects `service-bu`, `service-yy`, and `service-db` to `deployment-qt` and `deployment-on` |
| `edge` / `non-binding` / `reference` (`approved`) | `1` | Connects `persistent-volume-claim-ac` → `stateful-set-kh` |
| `hierarchical` / `parent` / `inventory` (`approved`) | `10` | Groups `Ingress`, `Service` (×3), `Deployment` (×2), `ConfigMap`, `Secret`, `StatefulSet`, and `PersistentVolumeClaim` under `Namespace(default)` |

## Validation & Deployment Status

- **File Integrity & Structure Parsing:** Verified locally (`74,788` bytes, `2,609` lines, `13` components, `23` relationships, `0` sensitive credential strings detected).
- **Meshery UI Validation (`Actions > Validate`):** **Blocked on Playground Kanvas direct route** — opening `playground.meshery.io/extension/meshmap?mode=design&design=87353ce1-ea34-4644-b498-af2686d623dc` returned **`Authorization Required` / `Missing requisite key` (`View Extensions`)** for Org `Meshery` with role `meshmap`.
- **Kubernetes Cluster Deployment:** Not deployed to a live cluster (this is a visual/structural architecture reference export with placeholder specs `spec: {}`).

## Security Note

A keyword scan across all `2,609` lines (`password`, `apikey`, `api_key`, `bearer`, `ghp_`, `gho_`, `token`, `stringData`) returned **zero matches**. No real credentials or secrets are included.
