# Kubernetes Class Task

## Overview
This repository contains Kubernetes manifests demonstrating **Deployments**, **StatefulSets**, **Services**, and **Horizontal Pod Autoscaling (HPA)**.  
It covers pod management, service exposure, scalability, and basic operational tasks.

---

## Files

| File Name                  | Description |
|-----------------------------|-------------|
| `deployment-nodeport.yaml` | Deployment of Nginx with 2 replicas and NodePort service (port 30090). |
| `statefulset.yaml`         | StatefulSet example with predictable pod names. |
| `hpa.yaml`                 | Horizontal Pod Autoscaler configuration. |
| `php.yaml`                 | Example PHP pod deployment. |

---

## Architecture Diagram

        +------------------+
        |   NodePort Service|
        |   port: 30090    |
        +--------+---------+
                 |
      +----------+----------+
      |                     |
+------+-----+ +-----+------+
| Pod nginx- | | Pod nginx- |
| deploy-xxx | | deploy-xxx |
+------------+ +------------+

> The Deployment ensures **2 replicas** of Nginx pods are always running.  
> The Service exposes them externally via NodePort `30090`.

---

## Deployment Instructions

1. **Apply Deployment and Service:**

```bash
kubectl apply -f deployment-nodeport.yaml
Check pods and service:
kubectl get pods
kubectl get svc
Access the Nginx service in browser or via curl:
http://<NodeIP>:30090
# or
curl http://<NodeIP>:30090
Exec into a pod to verify Nginx default page:
kubectl exec -it <nginx-pod-name> -- cat /usr/share/nginx/html/index.html
Example Output:
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and working.</p>
StatefulSet Notes
StatefulSets provide predictable pod names (web-0, web-1, etc.)
Pods are recreated with the same name after deletion.
Useful for databases and applications requiring stable network identity.
Horizontal Pod Autoscaler (HPA)
Automatically scales pods based on CPU or custom metrics.
Example command to check HPA:
kubectl get hpa
Best Practices Followed
Labels and selectors for clear pod-service association.
NodePort service with a fixed port for external access.
Separation of resources into multiple YAML files.
Use of StatefulSet for predictable pod management.
Deployment ensures self-healing via replica management.
Screenshots / Example Outputs
Pods after deployment:
NAME                              READY   STATUS    RESTARTS   AGE
nginx-deploy-5bcfd4dc55-dkflb    1/1     Running   0          10m
nginx-deploy-5bcfd4dc55-dmp4z    1/1     Running   0          10m
Service details:
NAME               TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
nginx-nodeport     NodePort   10.96.12.45      <none>        80:30090/TCP   10m
Exec output of Nginx page:
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and working.</p>
Author
Shahul Hameed
Kubernetes Class Task Submission
