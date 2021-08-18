References: [[New Application Setup]], [[Install Notes]]

# Repository

#### Location: 
  * [https://hub.docker.com/r/csapplatform/csap](https://hub.docker.com/r/csapplatform/csap)


#### Images:

* [csapplatform/csap:installer](#installer)

* docker pull csapplatform/csap:csap-test-app
   * reference application with ability to test os resource consumption.
* docker pull csapplatform/csap:java
  * centos:8 and openjdk 11 container




***
#### Installer
***
After extracting the csap-host.zip, refer to [[Install Notes]]

```shell
#!/bin/bash

mkdir install;
docker run \
	--rm \
	--volume=$(pwd)/install:/transfer \
	csapplatform/csap:installer 

```