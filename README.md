# Kubernetes Submissions

## Chapter 2

- [1.1](https://github.com/Joveful/kubernetes-ex/tree/1.1/log_output)
- [1.2](https://github.com/Joveful/kubernetes-ex/tree/1.2/the_project)
- [1.3](https://github.com/Joveful/kubernetes-ex/tree/1.3/log_output)
- [1.4](https://github.com/Joveful/kubernetes-ex/tree/1.4/the_project)
- [1.5](https://github.com/Joveful/kubernetes-ex/tree/1.5/the_project)
- [1.6](https://github.com/Joveful/kubernetes-ex/tree/1.6/the_project)
- [1.7](https://github.com/Joveful/kubernetes-ex/tree/1.7fix/log_output)
- [1.8](https://github.com/Joveful/kubernetes-ex/tree/1.8/the_project)
- [1.9](https://github.com/Joveful/kubernetes-ex/tree/1.9/pingpong)
- [1.10](https://github.com/Joveful/kubernetes-ex/tree/1.10/log_output)
- [1.11](https://github.com/Joveful/kubernetes-ex/tree/1.11/log_output)
- [1.12](https://github.com/Joveful/kubernetes-ex/tree/1.12/the_project)
- [1.13](https://github.com/Joveful/kubernetes-ex/tree/1.13/the_project)

## Chapter 3

- [2.1](https://github.com/Joveful/kubernetes-ex/tree/2.1/log_output)
- [2.2](https://github.com/Joveful/kubernetes-ex/tree/2.2/the_project)
- [2.3](https://github.com/Joveful/kubernetes-ex/tree/2.3/log_output)
- [2.4](https://github.com/Joveful/kubernetes-ex/tree/2.4/the_project)
- [2.5](https://github.com/Joveful/kubernetes-ex/tree/2.5/log_output)
- [2.6](https://github.com/Joveful/kubernetes-ex/tree/2.6/the_project)
- [2.7](https://github.com/Joveful/kubernetes-ex/tree/2.7/log_output)
- [2.8](https://github.com/Joveful/kubernetes-ex/tree/2.8/the_project)
- [2.9](https://github.com/Joveful/kubernetes-ex/tree/2.9/the_project)
- [2.10](https://github.com/Joveful/kubernetes-ex/tree/2.10/the_project)

## Chapter 4

- [3.1](https://github.com/Joveful/kubernetes-ex/tree/3.1/log_output)
- [3.2](https://github.com/Joveful/kubernetes-ex/tree/3.2/log_output)
- [3.3](https://github.com/Joveful/kubernetes-ex/tree/3.3/log_output)
- [3.4](https://github.com/Joveful/kubernetes-ex/tree/3.4/log_output)
- [3.5](https://github.com/Joveful/kubernetes-ex/tree/3.5/the_project)
- [3.6](https://github.com/Joveful/kubernetes-ex/tree/3.6/.github/workflows)
- [3.7](https://github.com/Joveful/kubernetes-ex/tree/3.7/.github/workflows)
- [3.8](https://github.com/Joveful/kubernetes-ex/tree/3.8/.github/workflows)
- [3.9](https://github.com/Joveful/kubernetes-ex/tree/3.9/the_project)

## Setup

The cluster can be set up with
```sh
k3d cluster create --port 8082:30080@agent:0 -p 8081:80@loadbalancer --agents 2
```

For volumes, setting up a temporary folder
```sh
docker exec k3d-k3s-default-agent-0 mkdir -p /tmp/kube
```
