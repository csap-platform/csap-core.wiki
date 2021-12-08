References:  [[Install Notes]]

# Installation

#### Host With Kubernetes Master

```shell


 12/08/2021 11:56:42  root@csap-dev04.lab.sensus.net Running: install.sh


* 
**
*** 
**** 
*****  command: 'installer/install.sh' 
**** 
*** 
** 
*
   '-noPrompt -runCleanUp -deleteContainers -installDisk default -installCsap default -skipOs -ignorePreflight -csapDefinition /root/application.zip'
                 csapUser: csap                
              installHome: /opt                
              CSAP_FOLDER: /opt/csap/csap-platform
           csapDefinition: /root/application.zip
                 isDocker: false               
           isRunUninstall: false               
       isDeleteContainers: true                
             isRunCleaner: true                
            isHardUmounts: false               
          isSkipAutoStart: false               
           isCsapAutoPlay: false               
                   csapFs: default             
                extraDisk: '' '0'              
                 targetFs: 0                   
                   fsType: ext4                
                  Prompts: false               
                  WARNING: -pass was NOT specified - using default
           reloading libs: Note: this provides shared definitions


 12/08/2021 11:56:42  root@csap-dev04.lab.sensus.net Running: install.sh

     csapProcessingFolder: /opt/csap           
processesThatMightBeRunning: /opt/csap/java docker containerd /usr/bin/conmon podman kubelet httpd mpstat /opt/csap

* 
**
*** 
**** 
*****  clean_up_previous_installs() 
**** 
*** 
** 
*
   

clean_up_process_count:
          Process Pattern: count               
           /opt/csap/java: 2                   
                   docker: 2                   
               containerd: 9                   
          /usr/bin/conmon: 0                   
                   podman: 0                   
                  kubelet: 1                   
                    httpd: 0                   
                   mpstat: 3                   
                /opt/csap: 2                   
                    Total: 19                  
   



---------------------------------------------    Shutting down csap-agent    ---------------------------------------------
   Stopping csap: Removed symlink /etc/systemd/system/multi-user.target.wants/csap.service.


------------------------------------------------    Kubernetes Cleaner    ------------------------------------------------


------------------------------    perform_kubeadm_reset() cleaning up previous installs    ------------------------------
[reset] Reading configuration from the cluster...
[reset] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
W1208 11:56:45.672306   24971 reset.go:99] [reset] Unable to fetch the kubeadm-config ConfigMap from cluster: failed to get config map: Get "https://10.22.14.244:6443/api/v1/namespaces/kube-system/configmaps/kubeadm-config?timeout=10s": dial tcp 10.22.14.244:6443: connect: connection refused
[preflight] Running pre-flight checks
W1208 11:56:45.672649   24971 removeetcdmember.go:79] [reset] No kubeadm config, using etcd pod spec to get data directory
[reset] Stopping the kubelet service
[reset] Unmounting mounted directories in "/var/lib/kubelet"
W1208 11:56:46.609836   24971 cleanupnode.go:81] [reset] Failed to remove containers: [failed to remove running container 822325ca49c7: output: Error response from daemon: removal of container 822325ca49c7 is already in progress
, error: exit status 1, failed to remove running container 9a4358812741: output: Error response from daemon: removal of container 9a4358812741 is already in progress
, error: exit status 1]
[reset] Deleting contents of config directories: [/etc/kubernetes/manifests /etc/kubernetes/pki]
[reset] Deleting files: [/etc/kubernetes/admin.conf /etc/kubernetes/kubelet.conf /etc/kubernetes/bootstrap-kubelet.conf /etc/kubernetes/controller-manager.conf /etc/kubernetes/scheduler.conf]
[reset] Deleting contents of stateful directories: [/var/lib/etcd /var/lib/kubelet /var/lib/dockershim /var/run/kubernetes /var/lib/cni]

The reset process does not clean CNI configuration. To do so, you must remove /etc/cni/net.d

The reset process does not reset or clean up iptables rules or IPVS tables.
If you wish to reset iptables, you must do so manually by using the "iptables" command.

If your cluster was setup to utilize IPVS, run ipvsadm --clear (or similar)
to reset your system's IPVS tables.

The reset process does not clean your kubeconfig files and you must remove them manually.
Please, check the contents of the $HOME/.kube/config file.


-----------------------------------------    kubernetes systemd cleanup start    -----------------------------------------


systemctl listing filtered by pod: pre cleanup:
________________________________________________________________________________________________________________________
 
kubepods-besteffort-pod69d73921_8c0c_438c_a539_dbe34dbebb85.slice                                loaded active active    libcontainer container kubepods-besteffort-pod69d73921_8c0c_438c_a539_dbe34dbebb85.slice
kubepods-besteffort-pod6cbecc17_cde2_4290_8e93_51bcecea329f.slice                                loaded active active    libcontainer container kubepods-besteffort-pod6cbecc17_cde2_4290_8e93_51bcecea329f.slice
kubepods-besteffort-poddb7d1fc7_53d9_4dbe_9a08_649220e2a2bb.slice                                loaded active active    libcontainer container kubepods-besteffort-poddb7d1fc7_53d9_4dbe_9a08_649220e2a2bb.slice
kubepods-besteffort.slice                                                                        loaded active active    libcontainer container kubepods-besteffort.slice
kubepods-burstable-pod1b392fc509b7a77d756a0ff7db4c1674.slice                                     loaded active active    libcontainer container kubepods-burstable-pod1b392fc509b7a77d756a0ff7db4c1674.slice
kubepods-burstable-pod1e787414_0a51_47e0_8abd_e36f1f65d2cf.slice                                 loaded active active    libcontainer container kubepods-burstable-pod1e787414_0a51_47e0_8abd_e36f1f65d2cf.slice
kubepods-burstable-pod280667ad0d7e50850368bbc0f843c6a5.slice                                     loaded active active    libcontainer container kubepods-burstable-pod280667ad0d7e50850368bbc0f843c6a5.slice
kubepods-burstable-pod64c722c7_d4be_4bb9_b012_c75de5e691ec.slice                                 loaded active active    libcontainer container kubepods-burstable-pod64c722c7_d4be_4bb9_b012_c75de5e691ec.slice
kubepods-burstable-pod70c56e1f_bdfc_43b5_80bc_3df41ec3f867.slice                                 loaded active active    libcontainer container kubepods-burstable-pod70c56e1f_bdfc_43b5_80bc_3df41ec3f867.slice
kubepods-burstable-pod813b725fc7b5f5c75c918468ed168956.slice                                     loaded active active    libcontainer container kubepods-burstable-pod813b725fc7b5f5c75c918468ed168956.slice
kubepods-burstable-pod976a77011933b53459b13d4a85fc75b8.slice                                     loaded active active    libcontainer container kubepods-burstable-pod976a77011933b53459b13d4a85fc75b8.slice
kubepods-burstable-pode7bf016b_a628_42cd_be4d_50a4f22ff1fa.slice                                 loaded active active    libcontainer container kubepods-burstable-pode7bf016b_a628_42cd_be4d_50a4f22ff1fa.slice
kubepods-burstable-podf497fcfa_a891_4076_add5_56c977a59245.slice                                 loaded active active    libcontainer container kubepods-burstable-podf497fcfa_a891_4076_add5_56c977a59245.slice
kubepods-burstable-podfab40516_24e2_43bb_baa6_fde815f7ffbb.slice                                 loaded active active    libcontainer container kubepods-burstable-podfab40516_24e2_43bb_baa6_fde815f7ffbb.slice
kubepods-burstable-podfbec7684_9328_4130_baca_1c640a6dcf3e.slice                                 loaded active active    libcontainer container kubepods-burstable-podfbec7684_9328_4130_baca_1c640a6dcf3e.slice
kubepods-burstable.slice                                                                         loaded active active    libcontainer container kubepods-burstable.slice
kubepods.slice                                                                                   loaded active active    libcontainer container kubepods.slice
________________________________________________________________________________________________________________________




systemctl list-units filtered by pod: post cleanup:
________________________________________________________________________________________________________________________
 

________________________________________________________________________________________________________________________


   Running mount in case kubeadm umounts kubelet due to bug
mount: /dev/mapper/vg0-var_lib_kubelet is already mounted or /var/lib/kubelet busy
       /dev/mapper/vg0-var_lib_kubelet is already mounted on /var/lib/kubelet
        Checking test nfs: check if exists: /mnt/nfsshare
       no process running: /usr/bin/kubelet    
   


------------------------------    removing packages: kubelet kubeadm kubectl from system    ------------------------------


yum version unlock:  kubelet kubeadm kubectl:
________________________________________________________________________________________________________________________
 
Loaded plugins: fastestmirror, remove-with-leaves, versionlock
Deleting versionlock for: 0:kubectl-1.21.5-0.*
Deleting versionlock for: 0:kubeadm-1.21.5-0.*
Deleting versionlock for: 0:kubelet-1.21.5-0.*
versionlock deleted: 3
________________________________________________________________________________________________________________________


Loaded plugins: fastestmirror, remove-with-leaves, versionlock
Resolving Dependencies
--> Running transaction check
---> Package kubeadm.x86_64 0:1.21.5-0 will be erased
---> Package kubectl.x86_64 0:1.21.5-0 will be erased
---> Package kubelet.x86_64 0:1.21.5-0 will be erased
--> Processing Dependency: kubelet for package: kubernetes-cni-0.8.7-0.x86_64
--> Running transaction check
---> Package kubernetes-cni.x86_64 0:0.8.7-0 will be erased
--> Finished Dependency Resolution
removing conntrack-tools-1.4.4-7.el7.x86_64. It is not required by anything else.
removing socat-1.7.3.2-2.el7.x86_64. It is not required by anything else.
removing cri-tools-1.19.0-0.x86_64. It is not required by anything else.
removing libnetfilter_cthelper-1.0.0-11.el7.x86_64. It is not required by anything else.
removing libnetfilter_cttimeout-1.0.0-7.el7.x86_64. It is not required by anything else.
removing libnetfilter_queue-1.0.2-2.el7_2.x86_64. It is not required by anything else.
--> Running transaction check
---> Package conntrack-tools.x86_64 0:1.4.4-7.el7 will be erased
---> Package cri-tools.x86_64 0:1.19.0-0 will be erased
---> Package libnetfilter_cthelper.x86_64 0:1.0.0-11.el7 will be erased
---> Package libnetfilter_cttimeout.x86_64 0:1.0.0-7.el7 will be erased
---> Package libnetfilter_queue.x86_64 0:1.0.2-2.el7_2 will be erased
---> Package socat.x86_64 0:1.7.3.2-2.el7 will be erased
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package                 Arch    Version           Repository              Size
================================================================================
Removing:
 conntrack-tools         x86_64  1.4.4-7.el7       @base                  550 k
 cri-tools               x86_64  1.19.0-0          @kubernetes-community   23 M
 kubeadm                 x86_64  1.21.5-0          @kubernetes-community   43 M
 kubectl                 x86_64  1.21.5-0          @kubernetes-community   44 M
 kubelet                 x86_64  1.21.5-0          @kubernetes-community  113 M
 libnetfilter_cthelper   x86_64  1.0.0-11.el7      @base                   35 k
 libnetfilter_cttimeout  x86_64  1.0.0-7.el7       @base                   39 k
 libnetfilter_queue      x86_64  1.0.2-2.el7_2     @base                   45 k
 socat                   x86_64  1.7.3.2-2.el7     @base                  1.1 M
Removing for dependencies:
 kubernetes-cni          x86_64  0.8.7-0           @kubernetes-community   55 M

Transaction Summary
================================================================================
Remove  9 Packages (+1 Dependent package)

Installed size: 280 M
Downloading packages:
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Erasing    : kubeadm-1.21.5-0.x86_64                                     1/10 
  Erasing    : kubelet-1.21.5-0.x86_64                                     2/10 
  Erasing    : kubernetes-cni-0.8.7-0.x86_64                               3/10 
  Erasing    : cri-tools-1.19.0-0.x86_64                                   4/10 
  Erasing    : kubectl-1.21.5-0.x86_64                                     5/10 
  Erasing    : conntrack-tools-1.4.4-7.el7.x86_64                          6/10 
  Erasing    : libnetfilter_cthelper-1.0.0-11.el7.x86_64                   7/10 
  Erasing    : libnetfilter_cttimeout-1.0.0-7.el7.x86_64                   8/10 
  Erasing    : libnetfilter_queue-1.0.2-2.el7_2.x86_64                     9/10 
  Erasing    : socat-1.7.3.2-2.el7.x86_64                                 10/10 
  Verifying  : cri-tools-1.19.0-0.x86_64                                   1/10 
  Verifying  : kubectl-1.21.5-0.x86_64                                     2/10 
  Verifying  : conntrack-tools-1.4.4-7.el7.x86_64                          3/10 
  Verifying  : kubernetes-cni-0.8.7-0.x86_64                               4/10 
  Verifying  : libnetfilter_queue-1.0.2-2.el7_2.x86_64                     5/10 
  Verifying  : libnetfilter_cttimeout-1.0.0-7.el7.x86_64                   6/10 
  Verifying  : kubelet-1.21.5-0.x86_64                                     7/10 
  Verifying  : libnetfilter_cthelper-1.0.0-11.el7.x86_64                   8/10 
  Verifying  : socat-1.7.3.2-2.el7.x86_64                                  9/10 
  Verifying  : kubeadm-1.21.5-0.x86_64                                    10/10 

Removed:
  conntrack-tools.x86_64 0:1.4.4-7.el7                                          
  cri-tools.x86_64 0:1.19.0-0                                                   
  kubeadm.x86_64 0:1.21.5-0                                                     
  kubectl.x86_64 0:1.21.5-0                                                     
  kubelet.x86_64 0:1.21.5-0                                                     
  libnetfilter_cthelper.x86_64 0:1.0.0-11.el7                                   
  libnetfilter_cttimeout.x86_64 0:1.0.0-7.el7                                   
  libnetfilter_queue.x86_64 0:1.0.2-2.el7_2                                     
  socat.x86_64 0:1.7.3.2-2.el7                                                  

Dependency Removed:
  kubernetes-cni.x86_64 0:0.8.7-0                                               

Complete!
                      yum: removing /etc/yum.repos.d/kubernetes*
removed ‘/etc/yum.repos.d/kubernetes-el7.repo’


-----------------------------------------------    Cleaning file system    -----------------------------------------------
   Removing '/root/.kube' ...
   Removing '/etc/kubernetes' ...
   Removing '/var/lib/etcd' ...
   Removing '/etc/cni' ...
   Removing '/var/run/calico' ...
   Removing '/var/lib/calico' ...
   Waiting for api server port to be free

________________________________________________________________________________________________________________________
 
wait_for_port_free kubernetes api server - waiting for filter: '10250' to not be found in 'ss --numeric --processes'  (--listen) 
________________________________________________________________________________________________________________________

   attempt 1 of 10: found: '0'

   No remaining instances of '10250'


--------------------------------------------------    Docker cleaner    --------------------------------------------------
               containers: 0                   
               imageCount: 15                  
                   docker: removing all images 
Untagged: csapplatform/test-app:latest
Untagged: csapplatform/test-app@sha256:ab53a8f6481faa6141db4fe3c8c3bd174972d8bc69a1b62b49afd122d613cae6
Deleted: sha256:0759d461332a073b33bafd3c55d7503389e73b958f05bca16471cf4eef4cdadd
Deleted: sha256:5edf9800abfe3302314cb99f935cbc1ee50c15c4dbb55dfe12da3d2d2acf5a1a
Deleted: sha256:893e85aa66405834781ef6554ebbf969e25039deb82660141e4a09563b93b933
Deleted: sha256:a84e91779ccaa58c441ce0ff957a475b5d322cddb80afa0e15b6da0b30d61027
Deleted: sha256:a5e47d77c4562888bdc65680227d2a4745f7c302f9ae86b1a7c8fc8fbf3fe739
Deleted: sha256:b6873c0f832ce9f7ba2f0daa7b1f74e6470ff0fd10837d0694299bf09df76d12
Deleted: sha256:8782df55e9554286c6a25abe7b94e220704cbd6fa4378a75e67bdfd33d8db92a
Deleted: sha256:559a43cff01fc65822d7418b75f2b681399aaf0b042a09a035c48813390b568d
Deleted: sha256:1855256707116c0c229fec2d3a60bce4a11fdfc8b0bffa9663c84e69ec326160
Untagged: k8s.gcr.io/kube-apiserver:v1.21.5
Untagged: k8s.gcr.io/kube-apiserver@sha256:2a88e173873a9870bea873f3907557aefee3fe6887859b648cea06a38fa08227
Deleted: sha256:7b2ac941d4c3053c5d5b9ccaf9de1eb50c2f086b7f0461ff37d22d26c7ab14e4
Deleted: sha256:4ea64bf33ab00286ac080aecacfc9aab9b371d4193a20f4b7ac5d3baa6323ded
Untagged: k8s.gcr.io/kube-scheduler:v1.21.5
Untagged: k8s.gcr.io/kube-scheduler@sha256:af426d1982a88ed5a4facd0cac3d670fee77575ed9d7cf5e98dc7b653f8f8ceb
Deleted: sha256:8e60ea3644d6dd6c1ed564f36ab9ef7bf19bfde909a5dcc4d974ac21ea1b3b3e
Deleted: sha256:245562cf2b3b90d6a183a3066c35125a1fd1ef0e07189f9496ce4fbab54bfa40
Untagged: k8s.gcr.io/kube-controller-manager:v1.21.5
Untagged: k8s.gcr.io/kube-controller-manager@sha256:1c3ae19287a122c4d58b6b7ffb030ea8962edfae798d9986445f85cdc1de1844
Deleted: sha256:184ef4d127b40e20fe2fee7bc542de289e083a62e929d07346fc6a643c583659
Deleted: sha256:6655718c417c86ff7b65b3d2b8ab6fd48b43a01fb7b58ef90b3b8a301623e99b
Deleted: sha256:a806f5b7bc3f9778a94397b1a32c3f383ab83f9f3a95df96ced77d76f7f6622a
Deleted: sha256:16679402dc206c982b5552ab8de7d898547100e5468be29d4f67d393c0eadfdb
Untagged: k8s.gcr.io/kube-proxy:v1.21.5
Untagged: k8s.gcr.io/kube-proxy@sha256:b9f3f8764f5b74085edbed44202aa83dab3555638ea9de182b9f79b6728bee5b
Deleted: sha256:e08abd2be7302b7de4cc9d06bc6045be005c870f93065814da1d761980f7218d
Deleted: sha256:705f37a2bdd125ae29c295812f47a6c11ee29e98e3e0a492db6bc0284fe4494f
Deleted: sha256:48b90c7688a2c85d7081a437ecba5cb706fbaa98b09def0b206dbbe39e3af558
Untagged: fluent/fluentd-kubernetes-daemonset:v1.14.0-debian-elasticsearch7-1.1
Untagged: fluent/fluentd-kubernetes-daemonset@sha256:a4a8c55a4b0e5d9300ff6099a6cdc9cdbd6a96954acc6087a04d4e64601a03c0
Deleted: sha256:af2b8b697e28f011089a8a7b4f2cfd34939bfc0af188605bd962f025298891cf
Deleted: sha256:18417ffaf4768a0a37cd47e48ab3bd4ffae2287211227bb0062e8b47db97415d
Deleted: sha256:56da23d32984db6f93758f9a4875b5be45c5a60a770493ea192e7311377a1219
Deleted: sha256:935f152cd572142347fcb3254d12394a0b6d9ac966a9c3793d6113d7a134e6b3
Deleted: sha256:95397f956738159b2d8b58a346d3b6f999ec91980313fe4f15567c7a5c84be00
Deleted: sha256:8b20c67d5e30b8971b539c3095530f608091c84b988622cf3e5f7a0a466f56a3
Deleted: sha256:8a60773074f542f5e8c598c601c2d75b1c53a19e9ad1ce1ab146129df129f043
Deleted: sha256:c325f4ea27e9d751a2354f6cb37c3fc7cf65f8b0128011d45d89d9030780952f
Deleted: sha256:93f7c1895f27bade892642e8980b77b0a424f3d333177f63ce89097bcce3337d
Deleted: sha256:b71b82935e6d22c327f6749a7925518d2aad4abcd8ec0317970a4afed9522f85
Deleted: sha256:b8442bad30dc8d00e7074cc2281c79a1fa1387c43257ec20825e83bf30d1ae1a
Deleted: sha256:2c51875d82756e7ce5813d1b7e6a99ccbfcfa7e89ed3ec68157edf50cc97c315
Deleted: sha256:70a778ed941ab8c9bf5540b76922d5669e5d27b72f190c0fc5136e686dd6df89
Deleted: sha256:612c965a757426e6982c668d9e428c6c740824e10a2c236c9216c1a7aa4fcf3d
Deleted: sha256:b479586363729db3d5b6d1db5275eccdab56d0110402abdafaa3c908ff853edd
Deleted: sha256:b20b8ea0c465075a5c5d059456a03a4f83b27d625df860f6ba1ae00c7a2fc13e
Deleted: sha256:54d397397aefcdcf0e1464a0678f536aecc991860cf29f99c84eb42d25076c2a
Deleted: sha256:c843a7c114c4969ecf16fc03009deb71e4cdd6f66e500aedf143264ba6576cdf
Deleted: sha256:191655971f23cba6fa0c4024cde85aa4be92f4fb53cc3655ca91c5adb586c191
Deleted: sha256:d30075c08dde5bc51c00b64bc9dcead47b10f6bd46d9c033ebb0b59418783b42
Deleted: sha256:80b925afc53e9c904c0e351bd13b1bc7e7823ece9c67e1d3ef169f409971e072
Deleted: sha256:f68ef921efae588b3dd5cc466a1ca9c94c24785f1fa9420bea15ecc2dedbe781
Untagged: quay.io/brancz/kube-rbac-proxy:v0.11.0
Untagged: quay.io/brancz/kube-rbac-proxy@sha256:b62289c3f3f883ee76dd4e8879042dd19abff743340e451cb59f9654fc472e4f
Deleted: sha256:29589495df8d994d4b8b7a59053569a43fb35c001fdf151984b225cbf4718d32
Deleted: sha256:445fe7592d9ea57290f3d5efc90f8b392147bb51b1ae8326e58def101c72aa88
Deleted: sha256:07363fa8421000ad294c2881d17b0535aabdd17ced2a874eb354a9d8514d3d59
Untagged: quay.io/prometheus/node-exporter:v1.2.2
Untagged: quay.io/prometheus/node-exporter@sha256:a990408ed288669bbad5b5b374fe1584e54825cde4a911c1a3d6301a907a030c
Deleted: sha256:0fafea14985942e880dd5b7df98f97f51a2ac25a2eb901a78e53e8b21cfb21c2
Deleted: sha256:6ed7f0a2d8f2ffad4ea1bccbde5d0bcd8da19ebade2ad497815aa8e25efa5200
Deleted: sha256:c412f31db56f989d5d559f6311cf9e2197872390bd13b893353fc1c1a8679984
Deleted: sha256:36b45d63da70799f32c6e82de9be2e75167099b010def8771cf847c0e4c9c975
Untagged: k8s.gcr.io/ingress-nginx/controller@sha256:a1e4efc107be0bb78f32eaec37bef17d7a0c81bec8066cdf2572508d21351d0b
Deleted: sha256:bf621a764db545fb64e7681c42e44ef33ad58165696359fbd26edc9a7e74a0c5
Deleted: sha256:2a0fdcd4b965f5341fb4b9ef072bc4f9abfefe4c18bd2eeccf7618adfdf97e94
Deleted: sha256:c119c7395046c7109463a45e3ca3537c673b9b502f05d366abf0c8cb43868562
Deleted: sha256:fc8d65aebe0c956524ba98efd96a98828d0c8b87c5dcdd82f4002b9000045674
Deleted: sha256:5515b2175cc0c1c13b70381337939a83119e9f8319e5b5c47add4fb094b2c626
Deleted: sha256:a45418a0d21cdab33563db6486406063b4a37ead99a0ee50ed12204824672f2c
Deleted: sha256:be1a72861b36532a5b25cea219ce948ed8287724b9a80be9cb07f24ee57ee7d2
Deleted: sha256:45d6568c35497e878c6df73fdc37a1c4cd1e41d95726ef2b91fe93bd1d710c7f
Deleted: sha256:7e30dc9b3d0348ccff50d2b9274c0de2349400329c83a4e3f875ec24d89901f3
Deleted: sha256:50b3239cbc9bf52910305743acffe556c01e5ca26b4d45230ebb61af03624ce1
Deleted: sha256:51fd880a8c3f74d651e043f0886b4be4a9eea40b93f7883371e759cc85d5b570
Deleted: sha256:4caad879642304dd6f69aa3047ceb965a516e525a54fff4c108c6099eed4f198
Deleted: sha256:e165fc745f6031851c6de042a2d5162ad21d5f71ffa31fd2215b672535205f3b
Deleted: sha256:145fbfd6eeb86c53b56011192a19a876c0c379b79020ed80f85fe491b73a3bf7
Deleted: sha256:b2d5eeeaba3a22b9b8aa97261957974a6bd65274ebd43e1d81d0a7b8b752b116
Untagged: calico/node:v3.18.0
Untagged: calico/node@sha256:e207db848adb688ae3edac439c650b0ec44c0675efc3b735721f7541e0320100
Deleted: sha256:5a7c4970fbc29f122f97f65426add223d4da1253b63b6a02ab98ae0d27f4b3f5
Deleted: sha256:c19b81a150f09b94fb04aea7ebb777c97fe6adff9668a3aa0ee4c6d9e17e1acb
Deleted: sha256:e41d494538a1468ce2562ef44023af623c99bfc78a14b678dcb246c8ce33edbd
Untagged: calico/kube-controllers:v3.18.0
Untagged: calico/kube-controllers@sha256:12515fb6e2f35a2ce86133cb2f17fa8039381c9ac031c2b300af398f8589651f
Deleted: sha256:9a154323fbf74983ed091e9ab196ed16d720aab79d1dd88d3cd9b7c43721dc38
Deleted: sha256:e32bc5b3cb790f9a24ac7d86dfb59d272bca2c963a968d1ac076cd93c8a755a8
Deleted: sha256:5b36ab4cc6d089d23c7d0c66da84103c6927838a7502c65514df206a0ab6b202
Deleted: sha256:aafb089d72d0d255d0f6686be3bbe10212b5e44bdc78dc72278009b9887ee946
Deleted: sha256:df192152c1d4140e5d5f968c2e81c75798333df472368bc4c528cb9c9b4ae596
Untagged: k8s.gcr.io/pause:3.4.1
Untagged: k8s.gcr.io/pause@sha256:6c3835cab3980f11b83277305d0d736051c32b17606f5ec59f1dda67c9ba3810
Deleted: sha256:0f8457a4c2ecaceac160805013dc3c61c63a1ff3dee74a473a36249a748e0253
Deleted: sha256:915e8870f7d1d4024c7dcbd1b5d50fe34c526a1545d738a988817ae793d68503
Untagged: k8s.gcr.io/coredns/coredns:v1.8.0
Untagged: k8s.gcr.io/coredns/coredns@sha256:cc8fb77bc2a0541949d1d9320a641b82fd392b0d3d8145469ca4709ae769980e
Deleted: sha256:296a6d5035e2d6919249e02709a488d680ddca91357602bd65e605eac967b899
Deleted: sha256:ca6a7c5e057ea6ce85926f47f1b5d76eaf48ab262cf56d1e021d07e8d190950f
Deleted: sha256:225df95e717ceb672de0e45aa49f352eace21512240205972aca0fccc9612722
Untagged: k8s.gcr.io/etcd:3.4.13-0
Untagged: k8s.gcr.io/etcd@sha256:4ad90a11b55313b182afc186b9876c8e891531b8db4c9bf1541953021618d0e2
Deleted: sha256:0369cf4303ffdb467dc219990960a9baa8512a54b0ad9283eaf55bd6c0adb934
Deleted: sha256:f3cecccfe2bea1cbd18db5eae847c3a9c8253663bf30a41288f541dc1470b41e
Deleted: sha256:a03fdfe95db0baad20d1170a5fd176873e8adc7fcab86dc638d60bcbac54553b
Deleted: sha256:d2374d0a05c42f2237ce15e9211e0a34590d487b98fd0120034dc86b995b7cce
Deleted: sha256:51cd589a7dc43b7d504cb02feb86e92b6033c225c960c42ebd05aca6fbae92c0
Deleted: sha256:d72a74c56330b347f7d18b64d2effd93edd695fde25dc301d52c37efbcf4844e
Warning: Stopping docker.service, but it can still be activated by:
  docker.socket
       no process running: /usr/bin/dockerd    
   


-----------------------------------------    removing docker rpms from system    -----------------------------------------


yum version unlock:  lvm2* docker-ce docker-ce-cli:
________________________________________________________________________________________________________________________
 
Loaded plugins: fastestmirror, remove-with-leaves, versionlock
Deleting versionlock for: 3:docker-ce-20.10.6-3.el7.*
versionlock deleted: 1
________________________________________________________________________________________________________________________


Loaded plugins: fastestmirror, remove-with-leaves, versionlock
Resolving Dependencies
--> Running transaction check
---> Package docker-ce.x86_64 3:20.10.6-3.el7 will be erased
--> Processing Dependency: docker-ce for package: docker-ce-rootless-extras-20.10.11-3.el7.x86_64
---> Package docker-ce-cli.x86_64 1:20.10.11-3.el7 will be erased
--> Processing Dependency: docker-ce-cli for package: docker-scan-plugin-0.9.0-3.el7.x86_64
--> Running transaction check
---> Package docker-ce-rootless-extras.x86_64 0:20.10.11-3.el7 will be erased
---> Package docker-scan-plugin.x86_64 0:0.9.0-3.el7 will be erased
--> Finished Dependency Resolution
removing fuse-overlayfs-0.7.2-6.el7_8.x86_64. It is not required by anything else.
removing slirp4netns-0.4.3-4.el7_8.x86_64. It is not required by anything else.
removing containerd.io-1.4.12-3.1.el7.x86_64. It is not required by anything else.
removing fuse3-libs-3.6.1-4.el7.x86_64. It is not required by anything else.
removing 2:container-selinux-2.119.2-1.911c772.el7_8.noarch. It is not required by anything else.
removing policycoreutils-python-2.5-34.el7.x86_64. It is not required by anything else.
removing libcgroup-0.41-21.el7.x86_64. It is not required by anything else.
removing audit-libs-python-2.8.5-4.el7.x86_64. It is not required by anything else.
removing checkpolicy-2.5-8.el7.x86_64. It is not required by anything else.
removing setools-libs-3.3.8-4.el7.x86_64. It is not required by anything else.
removing libsemanage-python-2.5-14.el7.x86_64. It is not required by anything else.
removing python-IPy-0.75-6.el7.noarch. It is not required by anything else.
--> Running transaction check
---> Package audit-libs-python.x86_64 0:2.8.5-4.el7 will be erased
---> Package checkpolicy.x86_64 0:2.5-8.el7 will be erased
---> Package container-selinux.noarch 2:2.119.2-1.911c772.el7_8 will be erased
---> Package containerd.io.x86_64 0:1.4.12-3.1.el7 will be erased
---> Package fuse-overlayfs.x86_64 0:0.7.2-6.el7_8 will be erased
---> Package fuse3-libs.x86_64 0:3.6.1-4.el7 will be erased
---> Package libcgroup.x86_64 0:0.41-21.el7 will be erased
---> Package libsemanage-python.x86_64 0:2.5-14.el7 will be erased
---> Package policycoreutils-python.x86_64 0:2.5-34.el7 will be erased
---> Package python-IPy.noarch 0:0.75-6.el7 will be erased
---> Package setools-libs.x86_64 0:3.3.8-4.el7 will be erased
---> Package slirp4netns.x86_64 0:0.4.3-4.el7_8 will be erased
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package             Arch   Version           Repository                   Size
================================================================================
Removing:
 audit-libs-python   x86_64 2.8.5-4.el7       @base                       316 k
 checkpolicy         x86_64 2.5-8.el7         @base                       1.2 M
 container-selinux   noarch 2:2.119.2-1.911c772.el7_8
                                              @extras                      41 k
 containerd.io       x86_64 1.4.12-3.1.el7    @docker-ce-stable-community 108 M
 docker-ce           x86_64 3:20.10.6-3.el7   @docker-ce-stable-community 115 M
 docker-ce-cli       x86_64 1:20.10.11-3.el7  @docker-ce-stable-community 139 M
 fuse-overlayfs      x86_64 0.7.2-6.el7_8     @extras                     116 k
 fuse3-libs          x86_64 3.6.1-4.el7       @extras                     270 k
 libcgroup           x86_64 0.41-21.el7       @base                       134 k
 libsemanage-python  x86_64 2.5-14.el7        @base                       441 k
 policycoreutils-python
                     x86_64 2.5-34.el7        @base                       1.2 M
 python-IPy          noarch 0.75-6.el7        @base                       119 k
 setools-libs        x86_64 3.3.8-4.el7       @base                       1.8 M
 slirp4netns         x86_64 0.4.3-4.el7_8     @extras                     169 k
Removing for dependencies:
 docker-ce-rootless-extras
                     x86_64 20.10.11-3.el7    @docker-ce-stable-community  20 M
 docker-scan-plugin  x86_64 0.9.0-3.el7       @docker-ce-stable-community  13 M

Transaction Summary
================================================================================
Remove  14 Packages (+2 Dependent packages)

Installed size: 401 M
Downloading packages:
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Erasing    : docker-ce-rootless-extras-20.10.11-3.el7.x86_64             1/16 
  Erasing    : 3:docker-ce-20.10.6-3.el7.x86_64                            2/16 
  Erasing    : containerd.io-1.4.12-3.1.el7.x86_64                         3/16 
  Erasing    : 2:container-selinux-2.119.2-1.911c772.el7_8.noarch          4/16 
  Erasing    : policycoreutils-python-2.5-34.el7.x86_64                    5/16 
  Erasing    : docker-scan-plugin-0.9.0-3.el7.x86_64                       6/16 
  Erasing    : 1:docker-ce-cli-20.10.11-3.el7.x86_64                       7/16 
  Erasing    : fuse-overlayfs-0.7.2-6.el7_8.x86_64                         8/16 
  Erasing    : python-IPy-0.75-6.el7.noarch                                9/16 
  Erasing    : fuse3-libs-3.6.1-4.el7.x86_64                              10/16 
  Erasing    : audit-libs-python-2.8.5-4.el7.x86_64                       11/16 
  Erasing    : checkpolicy-2.5-8.el7.x86_64                               12/16 
  Erasing    : setools-libs-3.3.8-4.el7.x86_64                            13/16 
  Erasing    : libcgroup-0.41-21.el7.x86_64                               14/16 
  Erasing    : libsemanage-python-2.5-14.el7.x86_64                       15/16 
  Erasing    : slirp4netns-0.4.3-4.el7_8.x86_64                           16/16 
  Verifying  : 1:docker-ce-cli-20.10.11-3.el7.x86_64                       1/16 
  Verifying  : docker-scan-plugin-0.9.0-3.el7.x86_64                       2/16 
  Verifying  : fuse3-libs-3.6.1-4.el7.x86_64                               3/16 
  Verifying  : fuse-overlayfs-0.7.2-6.el7_8.x86_64                         4/16 
  Verifying  : libsemanage-python-2.5-14.el7.x86_64                        5/16 
  Verifying  : 3:docker-ce-20.10.6-3.el7.x86_64                            6/16 
  Verifying  : slirp4netns-0.4.3-4.el7_8.x86_64                            7/16 
  Verifying  : 2:container-selinux-2.119.2-1.911c772.el7_8.noarch          8/16 
  Verifying  : python-IPy-0.75-6.el7.noarch                                9/16 
  Verifying  : checkpolicy-2.5-8.el7.x86_64                               10/16 
  Verifying  : docker-ce-rootless-extras-20.10.11-3.el7.x86_64            11/16 
  Verifying  : policycoreutils-python-2.5-34.el7.x86_64                   12/16 
  Verifying  : audit-libs-python-2.8.5-4.el7.x86_64                       13/16 
  Verifying  : setools-libs-3.3.8-4.el7.x86_64                            14/16 
  Verifying  : containerd.io-1.4.12-3.1.el7.x86_64                        15/16 
  Verifying  : libcgroup-0.41-21.el7.x86_64                               16/16 

Removed:
  audit-libs-python.x86_64 0:2.8.5-4.el7                                        
  checkpolicy.x86_64 0:2.5-8.el7                                                
  container-selinux.noarch 2:2.119.2-1.911c772.el7_8                            
  containerd.io.x86_64 0:1.4.12-3.1.el7                                         
  docker-ce.x86_64 3:20.10.6-3.el7                                              
  docker-ce-cli.x86_64 1:20.10.11-3.el7                                         
  fuse-overlayfs.x86_64 0:0.7.2-6.el7_8                                         
  fuse3-libs.x86_64 0:3.6.1-4.el7                                               
  libcgroup.x86_64 0:0.41-21.el7                                                
  libsemanage-python.x86_64 0:2.5-14.el7                                        
  policycoreutils-python.x86_64 0:2.5-34.el7                                    
  python-IPy.noarch 0:0.75-6.el7                                                
  setools-libs.x86_64 0:3.3.8-4.el7                                             
  slirp4netns.x86_64 0:0.4.3-4.el7_8                                            

Dependency Removed:
  docker-ce-rootless-extras.x86_64 0:20.10.11-3.el7                             
  docker-scan-plugin.x86_64 0:0.9.0-3.el7                                       

Complete!


----------------------------------------    removing /etc/yum.repos.d/docker*    ----------------------------------------
removed ‘/etc/yum.repos.d/docker-ce.repo’
                systemctl: Removing start up configuration in /etc/systemd/system/docker.service.d
removed ‘/etc/systemd/system/docker.service.d/docker.conf’
removed directory: ‘/etc/systemd/system/docker.service.d’
                 skipping: device-mapper-persistent-data - clean manually if required


------------------------    removing all virtual interfaces:  starting with br, cali, and tunl    ------------------------


------------------------------------------    Remaining Network Interfaces:    ------------------------------------------
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:95:a7:ef brd ff:ff:ff:ff:ff:ff
    inet 10.22.14.244/22 brd 10.22.15.255 scope global noprefixroute dynamic ens192
       valid_lft 411680sec preferred_lft 411680sec
    inet6 fe80::250:56ff:fe95:a7ef/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
7: tunl0@NONE: <NOARP,UP,LOWER_UP> mtu 1440 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ipip 0.0.0.0 brd 0.0.0.0
    inet 192.168.203.64/32 brd 192.168.203.64 scope global tunl0
       valid_lft forever preferred_lft forever
5296: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 02:42:bf:f4:ca:3a brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever


----------------------------------    Removing routes containing either 'bird|cali'    ----------------------------------


--------------------------    Remaining routes, to clean up: 'ip route del <line-from-list>'    --------------------------
default via 10.22.12.1 dev ens192 proto dhcp metric 100 
10.22.12.0/22 dev ens192 proto kernel scope link src 10.22.14.244 metric 100 


-------------------------------------------------    Purging iptable    -------------------------------------------------


-----------------------------------------------    cleaning up iptables    -----------------------------------------------
             table filter: found '273' routes  
               post flush: '3' remain.         
                table nat: found '47' routes   
               post flush: '4' remain.         
             table mangle: found '21' routes   
               post flush: '5' remain.         
                table raw: found '16' routes   
               post flush: '2' remain.         
                     Note: view details using 'iptables --list-rules'


-----------------------------------------    Removing docker folder contents    -----------------------------------------
               Unmounting: mounts underneath: '/var/lib/docker'
              mounts   [Passed]   found: 13 filesystems
                 removing: '/var/lib/docker/*' 
    cleanLocalItemsOnly(): folder: /var/lib/docker contains: '214' items, and '214' are local filesystem
                     note: no mount points detected - recusively removing contents of /var/lib/docker


------------------------------------------    Checking for running processes    ------------------------------------------
                user csap: Running killall and pkill on user
           /opt/csap/java: no matches found    
                   docker: no matches found    
               containerd: no matches found    
          /usr/bin/conmon: no matches found    
                   podman: no matches found    
                  kubelet: no matches found    
                    httpd: no matches found    
                   mpstat: no matches found    
                /opt/csap: no matches found    
   

clean_up_process_count:
          Process Pattern: count               
           /opt/csap/java: 0                   
                   docker: 0                   
               containerd: 0                   
          /usr/bin/conmon: 0                   
                   podman: 0                   
                  kubelet: 0                   
                    httpd: 0                   
                   mpstat: 0                   
                /opt/csap: 0                   
                    Total: 0                   
   



--------------------------------    Pre clean process matches: '19', post clean: '0'     --------------------------------


processes listing:
________________________________________________________________________________________________________________________
 
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  1  2020 ?        5-12:22:04 /usr/lib/systemd/systemd --system --deserialize 20
root       348     1  0 May04 ?        00:00:00 /usr/sbin/lvmetad -f
root       703     1  0  2020 ?        00:00:39 /usr/lib/systemd/systemd-udevd
root       935     1  0  2020 ?        01:44:16 /sbin/auditd
dbus       957     1  0  2020 ?        2-18:51:28 /usr/bin/dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation
root       959     1  0  2020 ?        08:20:35 /usr/sbin/NetworkManager --no-daemon
root       960     1  0  2020 ?        01:01:39 /usr/sbin/irqbalance --foreground
polkitd    962     1  0  2020 ?        12:17:31 /usr/lib/polkit-1/polkitd --no-debug
root       965     1  0  2020 ?        1-01:04:35 /usr/lib/systemd/systemd-logind
root       966     1  0  2020 ?        00:00:00 /usr/bin/VGAuthService -s
root       967     1  0  2020 ?        12:34:29 /usr/bin/vmtoolsd
root       977     1  0  2020 ?        00:00:00 /usr/sbin/gssproxy -D
rpc        978     1  0  2020 ?        00:00:59 /sbin/rpcbind -w
root      1292     1  0  2020 ?        00:00:16 /usr/sbin/sshd -D
root      1293     1  0  2020 ?        01:03:07 /usr/bin/python2 -Es /usr/sbin/tuned -l -P
root      1300     1  0  2020 ?        06:53:09 /usr/sbin/rsyslogd -n
rpcuser   1345     1  0  2020 ?        00:00:00 /usr/sbin/rpc.statd
root      1499     1  0  2020 tty1     00:00:00 /sbin/agetty --noclear tty1 linux
root      2351   959  0  2020 ?        00:00:02 /sbin/dhclient -d -q -sf /usr/libexec/nm-dhcp-helper -pf /var/run/dhclient-ens192.pid -lf /var/lib/NetworkManager/dhclient-03da7500-2101-c722-2438-d0d006c28c73-ens192.lease -cf /var/lib/NetworkManager/dhclient-ens192.conf ens192
postfix   2567  2626  0 10:22 ?        00:00:00 pickup -l -t unix -u
root      2626     1  0  2020 ?        00:10:48 /usr/libexec/postfix/master -w
postfix   2629  2626  0  2020 ?        00:02:04 qmgr -l -t unix -u
root      7626     1  0  2020 ?        00:10:29 /usr/sbin/crond -n
root     11316     1  0 Aug12 ?        09:22:30 /usr/lib/systemd/systemd-journald
root     24688     1  0 11:56 ?        00:00:00 /bin/bash installer/install.sh -noPrompt -runCleanUp -deleteContainers -installDisk default -installCsap default -skipOs -ignorePreflight -csapDefinition /root/application.zip
root     25622   703  0 11:56 ?        00:00:00 /usr/lib/systemd/systemd-udevd
root     25623   703  0 11:56 ?        00:00:00 /usr/lib/systemd/systemd-udevd
root     25788 24688  0 11:56 ?        00:00:00 /bin/bash installer/install.sh -noPrompt -runCleanUp -deleteContainers -installDisk default -installCsap default -skipOs -ignorePreflight -csapDefinition /root/application.zip
root     25789 25788  0 11:56 ?        00:00:00 ps -ef
chrony   26104     1  0 Mar04 ?        00:01:57 /usr/sbin/chronyd
________________________________________________________________________________________________________________________



* 
**
*** 
**** 
*****  csap preflight 
**** 
*** 
** 
*
             network   [Passed]   detected ens192
        distribution   [Passed]   discovered CentOS
             version   [Passed]   discovered 7.8.2003
            packages   [Passed]   found 520 packages, maximum is 600 
              mounts   [Passed]   found: 13 filesystems
          filesystem   [Passed]    verified 16G /run, size: 16
          filesystem   [Passed]    verified 69G /var/lib/docker, size: 69
          filesystem   [Passed]    verified 30G /var/lib/kubelet, size: 30
          filesystem   [Passed]    verified 25G /opt, size: 25
             process   [Passed]   found 31 processes, maximum is 55 
             process   [Passed]   no csap processes found

________________________________________________________________________________________________________________________
 
OS Installation
________________________________________________________________________________________________________________________

              user exists: 'csap', skipping create


 12/08/2021 11:57:02  root@csap-dev04.lab.sensus.net Running: install-csap-sudo.sh



---------    /root/installer/install-csap-sudo.sh - csapUser: 'csap', csapBin: '/opt/csap/csap-platform/bin'     ---------
   removing requiretty to enable webapp maintenance


/etc/sudoers:
________________________________________________________________________________________________________________________
 
csap ALL=NOPASSWD: /usr/bin/pmap
csap ALL=NOPASSWD: /sbin/service
csap ALL=NOPASSWD: /bin/kill
csap ALL=NOPASSWD: /bin/rm
csap ALL=NOPASSWD: /bin/nice
csap ALL=NOPASSWD: /usr/bin/pkill
csap ALL=NOPASSWD: /opt/csap/csap-platform/bin/csap-renice.sh
csap ALL=NOPASSWD: /opt/csap/csap-platform/bin/csap-run-as-root.sh
csap ALL=NOPASSWD: /opt/csap/csap-platform/bin/csap-deploy-as-root.sh
csap ALL=NOPASSWD: /opt/csap/csap-platform/bin/csap-unzip-as-root.sh
________________________________________________________________________________________________________________________




----------------------------------------------    isSkipOsConfiguration    ----------------------------------------------
   skipping configuration of kernel,  security limits and os_package installation
   Verifying required packages are installed: jq tar zip unzip nmap-ncat dos2unix psmisc net-tools wget dos2unix sysstat lsof bind-utils yum-utils yum-plugin-remove-with-leaves yum-plugin-versionlock
                installed: jq                  
                installed: tar                 
                installed: zip                 
                installed: unzip               
                installed: nmap-ncat           
                installed: dos2unix            
                installed: psmisc              
                installed: net-tools           
                installed: wget                
                installed: dos2unix            
                installed: sysstat             
                installed: lsof                
                installed: bind-utils          
                installed: yum-utils           
                installed: yum-plugin-remove-with-leaves
                installed: yum-plugin-versionlock

* 
**
*** 
**** 
*****  Running csap_user_install 
**** 
*** 
** 
*
                 location: '/opt/csap'         
          partition setup: skipped - install will occur under /opt/csap
                 Deleting: /opt/csap           
                     csap: creating /root/installer/simple.bashrc and /root/installer/simple.bash_profile
              permissions: Updating '/opt/csap' to 'csap'
                    certs: no custom certs provided
                   docker: Adding group and membership to avoid a restart if/when docker is installed
                   result: groupadd: group 'docker' already exists Adding user csap to group docker


---------------------------------------    adding permissions for user: 'csap'    ---------------------------------------
# file: /root/installer
# owner: root
# group: root
user::rwx
user:csap:r-x
group::rwx
mask::rwx
other::r-x

# file: csap-host-21.11.zipcsap-host-21.11.zip
# owner: root
# group: root
user::rw-
user:csap:r-x
group::r--
mask::r-x
other::r--

                chmod 755:                     
# file: /root/installer
# owner: root
# group: root
user::rwx
user:csap:r-x
group::rwx
mask::rwx
other::r-x

                chmod 755:                     
# file: /root
# owner: root
# group: root
user::rwx
user:csap:r-x
group::r-x
mask::r-x
other::r-x



------------------    switching to user 'csap' to launch: '/root/installer/installer-csap-user.sh'     ------------------


 12/08/2021 11:57:04  csap@csap-dev04.lab.sensus.net Running: installer-csap-user.sh


* 
**
*** 
**** 
*****  command: '/root/installer/installer-csap-user.sh' 
**** 
*** 
** 
*
   '-noPrompt -runCleanUp -deleteContainers -installDisk default -installCsap default -skipOs -ignorePreflight -csapDefinition /root/application.zip'
                 csapUser: csap                
              installHome: /opt                
              CSAP_FOLDER: /opt/csap/csap-platform
           csapDefinition: /root/application.zip
                 isDocker: false               
           isRunUninstall: false               
       isDeleteContainers: true                
             isRunCleaner: true                
            isHardUmounts: false               
          isSkipAutoStart: false               
           isCsapAutoPlay: false               
                   csapFs: default             
                extraDisk: '' '0'              
                 targetFs: 0                   
                   fsType: ext4                
                  Prompts: false               
                  WARNING: -pass was NOT specified - using default
           reloading libs: Note: this provides shared definitions


 12/08/2021 11:57:04  csap@csap-dev04.lab.sensus.net Running: installer-csap-user.sh

     csapProcessingFolder: /opt/csap           
processesThatMightBeRunning: /opt/csap/java docker containerd /usr/bin/conmon podman kubelet httpd mpstat /opt/csap
              environment: creating csapEnvironmentFile: '/opt/csap/.csapEnvironment'


-----------------------------    Running normal install in current directory: '/opt/csap'    -----------------------------
                Unzipping: /root/installer/../csap-host*.zip to '/opt/csap'
        /opt/csap/.bashrc: copied from /opt/csap/csap-platform/bin/admin.bashrc


 12/08/2021 11:57:08  csap@csap-dev04.lab.sensus.net Running: installer-csap-user.sh



-------------------------------------------------    installing java    -------------------------------------------------
                 creating: '/opt/csap/csap-platform/working/csap-package-java'
mkdir: created directory ‘/opt/csap/csap-platform/working’
mkdir: created directory ‘/opt/csap/csap-platform/working/csap-package-java’
                  loading: /opt/csap/csap-platform/bin/csap-environment.sh, with messages hidden
               extracting: /opt/csap/csap-platform/packages/csap-package-java.zip to /opt/csap/csap-platform/working/csap-package-java
                  loading: /opt/csap/csap-platform/working/csap-package-java/csap-api.sh


------------------------------------------------    CSAP Java Package    ------------------------------------------------
          jdkDistribution: 'OpenJDK11U-jdk_x64_linux_11.0.12_7.tar.gz'
                  version: '11.0.12_7'         
                 invoking: api_service_start, current folder: '/opt/csap/csap-platform/working/csap-package-java'
                 creating: /opt/csap/csap-platform/working/csap-package-java/version/11.0.12_7
mkdir: created directory ‘/opt/csap/csap-platform/working/csap-package-java/version’
mkdir: created directory ‘/opt/csap/csap-platform/working/csap-package-java/version/11.0.12_7’
                   source: /opt/csap/csap-platform/working/csap-package-java
           javaFolderName: openjdk-11.0.12_7   
              installPath: /opt/csap/java/openjdk-11.0.12_7
mkdir: created directory ‘/opt/csap/java’
                java base: /opt/csap/java      
                 deleting: JAVA11_HOME from /opt/csap/.csapEnvironment
       delete_all_in_file: WARNING: no occurences of 'JAVA11_HOME' in '/opt/csap/.csapEnvironment'
           append_file() : line: 'export JAVA11_HOME=/opt/csap/java/openjdk-11.0.12_7' to file: '/opt/csap/.csapEnvironment'
             default java: detected because /opt/csap/csap-platform/working/csap-package-java matches csap-package-java
       delete_all_in_file: WARNING: no occurences of 'JAVA_HOME' in '/opt/csap/.csapEnvironment'
           append_file() : line: 'export JAVA_HOME=/opt/csap/java/openjdk-11.0.12_7' to file: '/opt/csap/.csapEnvironment'
           append_file() : line: 'export PATH=$JAVA_HOME/bin:$PATH' to file: '/opt/csap/.csapEnvironment'
mkdir: created directory ‘temp’
               extracting: /opt/csap/csap-platform/packages/csap-package-java.secondary/*jdk*.tar.gz
              destination: /opt/csap/java/temp 
                   moving: /opt/csap/java/temp to /opt/csap/java/openjdk-11.0.12_7
              permissions: running chmod --recursive 555 /opt/csap/java/openjdk-11.0.12_7


-----------------------------------    setup_definition(): '/root/application.zip'    -----------------------------------


-------------------------    Using local definition file '/root/installer/../application.zip'    -------------------------
                 template: replacing with csap-dev04
      replace_all_in_file: WARNING: no occurences of 'csap_def_template_host' in '/opt/csap/csap-platform/definition/csap-dev-project.json'
           csap-admin.jar: Copying csap-agent.jar to csap-admin.jar as they use the same binary
‘/opt/csap/csap-platform/packages/csap-agent.jar’ -> ‘/opt/csap/csap-platform/packages/csap-admin.jar’


-----------------------------------------    installer-csap-user.sh completed    -----------------------------------------


--------------------------------------    Removing permissions for user: 'csap'    --------------------------------------
# file: /root
# owner: root
# group: root
user::rwx
group::r-x
mask::r-x
other::r-x


* 
**
*** 
**** 
*****  Configuring /etc/systemd/system/csap.service 
**** 
*** 
** 
*
Created symlink from /etc/systemd/system/multi-user.target.wants/csap.service to /etc/systemd/system/csap.service.


------------------------------------------    systemctl status csap.service    ------------------------------------------
● csap.service - Csap Agent Service
   Loaded: loaded (/etc/systemd/system/csap.service; enabled; vendor preset: disabled)
   Active: active (exited) since Wed 2021-12-08 11:57:13 EST; 16ms ago
  Process: 26238 ExecStart=/opt/csap/csap-platform/bin/csap-start.sh -d (code=exited, status=0/SUCCESS)
 Main PID: 26238 (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/csap.service
           └─26448 /opt/csap/java/openjdk-11.0.12_7/bin/java -Dspring.profiles.active=dev,agent,company -Dsun.rmi.transport.tcp.responseTimeout=3000 -XX:MaxMetaspaceSize=144M -Xms512M -Xmx512M -Dorg.csap.needStatefulRestart=yes -DcsapProcessId=csap-agent -DCSAP_FOLDER=/opt/csap/csap-platform -Djava.io.tmpdir=/opt/csap/csap-platform/working/csap-agent/java-io-tmpdir org.springframework.boot.loader.JarLauncher --server.port=8011

Dec 08 11:57:12 csap-dev04.lab.sensus.net csap-start.sh[26238]: *
Dec 08 11:57:12 csap-dev04.lab.sensus.net csap-start.sh[26238]: pwd: /opt/csap/csap-platform/working/csap-agent
Dec 08 11:57:12 csap-dev04.lab.sensus.net csap-start.sh[26238]: useRoot: no
Dec 08 11:57:12 csap-dev04.lab.sensus.net csap-start.sh[26238]: logs: location '/opt/csap/csap-platform/working/csap-agent/logs/console.log', append: 'appendLogs'
Dec 08 11:57:12 csap-dev04.lab.sensus.net csap-start.sh[26238]: Arguments: -Dspring.profiles.active=dev,agent,company -Dsun.rmi.transport.tcp.responseTimeout=3000 -XX:MaxMetaspaceSize=144M -Xms512M -Xmx512M -Dorg.csap.needStatefulRestart=yes  -DcsapProcessId=csap-agent -DCSAP_FOLDER=/opt/csap/csap-platform -Djava.io.tmpdir=/opt/csap/csap-platform/working/csap-agent/java-io-tmpdir org.springframework.boot.loader.JarLauncher  --server.port=8011
Dec 08 11:57:12 csap-dev04.lab.sensus.net csap-start.sh[26238]: return code: 0
Dec 08 11:57:12 csap-dev04.lab.sensus.net csap-start.sh[26238]: pidFile: .pid
Dec 08 11:57:13 csap-dev04.lab.sensus.net csap-start.sh[26238]: *
Dec 08 11:57:13 csap-dev04.lab.sensus.net csap-start.sh[26238]: **
Dec 08 11:57:13 csap-dev04.lab.sensus.net systemd[1]: Started Csap Agent Service.

* 
**
*** 
**** 
*****  CSAP install complete. To validate: http://csap-dev04.lab.sensus.net:8011 
**** 
*** 
** 
*

	
```