# Architecture Documentation

## Purpose

This design demonstrates a beginner-friendly, schema-valid **Kubernetes web application deployment** built and validated in **Meshery Playground** using **Kanvas Designer**.

## Components

1. **Namespace (`default`)** — Logical Kubernetes scope for the workload.
2. **Deployment (`deployment-oo`, `apps/v1`)** — Manages `3` replicas of the `nginx:alpine` container image with container port `80/TCP` labeled `app: web`.
3. **Container (`web`)** — Represented explicitly in Meshery via a hierarchical alias relationship to `spec.template.spec.containers[0]` of the Deployment.
4. **Service** — Represents network exposure for the Deployment workload.
5. **ConfigMap (`config-map-nj`)** — Holds non-sensitive application configuration.

## Relationships

The exported `designs.meshery.io/v1beta3` document defines **3 approved Meshery relationships**:

| Relationship Kind | Type / SubType | Role |
|---|---|---|
| Hierarchical | `parent` / `alias` | Links the `Container` node to `Deployment.spec.template.spec.containers[0]` |
| Edge | Network | Connects network traffic between `Service` and `Deployment` |
| Edge | Annotation | Documents association between `ConfigMap` and `Deployment` |

## Security & Secrets Hygiene

- No real credentials, API keys, tokens, or private cluster endpoints are stored in this design or repository.
- All configuration objects use safe placeholder values.

## Official References

- [Creating a Meshery Design](https://docs.meshery.io/guides/configuration-management/creating-a-meshery-design/)
- [Meshery Catalog Documentation](https://docs.meshery.io/concepts/architecture/catalog/)
- [Meshery Schemas](https://github.com/meshery/schemas)
- [Layer5 Recognition Program](https://badges.layer5.io/)
