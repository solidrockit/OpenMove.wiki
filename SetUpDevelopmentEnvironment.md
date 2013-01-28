# Set up a Development Environment

## Initial steps
The initial steps for setting up a development environments must follow the instructions found in OpenTripPlanner wiki (see [install](https://github.com/openplans/OpenTripPlanner/wiki/Install) section).

Take in account when following this instructions, the repository that has to be cloned differs. Our respository's URI is: https://github.com/solidrockit/OpenMove.git. Remember to use this instead of OpenTripPlanner's git repository.

## Build the transit and street graph
Before starting the server the graph with transit data must be generated. We have some configuration files with sample data. The paths in this files must be changed before running the opentripplaner-build-graph module:
* Line 30: Path to OpenStreetMap cache
* Line 49: Path to OpenTripPlanner graph to be generated.
* Line 40: Replace {graphPath} with path to the generated graph (same as in line 49).

There are several configuration files stored in opentripplanner-graph-builder/graph_config:
* grapth_vitoriagasteiz.xml: Configuration files to generate graph with Vitoria-Gasteiz transit data.
* local_gtfs.xml: Configuration files to generate a graph based on custom GTFS file. This file is stored locally and its path must be changed in line 14. Several ZIP files with GTFS data are available in Owncloud.

## Configure the web app
Before starting the server the webapp has to be configured to indicate the location of the generated graph. Instructions for this configuration are available in [OpenTripPlanner wiki](https://github.com/openplans/OpenTripPlanner/wiki/ConfiguringTheWebapp).

The path in this configuration file must be the one specified in line 49 of opentripplanner-build-graph configuration module. Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">

	<!-- import api-webapp application context -->
	<import resource="classpath:org/opentripplanner/api/application-context.xml" />

    <!-- specify a GraphService, configuring the path to the serialized Graphs -->
	<bean id="graphService" class="org.opentripplanner.routing.impl.GraphServiceImpl">
		<property name="path" value="/home/aitzol/otp/graph-bundle" />
        <!-- other optional properties for multiple graph registration -->
        <!-- 
        <property name="defaultRouterId" value="pdx" />
        <property name="autoRegister">
          <list>
            <value>nyc</value>
            <value>seattle</value>
          </list>
        </property>
        -->
	</bean>
	
</beans>
```

## Troubleshooting

### I get ClassNotFoundException errors when starting OTP modules in Tomcat
The usual steps to solve this issue are:
* Select all projects and click on: Project > Clean.
* Right click on server and click on "Clean Tomcat Work Directory".
* Right click on server and click on "Clean".
* Right click on projects and click on: Maven > Update project.



