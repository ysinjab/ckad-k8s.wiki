For this module I will go through three different scenarios:

### Ambassador design pattern
One example of this design pattern is request splitter. Let's say your frontend application depends on a backend service B (current version is B1). A new release from B (version B2) is not ready for being fully deployed to production but ready for experiment. Let's begin by creating two services, B1 and B2:
```
# B2
kubectl run backend-experiment  --image=hashicorp/http-echo -- -text="hello backend-experiment"
# B1
kubectl run backend --image=hashicorp/http-echo -- -text="hello backend"
kubectl expose deploy backend-experiment --port=80 --target-port=5678
kubectl expose deploy backend --port=80 --target-port=5678
```

```
kubectl create configmap nginx-config --from-file=nginx.conf

# nginx.conf 
events {
  worker_connections  4096;
}
http {
    upstream version_1a {
        server backend;
    }
    upstream version_1b {
        server backend-experiment;
    }
    split_clients $arg_token $appversion {
        50%     version_1a;
        *     version_1b;
    }

    server {
        listen 8000;
        location / {
            proxy_set_header Host $host;
            proxy_pass http://$appversion;
        }
    }
}
```

```
kubectl run frontend --image=tecnativa/tcp-proxy  --env="LISTEN=':80'" --env="TALK='localhost:8000'" -o yaml --dry-run > frontend.yaml
```
Edit frontend.yaml and do the following two changes:
```
# Then add this in the containers:
...
      - image: nginx
        name: request-splitter
        volumeMounts:
        - name: config-volume
          mountPath: /etc/nginx
        resources: {}
...

# With referencing to the volume under spec:
...
      volumes:
      - name: config-volume
        configMap:
          name: nginx-config
...

```

For testing the solution run you can expose your service to port 8888 and run this command:
```
while :; do curl http://localhost:8888/?token=${RANDOM};  done;
```

* Sidecar design pattern - varnish web cache with nginx
* Adapter design pattern - promethus with postgres