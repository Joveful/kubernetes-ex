# Todo app

The todo app serves a frontend in browser, which contains a random image and a basic todo application functionality. The todo backend stores and serves the todos.

## deployment

### local

The course materials have the instructions for setting up a k3s cluster. Deploy the app to a Kubernetes cluster with
```sh
kubectl apply -f manifests/
```
Now, the app can be accessed through `localhost:8081`

### GKE

With `kubectl` configured for GKE, the app can be deployed using the `kustomization.yaml` file with the following command:
```sh
kubectl apply -k .
```

The GitHub Actions workflow deploys each branch to a namespace named after the branch (the `main` branch uses `project`). Deleting a non-main branch deletes its namespace; the `project` namespace is not deleted by this workflow.


## DBaaS vs DIY

Database-as-a-Service moves the responsibility of hosting and maintaining storage from a customer to a service provider. As the cloud service providers have ready made solutions, the customer only has to choose the most suitable DBaaS option and the database can be provisioned within minutes. Maintaining and scaling the database is handled by the service provider, so the customer does not need a large team to maintain operations. The convenience of DBaaS comes with a cost, but the easier and faster setup paired with automated maintenance may be well worth the cost. 

Although DBaaS services charge a premium for ease-of-use and a guaranteed level of service, that does not mean that a do-it-yourself solution will be cheaper. The DIY path requires investment into server hardware and engineers who can design and support the operation of the database. If the organization grows then so too will the size and complexity of the database, which also increases costs. Existing DBaaS services have years of experience built into them, keeping them up to date with advances in relevant technologies, and making sure that customers get a reliable experience. Attempting to replicate this level of reliability and capability will be difficult. 