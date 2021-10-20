

References:                              <span>&nbsp;&nbsp;&nbsp;</span>
[[ Application Definition ]]             <span>&nbsp;&nbsp;&nbsp;</span> 
[Cert Creation](https://github.com/csap-platform/csap-packages/blob/master/csap-package-linux/environment/functions/misc.sh#L63)

***
#### CSAP SSL configuration
***

1. Stored in the application-company.yml in the [[Application Definition]]. 
1. ssl can be disabled by setting:  `keystore-file: ""`
1. all server side connections will also use ssl by default. To disable (and only use in browser): `client: false`


```yaml
csap:
  web-server: 
   
    ssl:
      # port: xxxx  # defaults to http port + 2, agent is 8013
      keystore-type: PKCS12
      keystore-file: file:/opt/csap/csap.p12
      keystore-password: xxxx
      key-alias: csap

```


***
#### Self signed configuration
***

1. create a cert (see below)
1. copy csap.p12 to $csapDefinitionResources
1. update csap yaml ssl section: `self-signed: true` and `keystore-file: file:/opt/csap/csap-platform/definition/resources/csap.p12`
1. restart csap-agent instances
1. restart csap-admin instances
1. restart csap-httpd instances


```shell
#
# csap has a convenience shell function
#

make_keystore "my-company.com" "my-password"

#
# csap.p12 is created in current folder
#
cp csap.p12 $csapDefinitionResources



```

Note that make_keystore is a convenience function that may be exchanged for any equivalent procedure:

https://github.com/csap-platform/csap-packages/blob/master/csap-package-linux/environment/functions/misc.sh#L63