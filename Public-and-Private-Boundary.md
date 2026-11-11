# Public and Private Boundary

This page summarizes the boundary between public WorkerBee and the private
SaaS/OpenStack pilot mirrors.

## Public WorkerBee Scope

Public WorkerBee should include improvements that help ordinary self-hosted
users build, validate, run, and hand off workloads locally:

- local MCP daemon and project-scoped state;
- image builds, manifest staging, local deploy, logs, exec, probes, cleanup,
  and security review;
- native k1s, Kubernetes YAML, and Helm skeleton bundle export;
- direct-containerd profile harness for k1s development;
- external k1s edge-link start/status/validate/stop;
- AI Max / Strix Halo edge-cell simulation that does not depend on private
  services;
- namespaced RBAC validation and local ingress fixes;
- public-safe OpenStack Lite contract fixtures.

## Private Mirror Scope

The private mirrors keep product and enterprise surfaces:

- WorkerBee SaaS and K1S SaaS Horizon services;
- OpenStack managed-service packaging and tenant lifecycle controllers;
- private marketplace and product administration surfaces;
- enterprise edge installer issuance, signing ceremony, LUKS-token handling,
  and user-facing installer workflows;
- managed observability bridges and pilot Grafana dashboards;
- partner report packages, proof harnesses, screenshots, and vendor-specific
  evidence packets.

## OpenStack Lite Contract Fixtures

Public WorkerBee can carry public-safe contract fixtures for local validation,
including route parity, dashboard fixture shape, disabled-route handling,
redacted refresh behavior, dossier reporting, and target import dry-runs.

These fixtures are not a public claim that WorkerBee ships the private
OpenStack/Horizon SaaS product. They are a compatibility boundary that lets OSS
development preserve export, route, and handoff behavior without publishing the
private service surface.

## Alignment Practice

When a private fix is broadly useful, backport only the generic behavior:

- runtime safety;
- manifest/export correctness;
- RBAC validation;
- ingress/route reconciliation;
- edge-link simulation and evidence contract fixes;
- docs needed for OSS operation.

Leave private SaaS product code, pilot packaging, and partner evidence assets
out of public commits unless the scope is deliberately reclassified.
