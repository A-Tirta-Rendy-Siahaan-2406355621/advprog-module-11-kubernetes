# Advanced Programming Module 11: Kubernetes

## Reflection on Rolling Update and Kubernetes Manifest Files

### 1. Difference between RollingUpdate and Recreate

`RollingUpdate` updates an application gradually. Kubernetes creates new Pods with the new specification while the old Pods are still running, then removes the old Pods after the new ones become available. This strategy is useful when the application must stay reachable during an update.

`Recreate` updates an application by terminating the existing Pods first and then creating new Pods with the new specification. This strategy is simpler, but it causes downtime because there is a period where no application Pod is available.

For the Spring Petclinic REST deployment, `RollingUpdate` is better for normal version upgrades because the REST API can remain accessible while Pods are replaced. `Recreate` is more appropriate when two versions must not run at the same time, for example when the application has strict shared-state or migration constraints.

### 2. Deploying Spring Petclinic REST with Recreate strategy

I prepared `deployment-recreate.yaml` and `service-recreate.yaml` to deploy Spring Petclinic REST with `strategy.type: Recreate`. I used a separate Deployment name and label selector so the Recreate experiment does not conflict with the RollingUpdate deployment.

Commands used for the Recreate deployment:

```shell
kubectl apply -f deployment-recreate.yaml
kubectl apply -f service-recreate.yaml
kubectl get deployments
kubectl get pods -o wide
kubectl rollout status deployment/spring-petclinic-rest-recreate
```

To observe how Recreate behaves during an update, the image can be changed with:

```shell
kubectl set image deployment/spring-petclinic-rest-recreate spring-petclinic-rest=docker.io/springcommunity/spring-petclinic-rest:3.0.2
kubectl get pods -w
```

When the Recreate strategy is used, the existing Pods enter `Terminating` before the replacement Pods are created. This is different from RollingUpdate, where old and new Pods can exist at the same time during the rollout.

### 3. Manifest files for Recreate deployment strategy

The Recreate strategy manifests are:

- `deployment-recreate.yaml`
- `service-recreate.yaml`

The important configuration is in `deployment-recreate.yaml`:

```yaml
strategy:
  type: Recreate
```

The service manifest is still needed so the application can be exposed through a stable Service endpoint. The service selects Pods from the Recreate Deployment by using the `app: spring-petclinic-rest-recreate` label.

### 4. Benefits of using Kubernetes manifest files

Kubernetes manifest files make the deployment process more reproducible. When deploying manually with `kubectl create`, `kubectl expose`, `kubectl scale`, and `kubectl set image`, it is easy to forget a flag or create slightly different resources each time. With manifest files, the desired state is written down clearly and can be applied again with:

```shell
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Manifest files are also easier to review and version with Git. The image version, number of replicas, Service type, exposed port, and deployment strategy are all stored in files, so changes can be tracked through commits. If the Minikube cluster is deleted, the application can be recreated from a blank cluster by applying the same files again.

In this tutorial, the manual commands were useful for learning what each Kubernetes object does. However, the manifest approach is better for repeated deployment because it is faster, less error-prone, and gives a permanent record of the cluster configuration.

### 5. Optional managed Kubernetes cluster attempt

I did not run the optional managed Kubernetes cluster section. The completed manifests are still portable to a managed Kubernetes cluster, but the Service behavior may differ depending on the cloud provider's load balancer integration and any required quota or billing configuration.

## Manifest Files

The RollingUpdate tutorial manifests are:

- `deployment.yaml`
- `service.yaml`

The Recreate strategy manifests are:

- `deployment-recreate.yaml`
- `service-recreate.yaml`

Apply the RollingUpdate deployment with:

```shell
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl rollout status deployment/spring-petclinic-rest
```

Apply the Recreate deployment with:

```shell
kubectl apply -f deployment-recreate.yaml
kubectl apply -f service-recreate.yaml
kubectl rollout status deployment/spring-petclinic-rest-recreate
```
