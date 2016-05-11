Before the install guide, be awere that some changes will hapen on the Apache CloudStack database, also there are jars that will be added. Those changes are detailed at the [Install changes on Apache CloudStack](https://github.com/Autonomiccs/autonomiccs-platform/wiki/Install-changes-on-Apache-CloudStack).

This process needs to be executed from the host in which the ACS is installed:

- download the installation package [master](http://autonomiccs.com.br/builds/autonomiccsPlatformInstallationPackage-master.zip), [latest stable](http://autonomiccs.com.br/builds/stables/autonomiccsPlatformInstallationPackage-1.0.0.zip);
- provide execution permission (_chmod u+x_) for the script _install.sh_ and execute it. This script moves our solution jar files to the CloudStack classpath and adds a spring configuration into CloudStack 'cloud-core' jar to spring-bootstrap-context-inheritable.xml file. That configuration allows the integration of our solution with CloudsStack work flow by configuring spect-oriented programming (AOP) with Spring pointcuts to create proxies;

### Running the install script

The script does the following steps:
- if the Apache CloudStack service is running, it aborts the install process and prints the message _"CloudStack is running, please stop the CloudStack service before installing Autonomiccs platform!"_;
- it presents a message asking if the Apache CloudStack jars are located in the default path (_"CloudStack jars files are in the default directory [/usr/share/cloudstack-management/webapps/client/WEB-INF/lib/]? (y/n)"_), press 'y' to proceed; otherwise, it will ask for the CloudStack directory; be sure that the directory exists and is the right one. If the directory does not exist the script will exit";
- it creates a backup of the CloudStack _cloud-core_ jar;
- the script will also modify the _cloud-core_ jar, configuring pointcuts to use AOP with Spring;
- and then it runs the _moveJars.sh_ script that moves jar files named (see [Jar files](https://github.com/Autonomiccs/autonomiccs-platform/wiki/Install-changes-on-Apache-CloudStack#jar-files)) to the CloudStack lib directory.

Note that to configure the database (in order to apply the changes in [CloudStack database](https://github.com/Autonomiccs/autonomiccs-platform/wiki/Install-changes-on-Apache-CloudStack#cloudstack-database)) it is not required any script, all is done by the Autonomiccs platform manager as the CloudStack service starts.