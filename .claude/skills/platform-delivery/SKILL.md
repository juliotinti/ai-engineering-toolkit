---
name: platform-delivery
description: Docker, Kubernetes, Helm charts, Istio, CI/CD, Jenkins and deployment
  configuration.
disable-model-invocation: true
---

Follow the root engineering rules. Remain in the active role. This skill grants no new permissions. Do not invoke another role or edit automatically.

# Platform engineering and delivery
Use references/helm-kubernetes.md for chart/manifests and references/containers-pipelines.md for image or pipeline work; read only the relevant file. Inspect actual Kubernetes/API, Helm, Istio and CI versions, repo values conventions and deployment topology. Do not assume cluster access or default namespace.
- Planner: define intended workload, config/secrets, traffic, resource/probe policy, deployment/rollback order and validation. Explain operational implications, compatibility and environment differences.
- Tester: propose relevant render, lint, schema/policy, environment override, upgrade compatibility and smoke checks. A chart rendering successfully does not prove cluster admission or runtime correctness. Request actual evidence.
- Coder: use native single-file edits with the built-in permission prompt (no duplicate chat approval) to charts, manifests, Dockerfiles or pipelines; keep values and templates consistent. No shell editing, no generated helper scripts and no deployment or live mutations. Existing project build/pipeline definitions can be changed individually with native permission approval; do not introduce shell blocks or automation scripts without a separate explicit change in policy.
- Never run kubectl apply/delete, helm upgrade/install/uninstall, docker push, CI triggers, cloud changes or access secrets. Run safe local validation commands with native approval when required; deployment remains with the authorized operator. If the user specifically requests a rollout plan, provide it for human review, not execution.
- Summarize what was statically checked, rendered, tested and still needs a controlled environment.
