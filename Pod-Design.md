### Labels and Annotations
Labels is one of the best features in kubernetes for managing not only pods but even kubernetes resources.

Create a pod with two labels (app=frontend) and (env=prod):
```
kubectl run nginx --image=nginx --restart=Never --labels="app=frontend,env=prod"
```

Get the pod with all labels:
```
kubectl get po nginx --show-labels 
```
Get the pod with specific label (app):
```
kubectl get po nginx -L app
```
Label a running pod:
```
kubectl run nginx --image=nginx --restart=Never
kubectl label po nginx env=prod
```
Update a label for a current pod:
```
kubectl label po nginx env=dev --overwrite
kubectl get po nginx -L env
```


3.3 -> 3.6 + 3.8

* deployment with replica
* change image + check status
* change image to wrong image and rollback
* pause and resume
* revision
* scale + autoscale
* jobs and cron jobs
