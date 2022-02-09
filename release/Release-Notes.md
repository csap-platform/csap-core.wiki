

<!-- ============================================================  -->
<!-- ============    Release            =========================  -->
<!-- ============================================================  -->


***
### CSAP  22.01
***

### Artifacts:
- installer: csap-host-22.01.zip
- components:  csap-core-service:22.01:jar
- available from: [[Docker Images]]

### Summary
- new  [[ Training ]] screen casts

- [[ Service Definition ]] 
  - extended support for resource loading
  - base environments are now included in resource definition (csap-service.yaml and kubernetes.yaml)
  

- Dependencies
  - Kubernetes 1.23.x : https://kubernetes.io/blog/2021/12/07/kubernetes-1-23-release-announcement/
    - calico 3.22:  https://projectcalico.docs.tigera.io/archive/v3.22/release-notes/
    - ingress 1.1.1: https://github.com/kubernetes/ingress-nginx/blob/main/Changelog.md 
  - docker 20.10.12: https://docs.docker.com/engine/release-notes/ 
  - java 17.02:  http://jdk.java.net/17/ 
  - httpd 2.4.51: https://dlcdn.apache.org//httpd/CHANGES_2.4
  - springboot: https://github.com/spring-projects/spring-boot/releases/tag/v2.6.2  



<!-- ============================================================  -->
<!-- ============    Release            =========================  -->
<!-- ============================================================  -->


***
### CSAP  21.11
***

### Artifacts:
- installer: csap-host-21.11.zip
- components:  csap-core-service:21.11:jar
- available from: [[Docker Images]]

### Summary
- [[ Install Notes]]
  - installer templates include data center in a box templates (DCIB): ldap, nfs, git
  - refer to [[ Training ]] screencasts

- [[ Service Definition ]] 
  - extended support for resource loading
  - base environments are now included in resource definition (csap-service.yaml and kubernetes.yaml)
  
- Kubernetes
  - Helm support extended to both application definition, and host dashboard
  - helm adhoc support (view/add/update)
  
- User Interface
  - Themes: open source views defined
  - Service Readmes now available via deployment/service views
  - Deployment / Services View includes instance alerts (can be hidden)
  - help menu revised with latest section notes
  - CLI Runner integrated OS Explorer
  - Container File System browser updated to detect namespace and container names



<!-- ============================================================  -->
<!-- ============    Release            =========================  -->
<!-- ============================================================  -->



***
### CSAP  21.08
***

<a href="release/images/container-logs.png"> 
	<img src="release/images/container-logs.png" width="400" align="right" /> 
</a>

### Artifacts:
- installer: csap-host-21.08.zip
- components:  csap-core-service:21.08:jar
- available from: [[Docker Images]]

### Summary

- [[ SSL Configuration ]] 
  - support self signed certs
  - support concurrent http and https
  
- Kubernetes View Transitions
  - highlights kubernetes status (started, metrics available)
- Container log integration on host explorer




<!-- ============================================================  -->
<!-- ============    Release            =========================  -->
<!-- ============================================================  -->


### Dependencies
- kubernetes 1.21.04:  https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.21.md
- springboot 2.5.4: https://spring.io/blog/2021/08/19/spring-boot-2-5-4-available-now

***
### CSAP  21.06 - OSS Contribution
***

### Artifacts:
installer: csap-host-21.06.zip
components:  csap-core-service:21.06:jar

### Summary
- Kubernetes integration
- multitab ui



<!-- ============================================================  -->
<!-- ============    Release            =========================  -->
<!-- ============================================================  -->


***
### October 2017  Initial Commit
***

* initial github release
* **Artifacts:**  org.csap:csap-core-service:6.0.0.7:jar, org.csap:csap-package-linux:1.0.1:zip, 
	org.csap:csap-package-java:1.0.1:zip org.csap:csap-package-tomcat:1.0.1:zip

Installation notes: 

1. Update environment variables:
- update CsAgent service definition using the 
[Service Editor](https://github.com/csap-platform/csap-core/wiki/Service-Settings)
**Replace XXX with the company name**
```
{
	"hostUrlPattern": "http://CSAP_HOST.XXX.com:8011/CsAgent",
	"mailServer": "outbound.XXX.com",
	"csapDockerRepository": "containers.XXX.com/USER"
}
```
- update host variable`toolsServer=csaptools.yourcompany.com` using 
[CSAP File Manger](https://github.com/csap-platform/csap-core/wiki/Host-Portal#file-manager)
to save and then sync the file to other hosts.
	- /etc/bashrc is used for 
	- .cafEnv for non root installs


2. Deployment must be as follows when migrating from pre 6.x:
- deploy agent **do not kill/clean**
- deploy linux **start option checked**
	- verify linux package is on all hosts using 
	[csap shell command](https://github.com/csap-platform/csap-core/wiki/Host-Portal#command-runner): 
	`ls -l $STAGING/csap-packages`
- kill/clean agent
- deploy admin, start
- deploy java


### csap-starter
* [csap-starter 1.5.7](https://github.com/csap-platform/csap-starter/wiki)


### Install
* support for docker image





<!-- ============================================================  -->
<!-- ============    Release            =========================  -->
<!-- ============================================================  -->


