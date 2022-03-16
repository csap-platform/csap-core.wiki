


The csap host portal provides the same functions as the [[Application Portal]] . While the Application portal operations - the scope of operations is limited to the host. Key concepts:
- both the Application  and Host Portal use agent.jar - but run with different profiles activated
- for single host deployments - only the agent needs to be running.



### Contents:

* [ Host Dashboard ](#host-dashboard): performance graphs, troubleshooting workflows, ...

* [ File Manager ](#file-manager): browse file systems, docker containers, view/edit files, ...

* [ Command Runner ](#command-runner): run adhoc or templated scripts on selected hosts



<!-- ============================================================  -->
<!-- ============    Screenshot table   =========================  -->
<!-- ============================================================  -->



## Host Dashboard

*click diagrams to enlarge to enlarge*

<table>

<tr><th align="left">Screenshot
</th>
<th align="left">Description
</th></tr>

<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/dash/explorer.png"> 
	<img src="portals/host/dash/explorer.png" height="200" /> 
	</a>
	</td>
    
<td>

### Host Explorer
* hierarchy of all host resources
* processes grouped by known csap services, and also by runtime parameters. All javaw will be grouped together, etc.
* full docker integration: pull images, create containers, etc.
</td></tr>



<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/dash/host.png"> 
	<img src="portals/host/dash/host.png" height="200" /> 
	</a>
	</td>
    
<td>

### Host Graphs
* provides a view of all host OS resources over time. Includes real time updates, and historical analysis
* view by trends, or by specific collection intervals.
* data can be exported for loading into excel, etc
</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/dash/services.png"> 
	<img src="portals/host/dash/services.png" height="200" /> 
	</a>
	</td>
    
<td>

### Service Graphs
* provides a view of os process resources for CSAP services
* defaults to show top 5 cpu services ; can be customized as needed or cross-launched from the [[Service Portal|Application Portal#service-portal]]
* cross launch to the java services view
</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/dash/service-live.png"> 
	<img src="portals/host/dash/service-live.png" height="200" /> 
	</a>
	<a href="portals/host/dash/service-live-graph.png"> 
	<img src="portals/host/dash/service-live-graph.png" height="200" /> 
	</a>
	
	</td>
    
<td>

### Service Live
* provides a realtime performance view of SpringBoot jvms when [[CsapMicroMeter]] is included
* graphs may be launched to view progression of data.
</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/dash/process.png"> 
	<img src="portals/host/dash/process.png" height="200" /> 
	</a>
	</td>
    
<td>

### OS Processes
* provides a table view of os process resources for CSAP services
* can toggle to view summary data for all active OS processes
* resources consumed can be clicked to launch CSAP Script runner templates (eg. to find source of open sockets)
</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/dash/file.png"> 
	<img src="portals/host/dash/file.png" height="200" /> 
	</a>
	</td>
    
<td>

### File Systems
* provides a table view of all mounted file systems
* mount points can be clicked to launch CSAP File Browser
* file tests can be launched to validate throughput
* disk usage can be launched to show size of folders on mount.
</td></tr>	






</table>




*click diagrams to enlarge to enlarge*


<!-- ============================================================  -->
<!-- ============    File Manager table   =========================  -->
<!-- ============================================================  -->



## File Manager


<table>

<tr><th align="left">Screenshot
</th>
<th align="left">Description
</th></tr>



<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/file/browser.png"> 
	<img src="portals/host/file/browser.png" height="200" /> 
	</a>
	</td>
    
<td>

### File Browser
* browse file system, with view/update/delete based on system ACL (not linux based)
* service bookmarks for quick access to property files and deployment folder
</td></tr>






<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/file/docker.png"> 
	<img src="portals/host/file/docker.png" height="200" /> 
	</a>
	</td>
    
<td>

### Docker Container Browser
* All docker container file systems are accessible with all file manager operations 
</td></tr>




<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/file/quickView.png"> 
	<img src="portals/host/file/quickView.png" height="200" /> 
	</a>
	</td>
    
<td>

### File Quick View
* opened in current window
</td></tr>







<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/file/edit.png"> 
	<img src="portals/host/file/edit.png" height="200" /> 
	</a>
	</td>
    
<td>

### File Edit
* Allow to update files on the file system 
* Optionally sync to other hosts by selecting by cluster, all, or individually
* files can be encoded using strong encryption (useful for property files)
</td></tr>







<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/file/filter.png"> 
	<img src="portals/host/file/filter.png" height="200" /> 
	</a>
	</td>
    
<td>

### File Filter
* large directories can be quickly filtered to critical files 
* similar function - quick Nav - enables new browser instance showing only selected folder
</td></tr>



</table>






*click diagrams to enlarge to enlarge*

<!-- ============================================================  -->
<!-- ============    Commands table   =========================  -->
<!-- ============================================================  -->



## Command Runner


<table>

<tr><th align="left">Screenshot
</th>
<th align="left">Description
</th></tr>




<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/command/editor.png"> 
	<img src="portals/host/command/editor.png" height="200" /> 
	</a>
	</td>
    
<td>

### Script Editor
* Use script templates, with option to modify as required
* run on selected hosts (individual, by model cluster, or all)
* cross launched from Application Landing Page, File Manager, and Host Dashboards
</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/command/results.png"> 
	<img src="portals/host/command/results.png" height="200" /> 
	</a>
	</td>
    
<td>

### Script Results
* Output is shown per host, with option to lauch host dashboard to view impact of running the script
</td></tr>





<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/command/templates.png"> 
	<img src="portals/host/command/templates.png" height="200" /> 
	</a>
	</td>
    
<td>

### Templates Library
* in addition to predefined script templates, teams can add their own templates in the [[Application Definition]]
</td></tr>




<!-- ============================================================  -->
<tr><td >
	<a href="portals/host/command/hostLaunch.png"> 
	<img src="portals/host/command/hostLaunch.png" height="200" /> 
	</a>
	<a href="portals/host/command/hostResults.png"> 
	<img src="portals/host/command/hostResults.png" height="" /> 
	</a>
	</td>
    
<td>

### Host Dashboard Integration
* shown: clicking on the socket count for CsAgent - cross launches script to show actual usage
</td></tr>





</table>

