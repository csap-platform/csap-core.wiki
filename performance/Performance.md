**Related** : <span>&nbsp;&nbsp;&nbsp;</span>
[[ Application Health ]]          <span>&nbsp;&nbsp;&nbsp;</span>
[[ CsapMicroMeter ]]          <span>&nbsp;&nbsp;&nbsp;</span>
[[ Service Monitoring ]]          <span>&nbsp;&nbsp;&nbsp;</span>



CSAP performance incorporates data collected holistically to ensure both optimization and troubleshooting work flows.




## Collection Sources
<img src="performance/collectionSources.png" width="800" /> 



<!-- ============================================================  -->
<!-- ============    Screenshot table   =========================  -->
<!-- ============================================================  -->



## Collection Configuration

*click diagrams to enlarge to enlarge*

<table>

<tr><th align="left">Screenshot
</th>
<th align="left">Description
</th></tr>

<!-- ============================================================  -->
<tr><td >
	<a href="performance/serviceCollect.png"> 
	<img src="performance/serviceCollect.png" height="200" /> 
	</a>
	</td>
    
<td>

### Service Definition
* service collections can be either using java jmx or http
* for java: both mbean and java-simon collections are supported
    * csap-starter: auto configures all java-simon settings.
* Refer to [[Service Definition]]
</td></tr>



<!-- ============================================================  -->
<tr><td >
	<a href="performance/life.png"> 
	<img src="performance/life.png" height="200" /> 
	</a>
	</td>
    
<td>

### Environment Definition
* all collection settings - including intervals, frequency of data uploads, etc are configurable 
* Refer to [[Environment Definition]]
</td></tr>





</table>