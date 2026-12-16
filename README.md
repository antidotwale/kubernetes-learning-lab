# kubernetes-learning-lab

Personal lab on my own laptop, built to learn how Kubernetes behaves when things go wrong. It is not work I did for any employer or client. Every number below comes from a file in the evidence folder.

## Setup

* A kind cluster named lab: one control plane and two workers.
* A small Python web server (app/server.py) built as the image kubelab:v2.1, with a configurable startup delay.
* A load generator pod sends about 10 requests a second to the Service while I change things underneath it.

## Stage 1: the basics (manifests/01-basics, evidence 01 to 07)

Cluster up, image tested locally, a bare Pod, a Deployment that heals itself when a pod is deleted, a Service, a rolling update to v2, and a bad image that I rolled back.

## Stage 2: probes and graceful shutdown (manifests/02-probes, evidence 08 to 14)

What I measured:

* No probes, rolling update under load: 58 of 156 requests came back as 503 and 2 failed to connect. (evidence 09)
* Readiness and liveness probes, same update: 0 responses with 503 and 3 connection errors out of 358. (evidence 10)
* My first graceful shutdown test (evidence 11) is kept as a flawed test. With the preStop sleep in place it still showed 4 connection errors and no 503 responses out of 346 requests, and it could not tell me why. A diagnostic run (evidence 12) found 3 timeouts and 1 refused connection, each one at the moment a pod was killed, which is why the restart trials below hit the pod being killed.
* Restart trials, three each (evidence 13): without a preStop sleep the load generator saw 3, 5 and 3 connection errors. With a 5 second preStop sleep it saw 0, 0 and 0.
* Liveness (evidence 14): a stand in server, not the real app, answers for 20 seconds and then deadlocks. hang-noprobe has no probe: it stayed Running with 0 restarts while it stopped answering. hang-probe has a liveness probe: the probe timed out, Kubernetes killed the container and its restart count went to 1.

## Stage 3: GitOps with Argo CD (gitops folder, evidence 15 to 17)

Argo CD v3.6.4 installed on the kind cluster from a pinned manifest. One Application, kubelab-demo, watches gitops/demo in this repo and deploys it to the gitops-demo namespace, with automated sync, prune and self heal turned on.

* Self heal (evidence 15): I scaled the Deployment to 5 by hand. Argo CD put it back to the 2 replicas in Git within about 3 seconds.
* Git to cluster (evidence 16): I changed replicas from 3 to 2 in Git and pushed. The cluster followed 59 seconds later.
* Prune (evidence 17): I added a ConfigMap to Git and it appeared 124 seconds later. I removed it from Git and it was deleted 4 minutes 25 seconds later.
* Changes made in the cluster are noticed at once. Changes made in Git are noticed on a polling interval, which took between 59 seconds and about 4 and a half minutes in my runs.

## What I learned

* Readiness decides whether a pod receives traffic. Liveness decides whether it gets restarted.
* When a pod is told to stop, removing it from the Service and sending SIGTERM happen at the same time. A short preStop sleep gives the removal time to spread.
* A process that ignores SIGTERM as PID 1 waits out the full 30 second grace period before it is killed.
* A good test measures the pods being killed, not the pods being created.

## Limits

One laptop, a tiny app, low load and three trials each. The numbers show direction. They are not a benchmark.

## How to run it

    kind create cluster --config cluster/kind-config.yaml
    docker build -t kubelab:v2.1 .
    kind load docker-image kubelab:v2.1 --name lab
    kubectl --context kind-lab apply -f manifests/01-basics/
    kubectl --context kind-lab apply -f manifests/02-probes/02-deployment-graceful.yaml
    kubectl --context kind-lab create namespace argocd
    kubectl --context kind-lab apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.4/manifests/install.yaml
    kubectl --context kind-lab apply -f gitops/application.yaml

## Next

Not started yet: ingress, config and secrets, and a short lived EKS cluster built with Terraform and destroyed the same day.
