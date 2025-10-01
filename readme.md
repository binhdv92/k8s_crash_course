PS C:\repo\k8s_crash_course> kubectl apply -f .\webapp.yaml
deployment.apps/webapp-deployment created
service/webapp-service created
PS C:\repo\k8s_crash_course> kubectl get all
NAME                                     READY   STATUS                       RESTARTS   AGE
pod/mongo-deployment-575779dc89-29bgt    0/1     CreateContainerConfigError   0          42s
pod/webapp-deployment-598c4c95cb-bdlb4   0/1     CreateContainerConfigError   0          12s

NAME                     TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
service/kubernetes       ClusterIP   10.96.0.1        <none>        443/TCP          85m
service/mongo-service    ClusterIP   10.102.239.89    <none>        27017/TCP        42s
service/webapp-service   NodePort    10.102.190.163   <none>        3000:30100/TCP   12s

NAME                                READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/mongo-deployment    0/1     1            0           42s
deployment.apps/webapp-deployment   0/1     1            0           12s

NAME                                           DESIRED   CURRENT   READY   AGE
replicaset.apps/mongo-deployment-575779dc89    1         1         0       42s
replicaset.apps/webapp-deployment-598c4c95cb   1         1         0       12s
PS C:\repo\k8s_crash_course> kubectl get secret
NAME           TYPE     DATA   AGE
mongo-secret   Opaque   2      2m40s
PS C:\repo\k8s_crash_course> kubectl get configmap
NAME               DATA   AGE
kube-root-ca.crt   1      86m
mongo-config       1      3m25s
PS C:\repo\k8s_crash_course> 

FS126112@FS-22175 MINGW64 /c/repo/.github/k8s_crash_course (master)
$ kubectl get svc -o wide
NAME             TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE    SELECTOR
kubernetes       ClusterIP   10.96.0.1        <none>        443/TCP          120m   <none>
mongo-service    ClusterIP   10.102.239.89    <none>        27017/TCP        36m    app=mongo
webapp-service   NodePort    10.102.190.163   <none>        3000:30100/TCP   35m    app=webapp

FS126112@FS-22175 MINGW64 /c/repo/.github/k8s_crash_course (master)
$ kubectl get node -o wide
NAME       STATUS   ROLES           AGE    VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE            KERNEL-VERSION   CONTAINER-RUNTIME
minikube   Ready    control-plane   120m   v1.34.0   172.26.209.29   <none>        Buildroot 2025.02   6.6.95           docker://28.4.0

FS126112@FS-22175 MINGW64 /c/repo/.github/k8s_crash_course (master)

access `http://172.26.209.29:30100/` to open webapp.
