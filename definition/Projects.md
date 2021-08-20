

[<img src="definition/images/packages.png" width="300" align="right"/>](definition/images/packages.png)

CSAP enables teams with large numbers of services in their Application to partition into smaller release units. Key benefits:

* shared policies (ACLs)
* shared common services: eg. httpd, CSAP admin, etc.
* grouping of related components
* customized landing pages
* independent release and management


## Setup 

To add  new release package:
[<img src="definition/images/checkin.png" width="300" align="right"/>](definition/images/checkin.png)

* Using the CSAP Editor:
    * In the default package - add 1 or more entries to the releasePackages section
    * Check in to source control (git, svn, ...).
    * Note - use the Update ALL option to include all definition files including the new ones