# Vendor OCI GitOps golden path

An RHDH 2.1 software template for an operations team to onboard a vendor-supplied OCI
container image to OpenShift through GitOps. It is a deployment handoff, not an
application-development template: it creates deployment configuration only and targets an
existing namespace.

## Included guardrails

- Argo CD application bootstrap for OpenShift GitOps
- Default-deny ingress and egress NetworkPolicy
- Non-root runtime, dropped capabilities, read-only filesystem, and resource limits
- RHACS `roxctl` image scan, image policy check, and deployment policy check in Tekton
- OpenShift user-workload monitoring via a `PodMonitor`
- TechDocs and a catalog component owned by `group:default/platform-team`

The template defaults to Red Hat's UBI 9 Python 3.12 image
(`registry.access.redhat.com/ubi9/python-312:latest`) for demonstration. Supply an
approved vendor image—preferably pinned by digest—for a real deployment.

## Register in Developer Hub

Configure this repository as a catalog location, pointing to:

```text
https://github.com/shaneboulden/<repository>/blob/main/catalog-info.yaml
```

Ensure the Developer Hub GitHub integration can create private repositories in the
`shaneboulden` account and that the required Scaffolder actions are enabled. The generated
repository documents the cluster prerequisites: an existing namespace, a registry pull
secret, RHACS credentials, OpenShift Pipelines, OpenShift GitOps, and user-workload
monitoring.
