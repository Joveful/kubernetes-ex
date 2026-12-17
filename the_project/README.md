# Todo app

The todo app serves a frontend in browser, which contains a random image and a basic todo application functionality. The todo backend stores and serves the todos.

## Deployment to GKE

The manifests use GKE's external Ingress controller, which creates a Google Cloud
HTTP load balancer. Make sure your cluster has the HTTP load balancing add-on enabled
(it is enabled by default on GKE). The image names in the manifests must refer to
images your cluster can pull; build and push updated images to a registry such as
Artifact Registry, then update the image names in `manifests/app-dep.yaml` and
`manifests/backend-dep.yaml`.
This preserves the existing Ingress setup; GKE now recommends Gateway API for new
deployments.

If the `project` namespace does not already exist, create it:
```sh
kubectl create namespace project
```

Then create the database password Secret and deploy the app. The Ingress is
applied after the Pods become ready so GKE can use their readiness probes for
load-balancer health checks:
```sh
kubectl create secret generic todo-db-credentials \
  --namespace project \
  --from-literal=POSTGRES_PASSWORD='replace-with-a-strong-password'
kubectl apply -k .
kubectl wait --for=condition=available deployment --all \
  --namespace project --timeout=5m
kubectl apply -f manifests/ingress.yaml
```

The database Secret is deliberately not stored in Git. For production, provision
it through your organization's secret-management workflow. The app image cache
and PostgreSQL data use dynamically provisioned persistent disks through the
cluster's default StorageClass. The app cache claim uses `ReadWriteOnce`, so keep
the app at one replica unless you replace its file cache with shared storage.

The Ingress provisions an external load balancer and can take several minutes to
receive an address:
```sh
kubectl get ingress -n project
```

Open the reported address to use the app. Configure DNS and TLS separately for a
production hostname.