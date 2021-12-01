
**Related** : <span>&nbsp;&nbsp;&nbsp;</span>
[[ Application Editor|Application Portal#application-editor]]          <span>&nbsp;&nbsp;&nbsp;</span>
[[ Application Model ]]          <span>&nbsp;&nbsp;&nbsp;</span>
[[ Environment Definition ]]     <span>&nbsp;&nbsp;&nbsp;</span>



### Contents:

* [ Service Customization ](#service-customization): enables service template reuse across multiple target environments

* [ Template Variables ](#template-variables): used in service definitions to reference other definition attributes

* [ Runtime Variables ](#runtime-variables): used when running service jobs, include csap-api.sh package scripts

* [ Application Variables ](#application-variables): custom variables defined by application

* [ Service Jobs ](#service-jobs): custom variables defined by application



### Overview

[<img src="portals/app/editor/service-edit-form.png" width="300" align="right"/>](portals/app/editor/service-edit-form.png)

The CSAP Application Editor enables teams to quickly add, update, and delete all configurable attributes associated with a deployment of a service. Key concepts:

* every service deployed has access to the [[ Global Environment Variables ]]
* a service artifact can be deployed from source or binary
* the same service artifact can be used multiples times in either the same or completely separate applications
    * each instance could have differing REST endpoint urls, different environment variables, difference performance limits, etc.


Service templates provide a fully extensible set of deployment targets. Out of the box - CSAP supports the following service profiles for a given template:

* Kubernetes
* Docker
* OS
* Java JEE - both SpringBoot and Tomcat


---
##### Typical workflow
---


* a service definition is updated - usually only in the dev environment
* definition changes are checked into  git - and become active in the dev environment
* definition changes are loaded into other environments
  * depending on the nature of the change - services may need to be restarted. eg. if parameters are changed


---
##### Service Customization
---


Service templates are shared across all environments and deployments. A template is instantiated (Service Instance) by assigning it to a service cluster. Service instances may be customized using:

* Environment Variables: defined in the CSAP Environment Definitions - specifically the use of configuration maps
* [[ Environment Definition ]] - including support for importing base environment(s)
* Service Definition Files:  named csap-service.yaml; each line is processed in order shown below. Note only the LAST existing item on each line will be used.

```yaml
- $$service-resources/, $$service-resources/common/
- $$service-resources/base-environment/ 
- $$service-resources/$$csap-environment/
```


---
##### Service Editor
---

The CSAP Service editor enables rapid creation of service templates used for full environment management. Key items include:

<!-- ============================================================  -->
<!-- ============    Service Editor table   =========================  -->
<!-- ============================================================  -->



<table>

<tr valign=top><th align="left">Section/Tab
</th>
<th align="left">Description
</th></tr>

<!-- ============================================================  -->
<tr valign=top><td>
OS Process information
</td>
    
<td>
Service profile (os, docker, ...), process mapping, environment variables, ...
</td>

</tr>

<!-- ============================================================  -->
<tr valign=top><td>
Container
</td>
    
<td>
image name, container constraints, ...
</td>

</tr>

<!-- ============================================================  -->
<tr valign=top><td>
Packaging
</td>
    
<td>
mapping of service assets on the filesystem (eg. log files, configuration files, etc)
</td>

</tr>

<!-- ============================================================  -->
<tr valign=top><td>
Files
</td>
    
<td>
any related content, eg. kubernetes specifications, property files, etc
</td>

</tr>


<!-- ============================================================  -->
<tr valign=top><td>
Jobs
</td>
    
<td>
ability to schedule commands to be run, folders to be cleaned up, adhoc commands to be run, etc
</td>

</tr>


<!-- ============================================================  -->
<tr valign=top><td>
Source
</td>
    
<td>
includes the ability to deploy from either source, or distribution repos (eg. maven, dockerhub)
</td>

</tr>


<!-- ============================================================  -->
<tr valign=top><td>
Alerts
</td>
    
<td>
set limits for resource consumption, and CSAP Health
</td>

</tr>


<!-- ============================================================  -->
<tr valign=top><td>
Performance
</td>
    
<td>
define custom collection via http or jmx
</td>

</tr>


<!-- ============================================================  -->
<tr valign=top><td>
Environments
</td>
    
<td>
Any value defined in the other tabs is considered the default for all environments. the environment tab enables per environment customizations
</td>


<!-- ============================================================  -->
<tr valign=top><td>
Json Editor
</td>
    
<td>
edit directly of any of the above
</td>

</tr>



</table>




---
##### Runtime Variables
---


The following sources are used to seed the OS environment variables. They can be used in service jobs, and are set when starting/stopping services. They are shown in order of precedence (the last line will overwrite the first).




<!-- ============================================================  -->
<!-- ============    Runtime table   =========================  -->
<!-- ============================================================  -->



<table>

<tr valign=top><th align="left">Source
</th>
<th align="left">Description
</th></tr>

<!-- ============================================================  -->
<tr valign=top><td>
csap-environment.sh
</td>
    
<td>
* $csapPlatformWorking="$CSAP_FOLDER/working" ;
* $csapPackageFolder="$CSAP_FOLDER/packages" ;
* $csapSavedFolder="$CSAP_FOLDER/saved" ;
* $csapDefinitionFolder="$CSAP_FOLDER/definition"
* $csapDefinitionResources="$csapDefinitionFolder/resources"
* $csapDefinitionProjects="$csapDefinitionFolder/projects"
</td>

</tr>

<!-- ============================================================  -->
<tr valign=top><td>
csap deployment & jobs
</td>
    
<td>
$csapName, $csapWorkingDir, $csapPort, $csapServer, $csapLife....
</td>

</tr>

<!-- ============================================================  -->
<tr valign=top><td>
CSAP Environment Definitions: global configuration map
</td>
    
<td>
Global variables used in every service
</td>

</tr>

<!-- ============================================================  -->
<tr valign=top><td>
Service Definition: selected configuration maps from the environment definition configuraiton maps
</td>
    
<td>
A service may optionally select one or more specific maps to be included
</td>

</tr>

<!-- ============================================================  -->
<tr valign=top><td>
Service Definition: environment variable
</td>
    
<td>
A specific variable for only the selected service
</td>

</tr>

</table>




---
##### Template Variables
---

A key feature of the service definition is the ability to define and use attribute references. The variables may also be used in kubernetes specifications (will be updated during deployment). There are two distinct classes:
* template only variables provided by csap
* user defined variables provided by application teams.
  * Recommended naming convention: $$some-hypenated-name.
  * template substitution occurs as is; same value will also be exported to the environments using _ ; eg. $$a-b-c will be exported into env as a_b_c

Note: *variables may be combined*. eg launch url is typically specified as    http://$$service-fqdn-host:$$service-primary-port


#### CSAP Provided Template variables



<!-- ============================================================  -->
<!-- ============    CSAP Variables table   =========================  -->
<!-- ============================================================  -->



<table>

<tr valign=top><th align="left">Variable
</th>
<th align="left">Description
</th></tr>

<!-- ============================================================  -->
<tr valign=top ><td>

- $$csap-base
- $$csap-working
- $$csap-environment
- $$csap-agent-url

</td>
    
<td  valign="top">
the csap installation folder typically /opt/csap/csap-platform. the csap package extraction folder, contains logs of non container services. shortcut for $csapFolder/working the active environment of the host shortcut to the csap-agent root url
</td>

</th></tr>

<!-- ============================================================  -->
<tr valign=top ><td>

- $$service-name
- $$service-working
- $$service-resources
- $$service-environment
- $$service-host
- $$service-fqdn-host

</td>
    
<td  valign="top">
primary service definition attributes. the SERVICE working folder, typicall $csapWorking/<service name>; used in service templates. the SERVICE resource folder; typically $csapFolder/definition/resources/<service name>
</td></tr>

<!-- ============================================================  -->
<tr valign=top ><td>

- $$service-namespace
- $$service-image
- $$service-replica-count

</td>
    
<td  valign="top">
docker/kubernetes variables
</td></tr>



<!-- ============================================================  -->
<tr valign=top ><td>

- $$service-primary-port
- $$service-primary-port+1-6
- $$service-parameters
- $$service-ajp-port
- $$service-jmx-port
- $$service-context

</td>
    
<td  valign="top">
The assigned port for the service; optionally supports +1 to +6 for groupings
</td></tr>



<!-- ============================================================  -->
<tr valign=top ><td>

- SEARCH_FOR_RESOURCE

</td>
    
<td  valign="top">

used to locate kubernetes deployment files based on traversing $$service-resources. The LAST location found will be used

```yaml
- $$service-resources/
- $$service-resources/common/
- $$service-resources/base-environment/  (the LAST item listed in imports)
- $$service-resources/$$csap-environment/
```
</td></tr>




<!-- ============================================================  -->
<tr valign=top ><td>

- $$kubernetes-nodeport

</td>
    
<td  valign="top">
while it can be used anywhere - typically used for launch url in definition using the nodeport of the specified kubernetes service: 

```yaml
url: "$$kubernetes-nodeport?serviceName=$$service-name&path=/"
```
</td></tr>




<!-- ============================================================  -->
<tr valign=top ><td>

- $$kubernetes-ingress

</td>
    
<td  valign="top">
while it can be used anywhere - typically used for launch url in definition using the specified ingress 

```yaml
url: "$$kubernetes-ingress?path=/$$service-name/app/kibana#/discover"
```
</td></tr>





<!-- ============================================================  -->
<tr valign=top ><td>

- $$kubernetes-pod-ip

</td>
    
<td  valign="top">
while it can be used anywhere - typically used for performing http collections of performance data of a rest endpoint

```yaml
httpCollectionUrl: http://$$kubernetes-pod-ip:$$service-primary-port \
	/$$service-name/csap/metrics/micrometers
```
</td></tr>



<!-- ============================================================  -->
<tr valign=top ><td>

- $$kubernetes-dashboard
- $$kubernetes-config

</td>
    
<td  valign="top">
resolves to kubernetes endpoints. Note that pod-ip will only be resolvable on kubelet hosts
</td></tr>


</table>




---
##### Application Variables
---

$$your-name:

Any variable starting with $$ added to either the service variables, or the CSAP Environment Definitions configuration maps may be used in service definitions
the variable will ALSO be passed as an environment variable: eg. $$some-test will be set as some_test



---
##### Service Jobs
---


[<img src="definition/images/service-jobs.png" width="300" align="right"/>](definition/images/service-jobs.png)

Service Jobs enable teams to associate services with domain specific maintenance activities. Jobs may be invoked on demand, or scheduled. Job types include:
- scripts: optionally parameterized, scripts can be used to invoke clis, include docker, csap, kubectl, curl, etc.
- logrotation: one or more policies to rotate logs, ref. https://linux.die.net/man/8/logrotate policys can be defined and will be checked hourly for invokation
- diskCleanUp: one or more policies to remove files/folder
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 

 
