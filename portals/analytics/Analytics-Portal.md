


The CSAP analytics portal retrieves data from the [CSAP Events Service](https://github.com/csap-platform/csap-event-services/wiki) to provide extensive operational and performance reports. Everything from the aggregate CPU consumed across a specified application, host resource (cpu/disk/memory,..), service resources and work produced, to user activity reports. 



### Contents:
* [ Aggregation Analytics ](#aggregation-analytics) - collected data is aggregated **per day** and analyzed
* [ Time Line Analytics ](#time-line-analytics) - collected data shown on graphs based on **collectected interval**
* [ Events Browser ](#events-browser) - display/search events: user stops a service, agent uploads data, etc.



*click diagrams to enlarge to enlarge*

<!-- ============================================================  -->
<!-- ============    Screenshot table   =========================  -->
<!-- ============================================================  -->



## Aggregation Analytics


<table>

<tr><th align="left">Screenshot
</th>
<th align="left">Description
</th></tr>



<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/landing.png"> 
	<img src="portals/analytics/perf/landing.png" height="200" /> 
	</a>
	</td>
    
<td>

### Landing Page
* aggregate reports (cpu, user activity, log rotations, ...) across all services on all hosts
* ability to compare different application lifecycles - how testing in non prod relative to production loads.
</td></tr>


<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/hostTable.png"> 
	<img src="portals/analytics/perf/hostTable.png" height="200" /> 
	</a>
	</td>
    
<td>

### Host Summary Report
* table view allows sorting by attibute to identify which host is consuming the most, the least, etc
* configurable time periods, filters, etc.
</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/hostCompare.png"> 
	<img src="portals/analytics/perf/hostCompare.png" height="200" /> 
	</a>
	</td>
    
<td>

### Host Summary Compare
* selectable time periods allow for before / after comparisons 
* improvements and worsening are quickly identifiable
</td></tr>




<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/hostLoadCompare.png"> 
	<img src="portals/analytics/perf/hostLoadCompare.png" height="200" /> 
	</a>
	</td>
    
<td>

### Host Attribute Comparison: CPU Load
* Any of the attributes collected can be compared to each other, or previously collected
* shown is cpu load
</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/hostLoadTrending.png"> 
	<img src="portals/analytics/perf/hostLoadTrending.png" height="200" /> 
	</a>
	</td>
    
<td>

### Host Attribute Aggregate Trending: CPU Load
* Addresses: How is my application Host CPU Load trending over X weeks.

</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/serviceTable.png"> 
	<img src="portals/analytics/perf/serviceTable.png" height="200" /> 
	</a>
	</td>
    
<td>

### Service OS Resources - All Services, All Instances
* Similar to Host performance, OS resources for services can be viewed and analyzed
</td></tr>



<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/serviceInstances.png"> 
	<img src="portals/analytics/perf/serviceInstances.png" height="200" /> 
	</a>
	</td>
    
<td>

### Service OS Resources - 1 Service, All Instances
* across a wide number of instances - there can be significant variability in resources consumed
* highlights *a single service* deployed on many hosts
</td></tr>


<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/serviceThreads.png"> 
	<img src="portals/analytics/perf/serviceThreads.png" height="200" /> 
	</a>
	</td>
    
<td>

### Service Threads
* Showing relative thread count across all services
</td></tr>




<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/serviceJava.png"> 
	<img src="portals/analytics/perf/serviceJava.png" height="200" /> 
	</a>
	</td>
    
<td>

### Java Summary - All services
* For java based services, key fields (jvm heap, user sessions, etc.) are also available.

</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/perf/runawayUsers.png"> 
	<img src="portals/analytics/perf/runawayUsers.png" height="200" /> 
	</a>
	</td>
    
<td>

### Java User Sessions - session leak
* Note the active user growth. 
* It was only occurring on specific host instances

</td></tr>





</table>







*click diagrams to enlarge to enlarge*

<!-- ============================================================  -->
<!-- ============    Time Line Analytics   =========================  -->
<!-- ============================================================  -->



## Time Line Analytics


<table>

<tr><th align="left">Screenshot
</th>
<th align="left">Description
</th></tr>

<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/interval/hosts.png"> 
	<img src="portals/analytics/interval/hosts.png" height="200" /> 
	</a>
	</td>
    
<td>

### Host Performance Comparison
* each line on the graph reflects resource consumption per host
* NOTE: graphs are shown stacked; but checking lines will unstack 
</td></tr>



<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/interval/smartSelect.png"> 
	<img src="portals/analytics/interval/smartSelect.png" height="200" /> 
	</a>
	</td>
    
<td>

### Smart Select
* when dealing with large numbers of hosts - using smart select to filter outlier results.
* shown: top 10 hosts with highest load average compared the 2 hosts with the lowest load average 
</td></tr>






<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/interval/serviceTop.png"> 
	<img src="portals/analytics/interval/serviceTop.png" height="200" /> 
	</a>
	</td>
    
<td>

### Service - OS Performance
* multiple instances of a given service are deployed for scalability / availability
* each line on the graph reflects resource consumption for a specific service instance
* shown: the same service - but deployed on different hosts
* based on traffic distribution, specific functional use cases - resource profiles over time can/will vary  
* NOTE: graphs are shown stacked; but checking lines will unstack 
</td></tr>







<!-- ============================================================  -->
<tr><td >
<a href="portals/analytics/interval/java1.png"> 
<img src="portals/analytics/interval/java1.png" height="200" /> 
</a>

<a href="portals/analytics/interval/java2.png"> 
<img src="portals/analytics/interval/java2.png" height="200" /> 
</a>
	</td>
    
<td>

### Service - Java Performance
* Service shown: csap **data** service (receive data from CSAP agents)
* reference: [CSAP Events Service](https://github.com/csap-platform/csap-event-services/wiki)
* dropdown filters available:  http data, jvm heap, java thread. jvmHeap, unstacked:
<a href="portals/analytics/interval/javaHeapLines.png"> 
<img src="portals/analytics/interval/javaHeapLines.png" height="200" /> 
</a>
</td></tr>







<!-- ============================================================  -->
<tr><td >
<a href="portals/analytics/interval/app1.png"> 
<img src="portals/analytics/interval/app1.png" height="200" /> 
</a>



<a href="portals/analytics/interval/app3.png"> 
<img src="portals/analytics/interval/app3.png" height="200" /> 
</a>
	</td>
    
<td>

### Service - Application Performance
* Service shown: csap **data** service (receive data from CSAP agents)
* reference: [CSAP Events Service](https://github.com/csap-platform/csap-event-services/wiki)
* Note: application data is *domain specific* 

<a href="portals/analytics/interval/app2.png"> 
<img src="portals/analytics/interval/app2.png" height="200" /> 
</a>

</td></tr>



</table>


*click diagrams to enlarge to enlarge*

<!-- ============================================================  -->
<!-- ============    Screenshot table   =========================  -->
<!-- ============================================================  -->



## Events Browser


<table>

<tr><th align="left">Screenshot
</th>
<th align="left">Description
</th></tr>

<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/events/launch.png"> 
	<img src="portals/analytics/events/launch.png" height="200" /> 
	</a>
	</td>
    
<td>

### Launch Points
* Csap Events dashboard is integrated throughout the [Management Portals]
* shown: the [Application Portal] landing page: clicking on event count or user activity opens the event browser with filters preselected
* reference: [CSAP Events Service](https://github.com/csap-platform/csap-event-services/wiki)
</td></tr>



<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/events/browser.png"> 
	<img src="portals/analytics/events/browser.png" height="200" /> 
	</a>
	</td>
    
<td>

### Browser: Filtered by User Events
* Events browser shows events received
* shown: events filtered by /csap/ui
</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/analytics/events/hostReports.png"> 
	<img src="portals/analytics/events/hostReports.png" height="200" /> 
	</a>
	</td>
    
<td>

### Browser: Filtered by host reports
* Launched from Analytics Landing Page
* shown: Host Summary table - filterd by cores >= 4, followed by reports
</td></tr>






</table>


