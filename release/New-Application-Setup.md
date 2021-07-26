

# New Application Setup

### CSAP Repos

Get the Installer ( **csap-host-xx.zip**  ) from either:

- Check out all of the CSAP git repositories - and perform builds (optionally add jenkins jobs).
- copy from an existing host



### Setup

```shell
# Copy and paste at root 

# Bare minimum packages, and ensure system time is correctly synced. Some system use ntpd
yum -y install wget unzip ; systemctl restart chronyd.service

# cleaning up previous installs
cd $HOME; rm --recursive --force --verbose csap*.zip* *linux.zip installer ;

# Get the installer from artifactory: NOTE: update url to the DC location
snapshot="http://xxx.your-maven.com:8081/artifactory/csap-snapshots/org/csap/csap-host/2-SNAPSHOT/csap-host-2-SNAPSHOT.zip"
release="http://xxx.your-maven.com:8081/artifactory/csap-release/org/csap/csap-host/2.1.5x/csap-host-2.1.5x.zip"

wget $release;

# extract installer
unzip  -j csap-host-*.zip csap-platform/packages/csap-package-linux.zip &&  unzip -qq csap-package-linux.zip installer/*



	
```


### Overview

New csap application workflow:

* Install your first host using a default application profile
* Using CSAP editor: customize with application name, git location, etc. - check in to git.
* Using CSAP editor: add clusters, and hosts incrementally - checking into git frequently
* Optional: add CSAP Events Setup

For complete install parameters,  refer to the Sensus Full Installation Guide .


### Prerequisites

* Recommended services
	* GIT repository: used to provide change management for application configuration
	* Use of hosted or private supported: https://bitbucket.org/sensusanalytics-dev/nm-devops.git  
	* LDAP configuration:
		* url: ldap://ldap.davis.sensus.lab:389, directory-dn: search:uid={0}, search-user: ou=People,dc=flexnet,dc=net,search-groups: ou=Groups,dc=flexnet,dc=net
* * yum repos: docker and kuberetes default to using public internet repositories. Recommend: add local internal repostories.
* Root install access:
* * while csap runs as non root, install access is required for docker, kubernetes, etc. Installation logs detail 100% of changes.
* Host Configuration (VM or Physical):
* * latest centos or redhat
* * depending on application needs, general purpose: 16 cpu cores, 32gb memory
* * disk: /var (10g), /var/lib/docker(ext4 - 70g) , /var/lib/kubelet(ext4 - 30g), /opt(ext4 - 25g)
* * * to use xfs, use:  mkfs.xfs -n ftype=1 ; refer to required configuration: https://docs.docker.com/storage/storagedriver/overlayfs-driver/

* * $(hostname --long) != $(hostname --short) : hostname should be configured to be a resolvable entry
* * Access to console: for sensus dev: https://vcenter6.lab.sensus.net
* Network ACLS:
* * csap agent: 8011; admin portal: 8021; webserver 8080; csap test app: 7011
* * ingess controller: 30080 for , and kubernetes api 8014
* * additional application urls

* * Verification steps.