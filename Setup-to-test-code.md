Welcome to the satellite-object-storage-plugin wiki!


`set up`

```
(base) ambikanair@Ambika-Nairs-MacBook-Pro demo % 
Last login: Wed Oct 12 02:15:08 2022 from 9.43.79.250
root@new20221:~# docker tag satellite-object-storage-plugin:latest ambikanair/satellite-object-storage-plugin:v1.0
root@new20221:~# docker push ambikanair/satellite-object-storage-plugin:v1.0
The push refers to repository [docker.io/ambikanair/satellite-object-storage-plugin]
e811070b63ba: Pushed 
4eb35084914b: Pushed 
07da540b20c8: Pushed 
59b225982d64: Pushed 
9936c6aaa811: Pushed 
5966005eac8d: Pushed 
v1.0: digest: sha256:1933d54bf1d90230dcaae31d5a45abae6035a4d25f94097e41b3c74306471e42 size: 1584
root@new20221:~# 


```
```
Logged into "https://c111-e.us-east.containers.cloud.ibm.com:31672" as "IAM#ambiknai@in.ibm.com" using the token provided.

You have access to 63 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "default".
(base) ambikanair@Ambika-Nairs-MacBook-Pro demo % conda deactivate
ambikanair@Ambika-Nairs-MacBook-Pro demo % oc get nodes -o wide
oc get nodes -o wide                                       
NAME          STATUS   ROLES           AGE   VERSION           INTERNAL-IP   EXTERNAL-IP   OS-IMAGE                               KERNEL-VERSION                 CONTAINER-RUNTIME
10.241.0.13   Ready    master,worker   47h   v1.23.5+8471591   10.241.0.13   10.241.0.13   Red Hat Enterprise Linux 8.6 (Ootpa)   4.18.0-372.26.1.el8_6.x86_64   cri-o://1.23.3-17.rhaos4.10.git016b1ca.el8
10.241.0.14   Ready    master,worker   47h   v1.23.5+8471591   10.241.0.14   10.241.0.14   Red Hat Enterprise Linux 8.6 (Ootpa)   4.18.0-372.26.1.el8_6.x86_64   cri-o://1.23.3-17.rhaos4.10.git016b1ca.el8
10.241.0.15   Ready    master,worker   47h   v1.23.5+8471591   10.241.0.15   10.241.0.15   Red Hat Enterprise Linux 8.6 (Ootpa)   4.18.0-372.26.1.el8_6.x86_64   cri-o://1.23.3-17.rhaos4.10.git016b1ca.el8
ambikanair@Ambika-Nairs-MacBook-Pro demo % 
ambikanair@Ambika-Nairs-MacBook-Pro demo % 
```
```
REGURL="image-registry-openshift-image-registry.ambika4-10prod-1a3eab5711ccbbb89961bba6a37cd948-0000.us-east.containers.appdomain.cloud"
(base) ambikanair@Ambika-Nairs-MacBook-Pro demo % 
(base) ambikanair@Ambika-Nairs-MacBook-Pro demo % 
(base) ambikanair@Ambika-Nairs-MacBook-Pro demo % docker login -u $(oc whoami) -p $(oc whoami -t) ${REGURL}                                                             
WARNING! Using --password via the CLI is insecure. Use --password-stdin.
Login Succeeded
(base) ambikanair@Ambika-Nairs-MacBook-Pro demo % 

```
```
oc create route reencrypt --service=image-registry -n openshift-image-registry
route.route.openshift.io/image-registry created
(base) ambikanair@Ambika-Nairs-MacBook-Pro demo % oc get route -n openshift-image-registry                                
^C
(base) ambikanair@Ambika-Nairs-MacBook-Pro demo % oc get route -n openshift-image-registry 
NAME             HOST/PORT                                                                                                                         PATH   SERVICES         PORT       TERMINATION   WILDCARD
image-registry   image-registry-openshift-image-registry.ambika4-10prod-1a3eab5711ccbbb89961bba6a37cd948-0000.us-east.containers.appdomain.cloud          image-registry   5000-tcp   reencrypt     None
```
```
 oc get imagestream
NAME                              IMAGE REPOSITORY                                                                           TAGS     UPDATED
csi-attacher                      image-registry.openshift-image-registry.svc:5000/default/csi-attacher                      v3.2.1   2 hours ago
csi-node-driver-registrar         image-registry.openshift-image-registry.svc:5000/default/csi-node-driver-registrar         v2.2.0   2 hours ago
csi-provisioner                   image-registry.openshift-image-registry.svc:5000/default/csi-provisioner                   v2.2.2   2 hours ago
satellite-object-storage-plugin   image-registry.openshift-image-registry.svc:5000/default/satellite-object-storage-plugin   v1.0     2 hours ago
(base) ambikanair@Ambika-Nairs-MacBook-Pro demo % 
```
