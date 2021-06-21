This is a deployment that can be used to deploy github runners in a k8s cluster, mind to replace `TOKEN` and `OWNER` accordingly, and the resources allocated to the docker daemon as well.

```yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: github-runner
---
apiVersion: v1
kind: Secret
metadata:
  name: github-token
  namespace: github-runner
stringData:
  token: TOKEN
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: github-runner
  namespace: github-runner
  labels:
    app: github-runner
spec:
  replicas: 1
  selector:
    matchLabels:
      app: github-runner
  template:
    metadata:
      labels:
        app: github-runner
    spec:
#      nodeSelector:
#        kubernetes.io/hostname: 
      automountServiceAccountToken: false
      volumes:
      - name: modules
        hostPath:
          path: /lib/modules
          type: Directory
      - name: cgroup
        hostPath:
          path: /sys/fs/cgroup
          type: Directory
      - name: dind-storage
        emptyDir: {}
      - name: dind-certs
        emptyDir: {}
      containers:
      - name: dind
        image: docker:19.03-dind
        imagePullPolicy: Always
        env:
          - name: DOCKER_TLS_CERTDIR
            value: "/certs"
        resources:
          requests:
            cpu: 1m
            memory: 50Mi
        securityContext:
          privileged: true
        volumeMounts:
          - mountPath: /lib/modules
            name: modules
            readOnly: true
          - mountPath: /sys/fs/cgroup
            name: cgroup
          - name: dind-storage
            mountPath: /var/lib/docker
          - name: dind-certs
            mountPath: /certs
      - name: github-runner
        image: quay.io/mudler/github-runner:latest
        securityContext:
          privileged: true
        env:
        - name: DOCKER_CERT_PATH
          value: "/certs/client"
        - name: DOCKER_TLS_VERIFY
          value: "1"
        - name: KUBEHOST
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
        - name: DOCKER_HOST
          value: "tcp://$(KUBEHOST):2376"
        - name: GITHUB_OWNER
          value: OWNER
        #- name: GITHUB_REPOSITORY
        #  value: your-repository # ooptional
        - name: RUNNER_TOKEN # stored separately in a Kubernetes secret
          valueFrom:
            secretKeyRef:
              name: github-token
              key: token
        volumeMounts:
        - name: dind-certs
          mountPath: /certs
```