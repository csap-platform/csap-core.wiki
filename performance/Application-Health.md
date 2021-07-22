CSAP aggregates both OS and application health reports (typically 1 per service) for rapid access via portal or rest api. 
Os, Docker, and Kubernetes services are all supported.

CSAP OS resource consumption alerts are enabled by default; alert thresholds can be customized as needed using the CSAP Application Editor. 
Thresholds can be defined globally at either the project or cluster level, then selectively overridden per service.

CSAP Health integations:
- CSAP Service Health: provides options for applications to expose health reports  and performance metrics for every service
- CSAP Data Center Health: provides API based access for operations teams to leverage

Sample Health Response
```
{
	"health-report": {
		"collectionCount": 5850.0,
		"lastCollected": "08:51:40, Apr 4",
		"isHealthy": false,
		"errors": [
			{
				"id": "test-message-id",
				"type": "dev-only",
				"description": "08:51:40, Apr 4 user: admin Added demo issue"
			}
		],
		"source": {
			"collected-at": "08:51:40, April 4 2019",
			"hostName": "test-k8s-csap-reference-7bf895ff78-xzm9z",
			"url-requested": "http://csap-dev06.lab.sensus.net:30080/test-k8s-csap-reference/health/test/add",
			"sample-params": "http://csap-dev06.lab.sensus.net:30080/test-k8s-csap-reference/health/test/add?aggregate=true&nameFilter=jvm.*&details=false&precision=2&tagFilter=state&tagFilter=csap-collection",
			"sample-http": "http://csap-dev06.lab.sensus.net:30080/test-k8s-csap-reference/health/test/add?nameFilter=http.server.*&details=true&encode=true&precision=2&"
		}
	}
}
```




<!-- ============================================================  -->
<!-- ============================================================  -->
<!-- ============================================================  -->

***
### Health Integration
***

<table >

<tr valign=top><th align="left">Screenshot
</th>
<th align="left">Description
</th></tr>

<!-- ============================================================  -->
<!-- ============================================================  -->
<tr valign=top><td >
  <a href="performance/health/alerts.png"> 
  <img src="performance/health/alerts.png" height="200" /> 
  </a>
  </td>
    
<td>

### Alert
* application portal alerts are visible and accessible via the navigation bar
</td></tr>



<!-- ============================================================  -->
<!-- ============================================================  -->
<tr valign=top><td >
  <a href="performance/health/host-alerts.png"> 
  <img src="performance/health/host-alerts.png" height="200" /> 
  </a>
  </td>
    
<td>

### Host Alerts
* intermittent alert reports are accessible by selecting a day
* alerts are throttled 
<a href="performance/health/host-alert-launch.png"> 
  <img src="performance/health/host-alert-launch.png" height="200" /> 
</a>
</td></tr>

<!-- ============================================================  -->
<!-- ============================================================  -->
<tr valign=top><td >
  <a href="performance/health/service-reports.png"> 
  <img src="performance/health/service-reports.png" height="200" /> 
  </a>
  </td>
    
<td>

### Service Reports
* configured via service editor
* Services implementing CSAP Health APIs (eg. CsapMicroMeter.java ) provide enhanced health integration
* alerts are throttled 
* live graph view can be launched

<a href="performance/health/editor-health.png"> 
  <img src="performance/health/editor-health.png" height="200" /> 
</a>

<a href="performance/health/service-live.png"> 
  <img src="performance/health/service-live.png" height="200" /> 
</a>
</td></tr>




</table>