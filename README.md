# OpenShift and Kubernetes Labs

Break-fix labs. Each one starts with a broken manifest and ends with a verified fix and a root cause analysis (RCA).

| # | Lab | Platform | What it teaches | Status |
|---|---|---|---|---|
| 01 | [Pod killed with exit code 137](labs/01-oomkilled/) | Kubernetes or OpenShift | Memory limits, OOMKilled | ⬜ To do |
| 02 | [Image runs in Docker but crashes on OpenShift](labs/02-scc-random-uid/) | OpenShift | SCC `restricted-v2`, random user IDs | ⬜ To do |
| 03 | [Route returns 503](labs/03-route-503/) | OpenShift | Route, Service and Pod ports | ⬜ To do |

Change a status to ✅ only after running the lab and adding your own output.

## Where to run them

- **Kubernetes:** [kind](https://kind.sigs.k8s.io/) or minikube on your computer.
- **OpenShift:** [Red Hat Developer Sandbox](https://developers.redhat.com/developer-sandbox) or OpenShift Local.

Use a practice cluster only. Never commit kubeconfig files, tokens, or employer or client data such as hostnames and logs.

## Ideas for next labs

- PVC stuck in Pending
- Pod blocked by a NetworkPolicy
- Readiness probe failure during a rollout
- RBAC "forbidden" error for a service account
- GitOps deployment with Argo CD
