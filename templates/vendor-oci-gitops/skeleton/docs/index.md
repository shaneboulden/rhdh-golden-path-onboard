# ${{ values.name }} operations guide

${{ values.description }}

## Golden path contract

This repository deploys a vendor-supplied image; it does not build application code or
provision an environment. The target OpenShift namespace already exists and is supplied
when this repository is created.

Before syncing the deployment, the operations team must:

1. Create `${{ values.imagePullSecret }}` in `${{ values.namespace }}` with credentials for the image registry.
2. Confirm the vendor image is pinned to an approved digest and passes the included RHACS pipeline.
3. Apply `bootstrap/argocd-application.yaml` from a cluster-admin or GitOps-admin context, after replacing `REPOSITORY_URL`.

## Security and networking

The workload runs as non-root with dropped Linux capabilities, resource requests and
limits, and a read-only root filesystem. The default network posture denies all ingress
and egress. Add narrowly scoped policies only for documented dependencies (including DNS
if the application needs name resolution).

`tekton/pipeline.yaml` runs `roxctl image scan`, `roxctl image check`, and `roxctl deployment check`.
It uses the OpenShift Pipelines `git-clone` ClusterTask to fetch the deployment configuration.
The `rox-central` secret is deliberately not generated: it contains environment-specific
credentials and must be supplied by the operations team. Configure a webhook or Pipelines
as Code plus protected branches so a passing PipelineRun is required before a GitOps
change is merged.

## Monitoring

The PodMonitor expects Prometheus metrics at `/metrics` on the `http` port. Update it if
the vendor application uses a different endpoint or metric format. OpenShift user-workload
monitoring must be enabled in the cluster.
