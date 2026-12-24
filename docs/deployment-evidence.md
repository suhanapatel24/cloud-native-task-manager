# Deployment Evidence

Run on a local Kubernetes cluster (kind, Kubernetes 1.37) in December 2026, using `k8s-local/`.

- [x] tests pass
- [x] Docker image builds
- [x] Kubernetes Secret created outside source control, with generated passwords
- [x] resources applied
- [x] both API replicas Ready, 0 restarts
- [x] MySQL 8.4 PersistentVolumeClaim Bound (5Gi)
- [x] create, update and delete succeed against the deployed Service (through `kubectl port-forward`)
- [x] data survives deleting the database pod
- [ ] Docker Compose start (not re-run)
- [ ] cloud LoadBalancer endpoint (needs a cloud cluster)

## Bugs this deployment found, now fixed

1. The API could not log in to MySQL 8.4: PyMySQL needs the `cryptography` package, which was missing.
2. After a database restart, the next request returned a 500 because a dead pooled connection was reused (`pool_pre_ping`).
3. Replicas crashed until the database was ready, or when both created the table at once. Startup now waits.
