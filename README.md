# base-helm

This repository contains the Helm charts I use and improve on a daily basis. Each time I learn something new, I incorporate it here so the charts evolve and become better with every application I manage.

### base-app

The purpose of this chart is to provide a flexible, universal Helm chart that can deploy simple services with minimal effort. It is designed to be easily adaptable to different use cases and environments, making it a reliable foundation for most applications. The chart builds on the default Helm chart and extends it to simplify common deployment patterns.

### base-np-security

This chart aims to deliver an easy-to-use, configurable solution for securing namespaces with network policies. Instead of relying on each individual application chart to manage its own network policies, this chart centralizes that responsibility within the namespace. It ensures consistent network protection across workloads and supports both standard and Cilium Network Policies, making it suitable for a wide range of Kubernetes setups.

## Changes in this fork

Fork of [TheDeveloper10/base-helm](https://github.com/TheDeveloper10/base-helm), kept in sync with it (`git fetch upstream`). Changes made here, candidates for upstream:

- **base-app 1.4.0**: `workload.kind: StatefulSet` with `statefulSet.volumeClaimTemplates` (one volume per replica) and a headless Service `<fullname>-headless`; `extraEnv` for entries `env` cannot express (`valueFrom`); `terminationGracePeriodSeconds`; `customResources` rendered through `tpl`; the HPA targets the chosen workload kind. With the default values the output is the same as 1.3.2.
- **base-app 1.5.0**: `image.digest` pins the image by digest (`repository@sha256:…`, used instead of the tag); `enableServiceLinks` (default `false`: Service variables are no longer injected into pods); the PodDisruptionBudget sets `unhealthyPodEvictionPolicy` (default `AlwaysAllow`, so a crash-looping pod cannot block a node drain); a duplicate `resources:` key in values.yaml removed. With default values the output differs from 1.4.0 only by `enableServiceLinks: false` and, when the PDB is on, `unhealthyPodEvictionPolicy`.
- **base-np-security 1.0.4**: `blockCloudMetadata` used to *allow* egress to 169.254.169.254 (NetworkPolicies only allow); it now allows all egress except that address, and only when `denyAll` is off, since `denyAll` already blocks it. New opt-in `allowDNS` lets every pod reach kube-dns, which `denyAll` otherwise blocks.

# Public

```bash
helm pull oci://registry-1.docker.io/thedeveloper10/base-app
helm pull oci://registry-1.docker.io/thedeveloper10/base-np-security
```

### TODOs

- Add network policy
- Add deployment of custom resources
- Add role/clusterrole, rolebinding and clusterrolebinding.
