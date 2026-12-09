[2026-12-09 16:22:40,455],   INFO,org.jboss.modules,user[], JBoss Modules version 2.1.6.Final-redhat-00001
[2026-12-09 16:22:41,000],   INFO,org.jboss.msc,user[], JBoss MSC version 1.5.5.Final-redhat-00001
[2026-12-09 16:22:41,008],   INFO,org.jboss.threads,user[], JBoss Threads version 2.5.0.redhat-00001
[2026-12-09 16:22:41,094],   INFO,org.jboss.as,user[], WFLYSRV0049: JBoss EAP 8.1 Update 9.0 (WildFly Core 27.1.20.Final-redhat-00001) starting
[2026-12-09 16:22:41,095],  DEBUG,org.jboss.as.config,user[], Configured system properties:
	GPE_NAS_HOME = /QA00GPETEST
	[Standalone] = 
	file.encoding = Cp1252
	file.separator = /
	java.awt.headless = true
	java.class.path = /opt/jboss_8.1/jboss-modules.jar
	java.class.version = 65.0
	java.home = /opt/jdk21-21.0.10
	java.io.tmpdir = /tmp
	java.library.path = /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib
	java.net.preferIPv4Stack = true
	java.runtime.name = Java(TM) SE Runtime Environment
	java.runtime.version = 21.0.10+8-LTS-217
	java.specification.name = Java Platform API Specification
	java.specification.vendor = Oracle Corporation
	java.specification.version = 21
	java.util.logging.manager = org.jboss.logmanager.LogManager
	java.vendor = Oracle Corporation
	java.vendor.url = https://java.oracle.com/
	java.vendor.url.bug = https://bugreport.java.com/bugreport/
	java.version = 21.0.10
	java.version.date = 2026-01-20
	java.vm.compressedOopsMode = Zero based
	java.vm.info = mixed mode, sharing
	java.vm.name = Java HotSpot(TM) 64-Bit Server VM
	java.vm.specification.name = Java Virtual Machine Specification
	java.vm.specification.vendor = Oracle Corporation
	java.vm.specification.version = 21
	java.vm.vendor = Oracle Corporation
	java.vm.version = 21.0.10+8-LTS-217
	javax.management.builder.initial = org.jboss.as.jmx.PluggableMBeanServerBuilder
	javax.net.ssl.trustStore = /opt/SSLRACF/ugiscerts
	jboss.ajp.port = 14002
	jboss.as.management.blocking.timeout = 900
	jboss.bind.address = 0.0.0.0
	jboss.bind.address.management = 127.0.0.1
	jboss.default.jgroups.stack = tcp
	jboss.home.dir = /opt/jboss_8.1
	jboss.host.name = usgpetl6gst
	jboss.http.port = 14001
	jboss.https.port = 14003
	jboss.jgroups.tcp.tcp_port = 7600
	jboss.jgroups.tcp.tcpping.initial_hosts = localhost[7700],localhost[7800]
	jboss.management.http.port = 14004
	jboss.management.https.port = 14005
	jboss.management.native.port = 14000
	jboss.modcluster.domain = @modcluster.domain@
	jboss.modules.metrics = true
	jboss.modules.system.pkgs = org.jboss.byteman,com.sun.crypto.provider
	jboss.node.name = vtsgpej01-usgpetl6gst
	jboss.partition.name = @partition.name@
	jboss.qualified.host.name = usgpetl6gst
	jboss.server.base.dir = /opt/jbossapps/vtsgpej01
	jboss.server.config.dir = /opt/jbossapps/vtsgpej01/configuration
	jboss.server.data.dir = /opt/jbossapps/vtsgpej01/data
	jboss.server.default.config = standalone.xml
	jboss.server.log.dir = /mnt/data/jbossapps/vtsgpej01/log
	jboss.server.name = usgpetl6gst
	jboss.server.persist.config = true
	jboss.server.temp.dir = /opt/jbossapps/vtsgpej01/tmp
	jboss.socket.binding.port-offset = 360
	jdk.debug = release
	jdk.serialFilter = maxbytes=10485760;maxdepth=128;maxarray=100000;maxrefs=300000
	jvm.node.number = vtsgpej01-usgpetl6gst
	line.separator = 

	logging.configuration = file:/opt/jbossapps/vtsgpej01/configuration/logging.properties
	module.path = /opt/jboss_8.1/modules:/opt/jboss_8.1/custom_modules:/opt/jbossapps/vtsgpej01/module_path
	native.encoding = UTF-8
	org.apache.catalina.connector.URI_ENCODING = Cp1252
	org.jboss.boot.log.file = /mnt/data/jbossapps/vtsgpej01/log/server.log
	org.jboss.resolver.warning = true
	os.arch = amd64
	os.name = Linux
	os.version = 4.18.0-553.182.1.el8_10.x86_64
	path.separator = :
	stderr.encoding = UTF-8
	stdout.encoding = UTF-8
	sun.arch.data.model = 64
	sun.boot.library.path = /opt/jdk21-21.0.10/lib
	sun.cpu.endian = little
	sun.io.unicode.encoding = UnicodeLittle
	sun.java.command = /opt/jboss_8.1/jboss-modules.jar -javaagent:/opt/ScienceLogic/lib/jboss_jmx_prometheus_javaagent.jar=127.0.0.1:9901:/opt/jbossapps/vtsgpej01/configuration/prometheus-jmx-config.yaml -mp /opt/jboss_8.1/modules:/opt/jboss_8.1/custom_modules:/opt/jbossapps/vtsgpej01/module_path org.jboss.as.standalone -Djboss.home.dir=/opt/jboss_8.1 -Djboss.server.base.dir=/opt/jbossapps/vtsgpej01 --server-config=standalone.xml -P /opt/jbossapps/vtsgpej01/configuration/local.properties
	sun.java.launcher = SUN_STANDARD
	sun.jnu.encoding = UTF-8
	sun.management.compiler = HotSpot 64-Bit Tiered Compilers
	sun.net.httpserver.maxReqTime = 60
	sun.net.httpserver.maxRspTime = 600
	user.country = US
	user.dir = /home/vtsjbojr
	user.home = /home/vtsjbojr
	user.language = en
	user.name = vtsjbojr
	user.timezone = Europe/Rome
	wildfly.statistics-enabled = true
[2026-12-09 16:22:41,095],  DEBUG,org.jboss.as.config,user[], VM Arguments: -D[Standalone] -javaagent:/opt/jboss_8.1/jboss-modules.jar -Djdk.serialFilter=maxbytes=10485760;maxdepth=128;maxarray=100000;maxrefs=300000 -Xms1024m -Xmx4096m -Djboss.node.name=vtsgpej01-usgpetl6gst -Djvm.node.number=vtsgpej01-usgpetl6gst -Djava.net.preferIPv4Stack=true -Dorg.jboss.resolver.warning=true -Djboss.modules.system.pkgs=org.jboss.byteman,com.sun.crypto.provider -Djava.awt.headless=true -Djboss.server.default.config=standalone.xml -Djboss.server.config.dir=/opt/jbossapps/vtsgpej01/configuration -Djboss.server.log.dir=/mnt/data/jbossapps/vtsgpej01/log -Djboss.server.data.dir=/opt/jbossapps/vtsgpej01/data -Djboss.server.temp.dir=/opt/jbossapps/vtsgpej01/tmp -Djavax.net.ssl.trustStore=/opt/SSLRACF/ugiscerts -Djboss.server.base.dir=/opt/jbossapps/vtsgpej01 -Xlog:gc:/mnt/data/jbossapps/vtsgpej01/log/gc.log:time,level,tags -Djboss.as.management.blocking.timeout=900 -DGPE_NAS_HOME=/QA00GPETEST -Dorg.apache.catalina.connector.URI_ENCODING=Cp1252 -Dfile.encoding=Cp1252 -Djboss.modules.metrics=true -Dwildfly.statistics-enabled=true --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldaps=ALL-UNNAMED --add-exports=jdk.naming.dns/com.sun.jndi.dns=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.net=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED -Dorg.jboss.boot.log.file=/mnt/data/jbossapps/vtsgpej01/log/server.log -Dlogging.configuration=file:/opt/jbossapps/vtsgpej01/configuration/logging.properties 
[2026-12-09 16:22:42,081],   INFO,org.wildfly.security,user[], ELY00001: WildFly Elytron version 2.6.12.Final-redhat-00002
[2026-12-09 16:22:42,619],   INFO,org.jboss.as.controller.management-deprecated,user[], WFLYCTL0028: Attribute 'use-transaction-setup-provider' in the resource at address '/subsystem=ee/context-service=default' is deprecated, and may be removed in a future version. See the attribute description in the output of the read-resource-description operation to learn more about the deprecation.
[2026-12-09 16:22:42,638],   WARN,org.jboss.as.server.deployment.scanner,user[], WFLYDS0006: Reliable deployment behaviour is not possible when auto-deployment of exploded content is enabled (i.e. deployment without use of ".dodeploy"' marker files). Configuration of auto-deployment of exploded content is not recommended in any situation where reliability is desired. Configuring the deployment scanner's auto-deploy-exploded setting to "false" is recommended.
[2026-12-09 16:22:43,985],   INFO,org.jboss.as.server,user[], WFLYSRV0039: Creating http management service using socket-binding (management-http)
[2026-12-09 16:22:43,998],   INFO,  org.xnio,user[], XNIO version 3.8.16.Final-redhat-00001
[2026-12-09 16:22:44,003],   INFO,org.xnio.nio,user[], XNIO NIO Implementation Version 3.8.16.Final-redhat-00001
[2026-12-09 16:22:44,098],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "gpeservices.ear" (runtime-name: "gpeservices.ear")
[2026-12-09 16:22:44,101],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "gpe-ear.ear" (runtime-name: "gpe-ear.ear")
[2026-12-09 16:22:44,101],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "workmanager-ra.rar" (runtime-name: "workmanager-ra.rar")
[2026-12-09 16:22:44,102],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "XA-GPY.ear" (runtime-name: "XA-GPY.ear")
[2026-12-09 16:22:44,102],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "wmq.jakarta.jmsra.rar" (runtime-name: "wmq.jakarta.jmsra.rar")
[2026-12-09 16:22:44,158],   INFO,org.wildfly.extension.elytron.oidc._private,user[], WFLYOIDC0001: Activating WildFly Elytron OIDC Subsystem
[2026-12-09 16:22:44,185],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0004: Deploying JDBC-compliant driver class oracle.jdbc.OracleDriver (version 19.21)
[2026-12-09 16:22:44,197],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0004: Deploying JDBC-compliant driver class com.ibm.db2.jcc.DB2Driver (version 4.33)
[2026-12-09 16:22:44,200],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0004: Deploying JDBC-compliant driver class org.h2.Driver (version 2.2)
[2026-12-09 16:22:44,201],   INFO,org.wildfly.extension.health,user[], WFLYHEALTH0001: Activating Base Health Subsystem
[2026-12-09 16:22:44,227],   INFO,org.jboss.as.clustering.infinispan,user[], WFLYCLINF0001: Activating Infinispan subsystem.
[2026-12-09 16:22:44,233],   WARN,org.wildfly.extension.elytron,user[], WFLYELY00023: KeyStore file '/opt/jbossapps/vtsgpej01/configuration/application.keystore' does not exist. Used blank.
[2026-12-09 16:22:44,236],   INFO,org.wildfly.extension.io,user[], WFLYIO001: Worker 'default' has auto-configured to 8 IO threads with 64 max task threads based on your 4 available processors
[2026-12-09 16:22:44,276],   INFO,org.jboss.remoting,user[], JBoss Remoting version 5.0.31.SP2-redhat-00001
[2026-12-09 16:22:44,279],   WARN,org.wildfly.extension.elytron,user[], WFLYELY01084: KeyStore /opt/jbossapps/vtsgpej01/configuration/application.keystore not found, it will be auto-generated on first use with a self-signed certificate for host localhost
[2026-12-09 16:22:44,370],   INFO,org.jboss.as.jaxrs,user[], WFLYRS0016: RESTEasy version 6.2.19.Final-redhat-00002
[2026-12-09 16:22:44,375],   INFO,org.jboss.as.connector,user[], WFLYJCA0009: Starting Jakarta Connectors Subsystem (WildFly/IronJacamar 3.0.22.Final-redhat-00001)
[2026-12-09 16:22:44,376],   INFO,org.jboss.as.connector.deployers.jdbc,user[], WFLYJCA0018: Started Driver service with driver-name = h2
[2026-12-09 16:22:44,376],   INFO,org.jboss.as.connector.deployers.jdbc,user[], WFLYJCA0018: Started Driver service with driver-name = oracle
[2026-12-09 16:22:44,376],   INFO,org.jboss.as.connector.deployers.jdbc,user[], WFLYJCA0018: Started Driver service with driver-name = db2
[2026-12-09 16:22:44,443],   INFO,org.jboss.as.jsf,user[], WFLYJSF0007: Activated the following Jakarta Server Faces Implementations: [main]
[2026-12-09 16:22:44,529],   INFO,org.jboss.as.webservices,user[], WFLYWS0002: Activating WebServices Extension
[2026-12-09 16:22:44,557],   INFO,org.jboss.as.naming,user[], WFLYNAM0001: Activating Naming Subsystem
[2026-12-09 16:22:44,559],   INFO,org.wildfly.extension.metrics,user[], WFLYMETRICS0001: Activating Base Metrics Subsystem
[2026-12-09 16:22:44,494],   INFO,org.jboss.as.ejb3,user[], WFLYEJB0481: Strict pool slsb-strict-max-pool is using a max instance size of 64 (per class), which is derived from thread worker pool sizing.
[2026-12-09 16:22:44,494],   INFO,org.jboss.as.ejb3,user[], WFLYEJB0482: Strict pool mdb-strict-max-pool is using a max instance size of 16 (per class), which is derived from the number of CPUs on this host.
[2026-12-09 16:22:44,595],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0003: Undertow 2.3.26.SP3-redhat-00001 starting
[2026-12-09 16:22:44,597],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0112: The value 'require-host-http11' attribute in the '/subsystem=undertow/server=default-server/http-listener=default' resource is 'false', which will be ignored. The server now always enforces the RFC 9112 requirement that HTTP/1.1 request messages include a Host header.
[2026-12-09 16:22:44,603],   INFO,org.jboss.as.naming,user[], WFLYNAM0003: Starting Naming Service
[2026-12-09 16:22:44,604],   INFO,org.jboss.as.mail.extension,user[], WFLYMAIL0001: Bound mail session [java:/mail/US0MAIL]
[2026-12-09 16:22:44,628],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0112: The value 'require-host-http11' attribute in the '/subsystem=undertow/server=default-server/https-listener=https' resource is 'false', which will be ignored. The server now always enforces the RFC 9112 requirement that HTTP/1.1 request messages include a Host header.
[2026-12-09 16:22:44,722],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0014: Creating file handler for path '/opt/jboss_8.1/welcome-content' with options [directory-listing: 'false', follow-symlink: 'false', case-sensitive: 'true', safe-symlink-paths: '[]']
[2026-12-09 16:22:44,731],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0012: Started server default-server.
[2026-12-09 16:22:44,735],   INFO,org.wildfly.extension.undertow,user[], Queuing requests.
[2026-12-09 16:22:44,740],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0018: Host default-host starting
[2026-12-09 16:22:44,803],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0006: Undertow HTTPS listener https listening on 0.0.0.0:14363
[2026-12-09 16:22:44,804],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0006: Undertow HTTP listener default listening on 0.0.0.0:14361
[2026-12-09 16:22:44,996],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0098: Bound non-transactional data source: java:/jdbc/XFR-GPX-ORA
[2026-12-09 16:22:45,025],   INFO,org.jboss.as.ejb3,user[], WFLYEJB0493: Jakarta Enterprise Beans subsystem suspension complete
[2026-12-09 16:22:45,037],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0098: Bound non-transactional data source: java:/jdbc/vtpie
[2026-12-09 16:22:45,244],   INFO,org.jboss.as.connector.subsystems.datasources.AbstractDataSourceService$AS7DataSourceDeployer,user[], IJ020018: Enabling <validate-on-match> for java:/jdbc/XA-AUX-DB2
[2026-12-09 16:22:45,251],   INFO,org.wildfly.prospero,user[], jboss-eap-installation-manager version: 1.3.15.Final-redhat-00001
[2026-12-09 16:22:45,328],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0001: Bound data source [java:/jdbc/XA-AUX-DB2]
[2026-12-09 16:22:45,374],   INFO,org.jboss.as.server.deployment.scanner,user[], WFLYDS0013: Started FileSystemDeploymentService for directory /opt/jbossapps/vtsgpej01/deployments/GPE/deployments
[2026-12-09 16:22:45,399],   INFO,org.jboss.ws.common.management,user[], JBWS022052: Starting JBossWS 7.4.1.Final-redhat-00001 (Apache CXF 4.1.8.redhat-00001) 
[2026-12-09 16:22:46,563],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/eis/WorkManager
[2026-12-09 16:22:46,579],   INFO,org.jboss.as.connector.deployers.RaXmlDeployer,user[], IJ020002: Deployed: file:/opt/jbossapps/vtsgpej01/tmp/vfs/temp/tempe3f4d327fc9111de/content-b76a9c3a9a5a4de0/contents/
[2026-12-09 16:22:46,581],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/eis/WorkManager]
[2026-12-09 16:22:46,823],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "GPEServices.war")
[2026-12-09 16:22:48,006],   INFO,org.wildfly.core.installationmanager,user[], WFLYIM0023: Installation was provisioned using the following channel manifest versions: org.jboss.eap.channels:eap-8.1:1.9.0.GA-redhat-00005 (JBoss EAP 8.1 Update 9.0)
[2026-12-09 16:22:49,399],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0016: Registered HTTP upgrade for activemq-remoting protocol handled by http-acceptor-throughput acceptor
[2026-12-09 16:22:49,400],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0016: Registered HTTP upgrade for activemq-remoting protocol handled by http-acceptor acceptor
[2026-12-09 16:22:49,411],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0016: Registered HTTP upgrade for activemq-remoting protocol handled by http-acceptor acceptor
[2026-12-09 16:22:49,417],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0016: Registered HTTP upgrade for activemq-remoting protocol handled by http-acceptor-throughput acceptor
[2026-12-09 16:22:49,554],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "XA-GPY-PF.war")
[2026-12-09 16:22:49,558],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "XA-GPY-WS.war")
[2026-12-09 16:22:49,571],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "XA-GPY-BF.jar")
[2026-12-09 16:22:50,081],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear.XA-GPY-BF.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:22:50,088],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear.XA-GPY-PF.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:22:50,096],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:22:50,096],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:22:50,103],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear.XA-GPY-WS.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:22:50,154],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0002: Bound messaging object to jndi name java:jboss/exported/jms/RemoteConnectionFactory
[2026-12-09 16:22:50,158],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment XA-GPY.ear
[2026-12-09 16:22:50,244],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/JmsXA
[2026-12-09 16:22:50,385],   INFO,org.hibernate.validator.internal.util.Version,user[], HV000001: Hibernate Validator 8.0.2.Final-redhat-00001
[2026-12-09 16:22:50,423],   INFO,org.jboss.as.connector.services.resourceadapters.ResourceAdapterActivatorService$ResourceAdapterActivator,user[], IJ020002: Deployed: file://RaActivatoractivemq-ra
[2026-12-09 16:22:50,425],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/JmsXA]
[2026-12-09 16:22:50,426],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0118: Binding connection factory named java:/JmsXA to alias java:jboss/DefaultJMSConnectionFactory
[2026-12-09 16:22:50,957],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment XA-GPY-WS.war
[2026-12-09 16:22:50,975],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment XA-GPY-PF.war
[2026-12-09 16:22:50,991],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment XA-GPY-BF.jar
[2026-12-09 16:22:51,016],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'DummyBean' in deployment unit 'subdeployment "XA-GPY-BF.jar" of deployment "XA-GPY.ear"' are as follows:

	java:global/XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBeanHome
	java:app/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBeanHome
	java:module/DummyBean!it.usi.xframe.gpy.ejb.DummyBeanHome
	java:jboss/exported/XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBeanHome
	java:global/XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBean
	java:app/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBean
	java:module/DummyBean!it.usi.xframe.gpy.ejb.DummyBean
	java:jboss/exported/XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBean
	ejb:XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBean

[2026-12-09 16:22:51,299],   INFO,org.jboss.weld.Version,user[], WELD-000900: 5.1.6 (redhat)
[2026-12-09 16:22:52,479],   INFO,org.jboss.as.connector.deployers.RADeployer,user[], IJ020001: Required license terms for file:/opt/jbossapps/vtsgpej01/tmp/vfs/temp/tempe3f4d327fc9111de/content-a1168a86be7c7c31/contents/
[2026-12-09 16:22:52,760],   INFO,org.jboss.as.connector.deployers.RaXmlDeployer,user[], IJ020001: Required license terms for file:/opt/jbossapps/vtsgpej01/tmp/vfs/temp/tempe3f4d327fc9111de/content-a1168a86be7c7c31/contents/
[2026-12-09 16:22:52,772],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/jms/QA00GPEGPEFACTORYMQ
[2026-12-09 16:22:52,773],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/jms/SIRONGPEFACTORY
[2026-12-09 16:22:52,773],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/jms/QA01GPEGPECONN
[2026-12-09 16:22:52,774],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/jms/QA01GPEGPYCONN
[2026-12-09 16:22:52,776],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/topic/QA00GPEGPETOPICFACTORY
[2026-12-09 16:22:52,777],   INFO,org.jboss.as.connector.deployers.RaXmlDeployer,user[], wmq.jakarta.jmsra.rar: MQJCA5003: 'maxSequentialDeliveryFailures' cannot be set outside Websphere Liberty Profile
[2026-12-09 16:22:52,885],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEABRISPOSTEDEST
[2026-12-09 16:22:52,887],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYFeedbackQueue
[2026-12-09 16:22:52,887],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.SDD.FROM.SWIFT.CONTROL
[2026-12-09 16:22:52,888],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBACXSI22BAPayloadQueue
[2026-12-09 16:22:52,888],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMLateOut
[2026-12-09 16:22:52,889],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPECoreOutRelease
[2026-12-09 16:22:52,890],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYRequestTriggerQueue
[2026-12-09 16:22:52,890],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYUNCRLT22BAPayloadQueue
[2026-12-09 16:22:52,891],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_ET02_TEFADDR1_LEG2GPE_TRIGGER
[2026-12-09 16:22:52,891],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2BACXROBPayloadQueue
[2026-12-09 16:22:52,892],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYFeedbackPayloadQueue
[2026-12-09 16:22:52,893],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPEB2BOutRelease
[2026-12-09 16:22:52,893],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEMESSAGETOEBA
[2026-12-09 16:22:52,894],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEFILENOTOFIQUEUE
[2026-12-09 16:22:52,894],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.EMBARGO.RESPONSE
[2026-12-09 16:22:52,895],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEGORMESSGENDEST
[2026-12-09 16:22:52,895],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.SDD.FROM.SWIFT.PAYLOAD
[2026-12-09 16:22:52,896],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPECoreOutBlock
[2026-12-09 16:22:52,896],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE_REQUEST_CEE_IN
[2026-12-09 16:22:52,897],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2BACXCZPPayloadQueue
[2026-12-09 16:22:52,897],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.SDD.TO.SWIFT.PAYLOAD
[2026-12-09 16:22:52,898],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.SDD.TO.SWIFT.CONTROL
[2026-12-09 16:22:52,898],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2UNCRLT2PayloadQueue
[2026-12-09 16:22:52,899],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2BACXSI2PayloadQueue
[2026-12-09 16:22:52,900],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/EEMTOGPEB2BInBlock
[2026-12-09 16:22:52,900],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEPHYSMESGENCONTAINER
[2026-12-09 16:22:52,901],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPENOTIFICAEVENTIDEST
[2026-12-09 16:22:52,901],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPECHANNELSHISTORY
[2026-12-09 16:22:52,902],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEACQUIMSGSTANDARDDEST
[2026-12-09 16:22:52,902],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2BACXHUHPayloadQueue
[2026-12-09 16:22:52,903],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEATTIVAPOOLDIRDEST
[2026-12-09 16:22:52,903],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEMESSAGEFROMEBA
[2026-12-09 16:22:52,904],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2UNCRBGSPayloadQueue
[2026-12-09 16:22:52,904],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEBULKRECIPIENTQUEU
[2026-12-09 16:22:52,905],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.DFU.FEEDBACK.QUEUE
[2026-12-09 16:22:52,905],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMCoreOut
[2026-12-09 16:22:52,906],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBACXHUH2BAPayloadQueue
[2026-12-09 16:22:52,906],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYUNCRBGS2BAPayloadQueue
[2026-12-09 16:22:52,906],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_ET02_TEFADDR1_GPE2LEG_TRIGGER
[2026-12-09 16:22:52,907],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE_REQUEST_CEE_OUT
[2026-12-09 16:22:52,907],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPENOTOFICATIONMANAGERDEST
[2026-12-09 16:22:52,908],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.BATCH.REQUEST
[2026-12-09 16:22:52,908],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYSepa2PacsTriggerQueue
[2026-12-09 16:22:52,909],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/EEMTOGPECoreInBlock
[2026-12-09 16:22:52,909],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBACXCZP2BAPayloadQueue
[2026-12-09 16:22:52,910],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMB2BOut
[2026-12-09 16:22:52,910],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEPAYMENTRECIPIENT
[2026-12-09 16:22:52,910],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/EEMTOGPEB2BInRelease
[2026-12-09 16:22:52,911],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEACQUISIZIONEMESURGENTEDEST
[2026-12-09 16:22:52,911],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/EEMTOGPECoreInRelease
[2026-12-09 16:22:52,912],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2UNCREE2PayloadQueue
[2026-12-09 16:22:52,912],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2UNCRSKBPayloadQueue
[2026-12-09 16:22:52,913],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYVBRILV22BAPayloadQueue
[2026-12-09 16:22:52,913],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEMESSAGIOUTPUTDEST
[2026-12-09 16:22:52,914],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/EEMTOGPEB2BOutBlock
[2026-12-09 16:22:52,914],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2VBRILV2PayloadQueue
[2026-12-09 16:22:52,915],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYUNCRSKB2BAPayloadQueue
[2026-12-09 16:22:52,915],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYGPY2GPEQueue
[2026-12-09 16:22:52,916],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/EEMTOGPELateOutRelease
[2026-12-09 16:22:52,916],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYUNCREE22BAPayloadQueue
[2026-12-09 16:22:52,917],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.BATCH.HOST2UNIX
[2026-12-09 16:22:52,918],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYPacs2SepaTriggerQueue
[2026-12-09 16:22:52,918],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.BATCH.MONITOR
[2026-12-09 16:22:52,919],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBatchMonitorQueue
[2026-12-09 16:22:52,920],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPECONCURRENTTASKTAIF
[2026-12-09 16:22:52,920],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEACQFILEURGDEST
[2026-12-09 16:22:52,921],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.TO.ARCHIVE
[2026-12-09 16:22:52,921],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMB2BIn
[2026-12-09 16:22:52,922],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMCoreIn
[2026-12-09 16:22:52,922],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYRequestPayloadQueue
[2026-12-09 16:22:52,922],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEACQUIFILESTANDARDDEST
[2026-12-09 16:22:52,923],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPELateOutBlock
[2026-12-09 16:22:52,923],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBACXROB2BAPayloadQueue
[2026-12-09 16:22:52,953],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/topic/QA00GPEATTLISTENERFISYSTOPICDEST
[2026-12-09 16:22:52,954],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/topic/QA00GPENOTIFYACTIONS
[2026-12-09 16:22:52,958],   INFO,org.jboss.as.connector.deployers.RaXmlDeployer,user[], IJ020002: Deployed: file:/opt/jbossapps/vtsgpej01/tmp/vfs/temp/tempe3f4d327fc9111de/content-a1168a86be7c7c31/contents/
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPECONCURRENTTASKTAIF]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEGORMESSGENDEST]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBatchMonitorQueue]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMCoreIn]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPECoreOutRelease]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPENOTIFICAEVENTIDEST]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.SDD.TO.SWIFT.PAYLOAD]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYGPY2GPEQueue]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPECoreOutBlock]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE_REQUEST_CEE_OUT]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBACXCZP2BAPayloadQueue]
[2026-12-09 16:22:52,965],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.BATCH.HOST2UNIX]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/EEMTOGPEB2BOutBlock]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE_REQUEST_CEE_IN]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYFeedbackPayloadQueue]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2VBRILV2PayloadQueue]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYFeedbackQueue]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBACXSI22BAPayloadQueue]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2BACXHUHPayloadQueue]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.DFU.FEEDBACK.QUEUE]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.BATCH.MONITOR]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.BATCH.REQUEST]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.SDD.FROM.SWIFT.CONTROL]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPEB2BOutRelease]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPECHANNELSHISTORY]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYVBRILV22BAPayloadQueue]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEABRISPOSTEDEST]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMLateOut]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEPAYMENTRECIPIENT]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2BACXSI2PayloadQueue]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2UNCRBGSPayloadQueue]
[2026-12-09 16:22:52,966],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/jms/QA00GPEGPEFACTORYMQ]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYRequestTriggerQueue]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBACXHUH2BAPayloadQueue]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2UNCREE2PayloadQueue]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_ET02_TEFADDR1_GPE2LEG_TRIGGER]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEMESSAGIOUTPUTDEST]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.SDD.FROM.SWIFT.PAYLOAD]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYUNCRSKB2BAPayloadQueue]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPELateOutBlock]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMCoreOut]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/EEMTOGPELateOutRelease]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/jms/QA01GPEGPECONN]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2BACXROBPayloadQueue]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYUNCRLT22BAPayloadQueue]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEACQUISIZIONEMESURGENTEDEST]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.TO.ARCHIVE]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEPHYSMESGENCONTAINER]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/EEMTOGPECoreInRelease]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEACQUIFILESTANDARDDEST]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBACXROB2BAPayloadQueue]
[2026-12-09 16:22:52,967],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYPacs2SepaTriggerQueue]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEFILENOTOFIQUEUE]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2UNCRLT2PayloadQueue]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEMESSAGETOEBA]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYRequestPayloadQueue]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/jms/QA01GPEGPYCONN]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/jms/SIRONGPEFACTORY]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEACQUIMSGSTANDARDDEST]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/topic/QA00GPEATTLISTENERFISYSTOPICDEST]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.SDD.TO.SWIFT.CONTROL]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/EEMTOGPECoreInBlock]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPENOTOFICATIONMANAGERDEST]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2UNCRSKBPayloadQueue]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEATTIVAPOOLDIRDEST]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMB2BOut]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEACQFILEURGDEST]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.EMBARGO.RESPONSE]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_ET02_TEFADDR1_LEG2GPE_TRIGGER]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYUNCREE22BAPayloadQueue]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2BACXCZPPayloadQueue]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMB2BIn]
[2026-12-09 16:22:52,969],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/topic/QA00GPEGPETOPICFACTORY]
[2026-12-09 16:22:52,969],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYSepa2PacsTriggerQueue]
[2026-12-09 16:22:52,969],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEBULKRECIPIENTQUEU]
[2026-12-09 16:22:52,969],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYUNCRBGS2BAPayloadQueue]
[2026-12-09 16:22:52,969],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/topic/QA00GPENOTIFYACTIONS]
[2026-12-09 16:22:52,968],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/EEMTOGPEB2BInBlock]
[2026-12-09 16:22:52,969],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEMESSAGEFROMEBA]
[2026-12-09 16:22:52,969],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/EEMTOGPEB2BInRelease]
[2026-12-09 16:22:53,194],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 16:22:53,199],   INFO,io.undertow.servlet,user[], Initializing Spring root WebApplicationContext
[2026-12-09 16:22:53,200],   INFO,org.springframework.web.context.ContextLoader,user[], Root WebApplicationContext: initialization started
[2026-12-09 16:22:53,203],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 16:22:53,228],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/XA-GPY-WS' for server 'default-server'
[2026-12-09 16:22:54,795],   INFO,it.usi.xframe.gpy.ApplicationConfig,user[], GPY.ApplicationConfig: received reference for spring:ApplicationContext. Type: org.springframework.web.context.support.XmlWebApplicationContext
[2026-12-09 16:22:54,797],  DEBUG,it.usi.xframe.gpy.ApplicationConfig,user[], Loading [gpy.properties] in ApplicationConfig...
[2026-12-09 16:22:54,798],   INFO,it.usi.xframe.gpy.ApplicationConfig,user[], ApplicationConfig: initialization completed
[2026-12-09 16:22:54,827],   INFO,it.usi.xframe.gpy.GpyMessageListenerContainer,user[], initialize() - GpyMessageListenerContainer for destination 'jms/QA00GPEC_GPE.BATCH.REQUEST' is switched ON
[2026-12-09 16:22:54,831],   INFO,it.usi.xframe.gpy.GpyMessageListenerContainer,user[], initialize() - GpyMessageListenerContainer for destination 'jms/GPEGPYRequestTriggerQueue' is switched ON
[2026-12-09 16:22:54,873],  DEBUG,it.usi.xframe.gpy.GpyMessageListenerContainer,user[], Resumed paused task: org.springframework.jms.listener.DefaultMessageListenerContainer$AsyncMessageListenerInvoker@63e36a1a
[2026-12-09 16:22:54,885],  DEBUG,it.usi.xframe.gpy.GpyMessageListenerContainer,user[], Resumed paused task: org.springframework.jms.listener.DefaultMessageListenerContainer$AsyncMessageListenerInvoker@27162686
[2026-12-09 16:22:54,889],   INFO,org.springframework.web.context.ContextLoader,user[], Root WebApplicationContext initialized in 1687 ms
[2026-12-09 16:22:54,889],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/XA-GPY-PF' for server 'default-server'
[2026-12-09 16:22:56,881],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpeservices.ear" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:22:57,007],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpeservices.ear.GPEServices.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:22:57,008],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment gpeservices.ear
[2026-12-09 16:22:57,100],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment GPEServices.war
[2026-12-09 16:22:57,427],  DEBUG,vtpieLogger,user[], VTPConfig >> loading vtpConfig property files.
[2026-12-09 16:22:57,487],   INFO,org.jboss.ws.cxf.metadata,user[], JBWS024061: Adding service endpoint metadata: id=it.vtfinance.gpeservices.services.impl.ExternalSystemWsService
 address=http://10.111.120.48:14361/GPEServices/ExternalSystemWsService
 implementor=it.vtfinance.gpeservices.services.impl.ExternalSystemWsService
 serviceName={http://ws.ai.banks.msit.at}ExternalSystemWsServiceService
 portName={http://ws.ai.banks.msit.at}ExternalSystemWsPort
 annotationWsdlLocation=null
 wsdlLocationOverride=null
 mtomEnabled=false
[2026-12-09 16:22:57,488],   INFO,org.jboss.ws.cxf.metadata,user[], JBWS024061: Adding service endpoint metadata: id=it.vtfinance.gpeservices.services.business.cidwatchlist.CIDWatchList
 address=http://10.111.120.48:14361/GPEServices/CIDWatchList
 implementor=it.vtfinance.gpeservices.services.business.cidwatchlist.CIDWatchList
 serviceName={http://cidwatchlist.business.services.gpeservices.vtfinance.it/}CIDWatchListService
 portName={http://cidwatchlist.business.services.gpeservices.vtfinance.it/}CIDWatchListPort
 annotationWsdlLocation=null
 wsdlLocationOverride=null
 mtomEnabled=false
[2026-12-09 16:22:58,251],   WARN,org.springframework.web.context.support.SpringBeanAutowiringSupport,user[], Current WebApplicationContext is not available for processing of ExternalSystemWsService: Make sure this class gets constructed in a Spring web application after the Spring WebApplicationContext has been initialized. Proceeding without injection.
[2026-12-09 16:22:58,478],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/bsh-1.2b7.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 16:22:58,478],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/GLUE-STD.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 16:22:58,478],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/quartz.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 16:22:58,478],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/osuser-1.0-dev-2Feb05.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 16:22:58,478],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/propertyset-1.4.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 16:22:58,478],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/commons-logging.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 16:22:58,479],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry oscore-2.2.5.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 16:22:58,778],   INFO,org.jboss.ws.cxf.deployment,user[], JBWS024074: WSDL published to: file:/var/log/jbossapps/vtsgpej01/data/wsdl/gpeservices.ear/GPEServices.war/ExternalSystemWsServiceService.wsdl
[2026-12-09 16:22:58,824],   INFO,org.jboss.ws.cxf.deployment,user[], JBWS024074: WSDL published to: file:/var/log/jbossapps/vtsgpej01/data/wsdl/gpeservices.ear/GPEServices.war/CIDWatchListService.wsdl
[2026-12-09 16:22:58,912],   INFO,org.jboss.as.webservices,user[], WFLYWS0003: Starting service jboss.ws.endpoint."gpeservices.ear"."GPEServices.war"."it.vtfinance.gpeservices.services.business.cidwatchlist.CIDWatchList"
[2026-12-09 16:22:58,914],   INFO,org.jboss.as.webservices,user[], WFLYWS0003: Starting service jboss.ws.endpoint."gpeservices.ear"."GPEServices.war"."it.vtfinance.gpeservices.services.impl.ExternalSystemWsService"
[2026-12-09 16:22:59,680],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 16:22:59,688],   INFO,io.undertow.servlet,user[], Initializing Spring root WebApplicationContext
[2026-12-09 16:22:59,688],   INFO,org.springframework.web.context.ContextLoader,user[], Root WebApplicationContext: initialization started
[2026-12-09 16:23:00,543],   INFO,org.wildfly.naming,user[], WildFly Naming version 2.0.1.Final-redhat-00001
[2026-12-09 16:23:00,755],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "AdapterTester.war")
[2026-12-09 16:23:00,755],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "vtpie-input.war")
[2026-12-09 16:23:00,755],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "gpe-init.jar")
[2026-12-09 16:23:00,756],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "vtpie-console.war")
[2026-12-09 16:23:00,755],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "businessdelegate.jar")
[2026-12-09 16:23:00,770],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "vtpiebanking.war")
[2026-12-09 16:23:00,791],   INFO,org.springframework.web.context.ContextLoader,user[], Root WebApplicationContext initialized in 1103 ms
[2026-12-09 16:23:00,791],   INFO,vtpieLogger,user[], GpeServicesInit: Context initialized: Proceeding to initialize GPEServices...
[2026-12-09 16:23:00,792],  DEBUG,vtpieLogger,user[], GpeServicesConfig: Searching for resource: GPEServices.properties
[2026-12-09 16:23:00,826],  DEBUG,vtpieLogger,user[], GpeServicesConfig: Loading: GPEServices.properties
[2026-12-09 16:23:00,827],   INFO,vtpieLogger,user[], GPEServices init >> Spring context initialized.
[2026-12-09 16:23:00,882],   INFO,jakarta.enterprise.resource.webcontainer.faces.config,user[], Initializing Mojarra 4.0.22.redhat-00001 for context '/GPEServices'
[2026-12-09 16:23:01,903],   INFO,io.undertow.servlet,user[], Initializing Spring MessageDispatcherServlet 'services'
[2026-12-09 16:23:01,903],   INFO,org.springframework.ws.transport.http.MessageDispatcherServlet,user[], Initializing Servlet 'services'
[2026-12-09 16:23:02,304],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry iText-toolbox.jar in /content/gpe-ear.ear/vtpiebanking.war/WEB-INF/lib/itext-2.1.5.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 16:23:02,304],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry iText-toolbox-2.1.5.jar in /content/gpe-ear.ear/vtpiebanking.war/WEB-INF/lib/itext-2.1.5.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 16:23:02,689],   INFO,org.springframework.ws.transport.http.MessageDispatcherServlet,user[], Completed initialization in 785 ms
[2026-12-09 16:23:02,689],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/GPEServices' for server 'default-server'
[2026-12-09 16:23:02,775],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.vtpie-console.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,776],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.gpe-init.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,789],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.process-dispatcher.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,789],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.process-dispatcher.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,791],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersVTPIE.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,792],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersVTPIE.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,798],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.GUIController.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,798],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.GUIController.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,801],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.parser.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,802],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.parser.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,798],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersBE.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,804],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersBE.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,811],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,811],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,820],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.operation-manager.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,820],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.operation-manager.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,825],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.mlp.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,826],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.mlp.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,830],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.commons.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,830],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.commons.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,836],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.businessdelegate.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,838],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdapterTester.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,840],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.adapters.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,840],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.adapters.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,844],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.access-bridge.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,844],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.access-bridge.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,848],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersUI.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,848],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersUI.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:02,860],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.vtpie-input.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:03,002],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.vtpiebanking.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 16:23:03,081],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment gpe-ear.ear
[2026-12-09 16:23:03,128],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment gpe-init.jar
[2026-12-09 16:23:03,129],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'StartUpServiceBean' in deployment unit 'subdeployment "gpe-init.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/gpe-init/StartUpServiceBean!it.vtfinance.vtpie.ejbs.startup.StartUpServiceBean
	java:app/gpe-init/StartUpServiceBean!it.vtfinance.vtpie.ejbs.startup.StartUpServiceBean
	java:module/StartUpServiceBean!it.vtfinance.vtpie.ejbs.startup.StartUpServiceBean
	java:global/gpe-ear/gpe-init/StartUpServiceBean
	java:app/gpe-init/StartUpServiceBean
	java:module/StartUpServiceBean

[2026-12-09 16:23:03,149],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment businessdelegate.jar
[2026-12-09 16:23:03,151],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'CreditorSDDServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	java:app/businessdelegate/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	java:module/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	java:jboss/exported/gpe-ear/businessdelegate/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	ejb:gpe-ear/businessdelegate/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	java:global/gpe-ear/businessdelegate/CreditorSDDServiceBean
	java:app/businessdelegate/CreditorSDDServiceBean
	java:module/CreditorSDDServiceBean

[2026-12-09 16:23:03,151],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'SDDServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	java:app/businessdelegate/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	java:module/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	java:jboss/exported/gpe-ear/businessdelegate/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	ejb:gpe-ear/businessdelegate/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	java:global/gpe-ear/businessdelegate/SDDServiceBean
	java:app/businessdelegate/SDDServiceBean
	java:module/SDDServiceBean

[2026-12-09 16:23:03,151],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'WsMandateManagementBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	java:app/businessdelegate/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	java:module/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	java:jboss/exported/gpe-ear/businessdelegate/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	ejb:gpe-ear/businessdelegate/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	java:global/gpe-ear/businessdelegate/WsMandateManagementBean
	java:app/businessdelegate/WsMandateManagementBean
	java:module/WsMandateManagementBean

[2026-12-09 16:23:03,151],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'VtpieTechServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	java:app/businessdelegate/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	java:module/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	java:jboss/exported/gpe-ear/businessdelegate/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	ejb:gpe-ear/businessdelegate/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	java:global/gpe-ear/businessdelegate/VtpieTechServiceBean
	java:app/businessdelegate/VtpieTechServiceBean
	java:module/VtpieTechServiceBean

[2026-12-09 16:23:03,151],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'WSSedaTaxCodeServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	java:app/businessdelegate/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	java:module/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	java:jboss/exported/gpe-ear/businessdelegate/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	ejb:gpe-ear/businessdelegate/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	java:global/gpe-ear/businessdelegate/WSSedaTaxCodeServiceBean
	java:app/businessdelegate/WSSedaTaxCodeServiceBean
	java:module/WSSedaTaxCodeServiceBean

[2026-12-09 16:23:03,151],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'UtilityManagerServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	java:app/businessdelegate/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	java:module/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	java:jboss/exported/gpe-ear/businessdelegate/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	ejb:gpe-ear/businessdelegate/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	java:global/gpe-ear/businessdelegate/UtilityManagerServiceBean
	java:app/businessdelegate/UtilityManagerServiceBean
	java:module/UtilityManagerServiceBean

[2026-12-09 16:23:03,151],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'SBServiceImpl' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	java:app/businessdelegate/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	java:module/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	java:jboss/exported/gpe-ear/businessdelegate/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	ejb:gpe-ear/businessdelegate/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	java:global/gpe-ear/businessdelegate/SBServiceImpl
	java:app/businessdelegate/SBServiceImpl
	java:module/SBServiceImpl

[2026-12-09 16:23:03,151],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'ItemLockServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	java:app/businessdelegate/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	java:module/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	java:jboss/exported/gpe-ear/businessdelegate/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	ejb:gpe-ear/businessdelegate/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	java:global/gpe-ear/businessdelegate/ItemLockServiceBean
	java:app/businessdelegate/ItemLockServiceBean
	java:module/ItemLockServiceBean

[2026-12-09 16:23:03,151],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'DebtorProfileBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	java:app/businessdelegate/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	java:module/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	java:jboss/exported/gpe-ear/businessdelegate/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	ejb:gpe-ear/businessdelegate/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	java:global/gpe-ear/businessdelegate/DebtorProfileBean
	java:app/businessdelegate/DebtorProfileBean
	java:module/DebtorProfileBean

[2026-12-09 16:23:03,154],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment vtpie-console.war
[2026-12-09 16:23:03,169],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment AdapterTester.war
[2026-12-09 16:23:03,313],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment vtpie-input.war
[2026-12-09 16:23:03,327],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment vtpiebanking.war
[2026-12-09 16:23:03,549],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.NavigatorsTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,549],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.availability.isServiceAvailable due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,550],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.TOCItemTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,552],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.help.VtHelp due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,552],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.availability.isMultiLangApplication due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,553],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.funzione.VtFunction due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,554],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.IndexItemTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,555],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.page.VtOutProperty due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,557],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.vttable.vttableulli.VtTableUlLi due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,558],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.page.VtAuthPageSection due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,560],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.vtparamcontext.VtParamContext due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,563],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.funzione.VtFunction due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,576],  DEBUG,vtpieLogger,user[], VTPConfig >> loading vtpConfig property files.
[2026-12-09 16:23:03,594],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.vttable.vttabletrtd.VtTableTrTd due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,596],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.struts.Button due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,597],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.SearchTOCItemTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:03,598],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.ValidateTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 16:23:04,386],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 16:23:04,388],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], :: Loading application configuration ... ::
[2026-12-09 16:23:04,390],   INFO,    stdout,user[], INFO [VTPie-Input] :: Loading application configuration ... ::
[2026-12-09 16:23:04,395],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 16:23:04,405],   INFO,vtpieLogger,user[], GPE START UP >> Application process begin ...
[2026-12-09 16:23:04,406],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 16:23:04,410],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 16:23:04,418],   INFO,vtpieLogger,user[], Istanza MBeanServer creata.
[2026-12-09 16:23:04,419],   INFO,vtpieLogger,user[], VtpieDomain:name=FileSystemListener,type=file registrato.
[2026-12-09 16:23:04,420],   INFO,vtpieLogger,user[], VtpieDomain:name=localhost,type=server registrato.
[2026-12-09 16:23:04,420],   INFO,vtpieLogger,user[], VtpieDomain:name=ConfigurationManager,type=config registrato.
[2026-12-09 16:23:04,421],   INFO,vtpieLogger,user[], VtpieDomain:name=VtpieLogger,type=logger registrato.
[2026-12-09 16:23:04,421],   INFO,vtpieLogger,user[], VtpieDomain:name=BatchManagement,type=batch registrato.
[2026-12-09 16:23:04,421],   INFO,vtpieLogger,user[], Waiting for GPEConfiguration being ready...
[2026-12-09 16:23:04,422],   INFO,vtpieLogger,user[], VtpieDomain:name=AccessBridgeManagement,type=accessBridge registrato.
[2026-12-09 16:23:04,422],   INFO,vtpieLogger,user[], VtpieDomain:name=JMSMonitoring,type=Monitoring registrato.
[2026-12-09 16:23:04,422],  DEBUG,vtpieLogger,user[], Inizializzazione HTMLAdaptor.
[2026-12-09 16:23:04,425],   INFO,vtpieLogger,user[], GPE invoked but not yet inited. Initializing...
[2026-12-09 16:23:04,426],  DEBUG,vtpieLogger,user[], GPE | Loading all configuration files ...
[2026-12-09 16:23:04,428],  DEBUG,vtpieLogger,user[], Loading resource: vtpConfig.properties
[2026-12-09 16:23:04,443],  DEBUG,vtpieLogger,user[], Inizializzazione Notification Listener.
[2026-12-09 16:23:04,444],   INFO,vtpieLogger,user[], VtpieAgent is running
[2026-12-09 16:23:04,444],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/vtpie-console' for server 'default-server'
[2026-12-09 16:23:04,468],   INFO,vtpieLogger,user[], Loaded vtpConfig.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpConfig.properties
[2026-12-09 16:23:04,468],  DEBUG,vtpieLogger,user[], Loading resource: vtpiebatch.properties
[2026-12-09 16:23:04,473],   INFO,vtpieLogger,user[], Loaded vtpiebatch.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpiebatch.properties
[2026-12-09 16:23:04,473],  DEBUG,vtpieLogger,user[], Loading resource: vtpieJndi.properties
[2026-12-09 16:23:04,480],   INFO,vtpieLogger,user[], Loaded vtpieJndi.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpieJndi.properties
[2026-12-09 16:23:04,481],  DEBUG,vtpieLogger,user[], Loading resource: notification.properties
[2026-12-09 16:23:04,492],   INFO,vtpieLogger,user[], Loaded notification.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./notification.properties
[2026-12-09 16:23:04,492],  DEBUG,vtpieLogger,user[], Loading resource: sepaReachability.properties
[2026-12-09 16:23:04,493],   INFO,vtpieLogger,user[], Loaded sepaReachability.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./sepaReachability.properties
[2026-12-09 16:23:04,493],  DEBUG,vtpieLogger,user[], Loading resource: adaptersMapping.properties
[2026-12-09 16:23:04,495],   INFO,vtpieLogger,user[], Loaded adaptersMapping.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./adaptersMapping.properties
[2026-12-09 16:23:04,495],  DEBUG,vtpieLogger,user[], Loading resource: authentication.properties
[2026-12-09 16:23:04,496],   INFO,vtpieLogger,user[], Loaded authentication.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./authentication.properties
[2026-12-09 16:23:04,496],  DEBUG,vtpieLogger,user[], Loading resource: vtpie-input.properties
[2026-12-09 16:23:04,498],   INFO,vtpieLogger,user[], Loaded vtpie-input.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpie-input.properties
[2026-12-09 16:23:04,505],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], VTPie Installed on Bank -> BE
[2026-12-09 16:23:04,505],   INFO,    stdout,user[], INFO [VTPie-Input] VTPie Installed on Bank -> BE
[2026-12-09 16:23:04,507],  DEBUG,vtpieLogger,user[], Path normalization: from [/QA00GPETEST/starchive/] to [/QA00GPETEST/starchive/]
[2026-12-09 16:23:04,508],  DEBUG,vtpieLogger,user[], Path normalization: from [/QA00GPETEST/tempUpload] to [/QA00GPETEST/tempUpload]
[2026-12-09 16:23:04,512],   INFO,vtpieLogger,user[], GPEConfiguration ready. Initializing spring context..
[2026-12-09 16:23:04,513],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[],  PATH STARCHIVE -> /QA00GPETEST/starchive/
[2026-12-09 16:23:04,513],   INFO,    stdout,user[], INFO [VTPie-Input]  PATH STARCHIVE -> /QA00GPETEST/starchive/
[2026-12-09 16:23:04,513],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[],  PATH UPLOAD 	 -> /QA00GPETEST/tempUpload
[2026-12-09 16:23:04,513],   INFO,    stdout,user[], INFO [VTPie-Input]  PATH UPLOAD 	 -> /QA00GPETEST/tempUpload
[2026-12-09 16:23:04,513],  DEBUG,vtpieLogger,user[], GPEFileSystem: placeHolderPath map created: {nasPath=/QA00GPETEST, localPath=/US00GPEWORK/QA}
[2026-12-09 16:23:04,514],  DEBUG,vtpieLogger,user[], Path normalization: from [/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpieJndi.properties] to [/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpieJndi.properties]
[2026-12-09 16:23:04,517],  DEBUG,vtpieLogger,user[], Splitting entries found in key: it/vtfinance/vtpie/commons/resources/spring/spring-context-be.xml
[2026-12-09 16:23:04,519],  ERROR,    stderr,user[], log4j:WARN No appenders could be found for logger (it.vtfinance.vtpie.ui.commons.ApplicationConfigurator).
[2026-12-09 16:23:04,519],  ERROR,    stderr,user[], log4j:WARN Please initialize the log4j system properly.
[2026-12-09 16:23:04,520],  DEBUG,vtpieLogger,user[], Path normalization: from [/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpConfig.properties] to [/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpConfig.properties]
[2026-12-09 16:23:04,521],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load State...
[2026-12-09 16:23:04,522],   INFO,    stdout,user[], INFO [VTPie-Input] Load State...
[2026-12-09 16:23:04,522],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_STATE_FILE
[2026-12-09 16:23:04,522],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_STATE_FILE
[2026-12-09 16:23:04,522],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_STATE_FILE
[2026-12-09 16:23:04,522],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_STATE_FILE
[2026-12-09 16:23:04,541],   WARN,io.undertow.servlet,user[], UT015020: Path /* is secured for some HTTP methods, however it is not secured for [TRACE, HEAD, DELETE, CONNECT, OPTIONS, PUT]
[2026-12-09 16:23:04,792],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load FormatType...
[2026-12-09 16:23:04,792],   INFO,    stdout,user[], INFO [VTPie-Input] Load FormatType...
[2026-12-09 16:23:04,792],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_FORMAT_TYPE
[2026-12-09 16:23:04,792],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_FORMAT_TYPE
[2026-12-09 16:23:04,792],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_FORMAT_TYPE
[2026-12-09 16:23:04,792],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_FORMAT_TYPE
[2026-12-09 16:23:04,817],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/AdapterTester' for server 'default-server'
[2026-12-09 16:23:04,886],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load MessageType...
[2026-12-09 16:23:04,886],   INFO,    stdout,user[], INFO [VTPie-Input] Load MessageType...
[2026-12-09 16:23:04,886],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_MESSAGE_TYPE
[2026-12-09 16:23:04,886],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_MESSAGE_TYPE
[2026-12-09 16:23:04,886],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_MESSAGE_TYPE
[2026-12-09 16:23:04,886],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_MESSAGE_TYPE
[2026-12-09 16:23:04,923],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load Channel...
[2026-12-09 16:23:04,923],   INFO,    stdout,user[], INFO [VTPie-Input] Load Channel...
[2026-12-09 16:23:04,923],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Loading all channels ...
[2026-12-09 16:23:04,923],   INFO,    stdout,user[], INFO [VTPie-Input] Loading all channels ...
[2026-12-09 16:23:04,923],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_CHANNEL_NO_FILTER
[2026-12-09 16:23:04,923],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_CHANNEL_NO_FILTER
[2026-12-09 16:23:05,209],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load Channel Access Bridge...
[2026-12-09 16:23:05,209],   INFO,    stdout,user[], INFO [VTPie-Input] Load Channel Access Bridge...
[2026-12-09 16:23:05,209],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_CHANNEL_ACCESSBRIDGE
[2026-12-09 16:23:05,209],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_CHANNEL_ACCESSBRIDGE
[2026-12-09 16:23:05,209],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_CHANNEL_ACCESSBRIDGE
[2026-12-09 16:23:05,209],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_CHANNEL_ACCESSBRIDGE
[2026-12-09 16:23:05,240],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load VT Table Name...
[2026-12-09 16:23:05,240],   INFO,    stdout,user[], INFO [VTPie-Input] Load VT Table Name...
[2026-12-09 16:23:05,240],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : GET_TABLES_NAME
[2026-12-09 16:23:05,240],   INFO,    stdout,user[], INFO [VTPie-Input] Query : GET_TABLES_NAME
[2026-12-09 16:23:05,240],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : GET_TABLES_NAME
[2026-12-09 16:23:05,240],   INFO,    stdout,user[], INFO [VTPie-Input] Query : GET_TABLES_NAME
[2026-12-09 16:23:05,626],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Started with DB Connection
[2026-12-09 16:23:05,626],   INFO,    stdout,user[], INFO [VTPie-Input] Started with DB Connection
[2026-12-09 16:23:05,626],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/vtpie-input' for server 'default-server'
[2026-12-09 16:23:05,846],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'GestioneJobsForm' already exists in FormSet[language=en] - ignoring.
[2026-12-09 16:23:06,897],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SearchOrigTrxForm' already exists in FormSet[language=en] - ignoring.
[2026-12-09 16:23:06,898],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SaveCommitForm' already exists in FormSet[language=en] - ignoring.
[2026-12-09 16:23:06,946],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SearchOrigTrxForm' already exists in FormSet[language=de] - ignoring.
[2026-12-09 16:23:06,947],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SaveCommitForm' already exists in FormSet[language=de] - ignoring.
[2026-12-09 16:23:06,956],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29SearchOrigTrxForm' already exists in FormSet[language=de] - ignoring.
[2026-12-09 16:23:06,956],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29SaveCommitForm' already exists in FormSet[language=de] - ignoring.
[2026-12-09 16:23:07,006],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SearchOrigTrxForm' already exists in FormSet[language=it] - ignoring.
[2026-12-09 16:23:07,007],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SaveCommitForm' already exists in FormSet[language=it] - ignoring.
[2026-12-09 16:23:07,016],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29SearchOrigTrxForm' already exists in FormSet[language=it] - ignoring.
[2026-12-09 16:23:07,017],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29SaveCommitForm' already exists in FormSet[language=it] - ignoring.
[2026-12-09 16:23:07,018],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29Form' already exists in FormSet[language=it] - ignoring.
[2026-12-09 16:23:07,098],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/vtpiebanking' for server 'default-server'
[2026-12-09 16:23:08,293],   WARN,org.springframework.context.support.PostProcessorRegistrationDelegate$BeanPostProcessorChecker,user[], Bean 'jobRegistry' of type [org.springframework.batch.core.configuration.support.MapJobRegistry] is not eligible for getting processed by all BeanPostProcessors (for example: not eligible for auto-proxying). Is this bean getting eagerly injected/applied to a currently created BeanPostProcessor [org.springframework.batch.core.configuration.support.JobRegistryBeanPostProcessor#0]? Check the corresponding BeanPostProcessor declaration and its dependencies/advisors. If this bean does not have to be post-processed, declare it with ROLE_INFRASTRUCTURE.
[2026-12-09 16:23:12,326],   INFO,org.quartz.impl.StdSchedulerFactory,user[], Using default implementation for ThreadExecutor
[2026-12-09 16:23:12,354],   INFO,org.quartz.core.SchedulerSignalerImpl,user[], Initialized Scheduler Signaller of type: class org.quartz.core.SchedulerSignalerImpl
[2026-12-09 16:23:12,354],   INFO,org.quartz.core.QuartzScheduler,user[], Quartz Scheduler v2.5.1 created.
[2026-12-09 16:23:12,355],   INFO,org.quartz.plugins.xml.XMLSchedulingDataProcessorPlugin,user[], Registering Quartz Job Initialization Plug-in.
[2026-12-09 16:23:12,356],   INFO,org.quartz.plugins.management.ShutdownHookPlugin,user[], Registering Quartz shutdown hook.
[2026-12-09 16:23:12,357],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], Using db table-based data access locking (synchronization).
[2026-12-09 16:23:12,358],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], JobStoreTX initialized.
[2026-12-09 16:23:12,359],   INFO,org.quartz.core.QuartzScheduler,user[], Scheduler meta-data: Quartz Scheduler (v2.5.1) 'VtpieScheduler' with instanceId 'usgpetl6gst1796829792327'
  Scheduler class: 'org.quartz.core.QuartzScheduler' - running locally.
  NOT STARTED.
  Currently in standby mode.
  Number of jobs executed: 0
  Using thread pool 'org.quartz.simpl.SimpleThreadPool' - with 10 threads.
  Using job-store 'org.quartz.impl.jdbcjobstore.JobStoreTX' - which supports persistence. and is clustered.

[2026-12-09 16:23:12,359],   INFO,org.quartz.impl.StdSchedulerFactory,user[], Quartz scheduler 'VtpieScheduler' initialized from an externally provided properties instance.
[2026-12-09 16:23:12,359],   INFO,org.quartz.impl.StdSchedulerFactory,user[], Quartz scheduler version: 2.5.1
[2026-12-09 16:23:12,360],   INFO,org.quartz.core.QuartzScheduler,user[], JobFactory set to: org.springframework.scheduling.quartz.AdaptableJobFactory@78dbd33
[2026-12-09 16:23:12,387],   INFO,org.springframework.batch.core.repository.support.JobRepositoryFactoryBean,user[], No database type set, using meta data indicating: ORACLE
[2026-12-09 16:23:12,416],   INFO,org.springframework.batch.core.launch.support.TaskExecutorJobLauncher,user[], No TaskExecutor has been set, defaulting to synchronous executor.
[2026-12-09 16:23:12,607],   INFO,vtpieLogger,user[], Application started on bank : BE [BKAUATWWXXX] 
[2026-12-09 16:23:12,740],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_FILE - From 295826 to 295835
[2026-12-09 16:23:12,745],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_DISTINTE - From 9158562 to 9158571
[2026-12-09 16:23:12,749],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_DISPOSIZIONI - From 9037481179066 to 9037491179065
[2026-12-09 16:23:12,753],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_ORDINANTI - From 815216216 to 815246215
[2026-12-09 16:23:12,757],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_CONTROPARTI - From 2590348686 to 2590378685
[2026-12-09 16:23:12,760],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_PARTY_ID - From 836842775 to 836872774
[2026-12-09 16:23:12,763],  DEBUG,vtpieLogger,user[], Got Sequence SEQ_FILE_TECHNICAL_CODE - From 397303 to 397312
[2026-12-09 16:23:12,766],  DEBUG,vtpieLogger,user[], Got Sequence SEQ_BULK_TECHNICAL_CODE - From 1582551 to 1582600
[2026-12-09 16:23:12,770],  DEBUG,vtpieLogger,user[], Got Sequence SEQ_TRANSACTION_TECHNICAL_CODE - From 20116920 to 20117419
[2026-12-09 16:23:12,919],   INFO,vtpieLogger,user[], Init new cachableSvc
[2026-12-09 16:23:13,606],   INFO,vtpieLogger,user[], Unmarshalling succedeed from resource: file:/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./statusControllerRules.xml. Action created: 16
[2026-12-09 16:23:13,690],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.ResourceLockInfo [host=null, referenced=null]] in files
[2026-12-09 16:23:13,691],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.SharableLockInfo [host=null, shared=false, count=1]] in bulks
[2026-12-09 16:23:13,692],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.ResourceLockInfo [host=null, referenced=null]] in payments
[2026-12-09 16:23:13,692],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.ResourceLockInfo [host=null, referenced=null]] in rmsgs
[2026-12-09 16:23:13,692],  DEBUG,vtpieLogger.cache,user[], create new cache slot mandates
[2026-12-09 16:23:13,693],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.ResourceLockInfo [host=null, referenced=null]] in mandates
[2026-12-09 16:23:13,817],   INFO,org.springframework.ws.soap.saaj.SaajSoapMessageFactory,user[], Creating SAAJ 1.3 MessageFactory with SOAP 1.1 Protocol
[2026-12-09 16:23:15,042],   INFO,vtpieLogger,user[], Param DEFAULT_BADGE retrieved from DB, value: 99741
[2026-12-09 16:23:15,046],   INFO,vtpieLogger,user[], Param DEFAULT_BRANCH retrieved from DB, value: 9216
[2026-12-09 16:23:15,408],   INFO,org.springframework.scheduling.quartz.SchedulerFactoryBean,user[], Starting Quartz Scheduler now
[2026-12-09 16:23:15,442],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], ClusterManager: detected 1 failed or restarted instances.
[2026-12-09 16:23:15,442],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], ClusterManager: Scanning for instance "usgpetl6gst1796827396037"'s failed in-progress jobs.
[2026-12-09 16:23:15,450],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], ClusterManager: ......Freed 1 acquired trigger(s).
[2026-12-09 16:23:15,529],   INFO,org.quartz.xml.XMLSchedulingDataProcessor,user[], Parsing XML file: vtpieJobs.xml with systemId: vtpieJobs.xml
[2026-12-09 16:23:15,558],  ERROR,org.quartz.plugins.xml.XMLSchedulingDataProcessorPlugin,user[], Error scheduling jobs: Encountered 1 validation exceptions.: org.quartz.xml.ValidationException: Encountered 1 validation exceptions.
	at deployment.gpe-ear.ear//org.quartz.xml.XMLSchedulingDataProcessor.maybeThrowValidationException(XMLSchedulingDataProcessor.java:1229)
	at deployment.gpe-ear.ear//org.quartz.xml.XMLSchedulingDataProcessor.processFile(XMLSchedulingDataProcessor.java:464)
	at deployment.gpe-ear.ear//org.quartz.xml.XMLSchedulingDataProcessor.processFileAndScheduleJobs(XMLSchedulingDataProcessor.java:867)
	at deployment.gpe-ear.ear//org.quartz.plugins.xml.XMLSchedulingDataProcessorPlugin.processFile(XMLSchedulingDataProcessorPlugin.java:316)
	at deployment.gpe-ear.ear//org.quartz.plugins.xml.XMLSchedulingDataProcessorPlugin.start(XMLSchedulingDataProcessorPlugin.java:243)
	at deployment.gpe-ear.ear//org.quartz.plugins.SchedulerPluginWithUserTransactionSupport.start(SchedulerPluginWithUserTransactionSupport.java:145)
	at deployment.gpe-ear.ear//org.quartz.core.QuartzScheduler.startPlugins(QuartzScheduler.java:2342)
	at deployment.gpe-ear.ear//org.quartz.core.QuartzScheduler.start(QuartzScheduler.java:534)
	at deployment.gpe-ear.ear//org.quartz.impl.StdScheduler.start(StdScheduler.java:143)
	at deployment.gpe-ear.ear//org.springframework.scheduling.quartz.SchedulerFactoryBean.startScheduler(SchedulerFactoryBean.java:731)
	at deployment.gpe-ear.ear//org.springframework.scheduling.quartz.SchedulerFactoryBean.start(SchedulerFactoryBean.java:800)
	at deployment.gpe-ear.ear//org.springframework.context.support.DefaultLifecycleProcessor.doStart(DefaultLifecycleProcessor.java:405)
	at deployment.gpe-ear.ear//org.springframework.context.support.DefaultLifecycleProcessor.doStart(DefaultLifecycleProcessor.java:394)
	at deployment.gpe-ear.ear//org.springframework.context.support.DefaultLifecycleProcessor$LifecycleGroup.start(DefaultLifecycleProcessor.java:586)
	at java.base/java.lang.Iterable.forEach(Iterable.java:75)
	at deployment.gpe-ear.ear//org.springframework.context.support.DefaultLifecycleProcessor.startBeans(DefaultLifecycleProcessor.java:364)
	at deployment.gpe-ear.ear//org.springframework.context.support.DefaultLifecycleProcessor.onRefresh(DefaultLifecycleProcessor.java:310)
	at deployment.gpe-ear.ear//org.springframework.context.support.AbstractApplicationContext.finishRefresh(AbstractApplicationContext.java:1009)
	at deployment.gpe-ear.ear//org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:630)
	at deployment.gpe-ear.ear//org.springframework.context.support.ClassPathXmlApplicationContext.<init>(ClassPathXmlApplicationContext.java:144)
	at deployment.gpe-ear.ear//org.springframework.context.support.ClassPathXmlApplicationContext.<init>(ClassPathXmlApplicationContext.java:95)
	at deployment.gpe-ear.ear.commons.jar//it.vtfinance.vtpie.commons.spring.SpringBeanFactory.initSpringContext(SpringBeanFactory.java:167)
	at deployment.gpe-ear.ear.gpe-init.jar//it.vtfinance.vtpie.ejbs.startup.StartUpServiceBean.start(StartUpServiceBean.java:97)
	at java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:103)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at org.jboss.as.ee@8.1.1.GA-redhat-00051//org.jboss.as.ee.component.ManagedReferenceLifecycleMethodInterceptor.processInvocation(ManagedReferenceLifecycleMethodInterceptor.java:79)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext$Invocation.proceed(InterceptorContext.java:509)
	at org.jboss.as.weld.common@8.1.1.GA-redhat-00051//org.jboss.as.weld.interceptors.Jsr299BindingsInterceptor.delegateInterception(Jsr299BindingsInterceptor.java:62)
	at org.jboss.as.weld.common@8.1.1.GA-redhat-00051//org.jboss.as.weld.interceptors.Jsr299BindingsInterceptor.doLifecycleInterception(Jsr299BindingsInterceptor.java:109)
	at org.jboss.as.weld.common@8.1.1.GA-redhat-00051//org.jboss.as.weld.interceptors.Jsr299BindingsInterceptor.processInvocation(Jsr299BindingsInterceptor.java:95)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext$Invocation.proceed(InterceptorContext.java:509)
	at org.jboss.weld.core@5.1.6.Final-redhat-00001//org.jboss.weld.module.ejb.AbstractEJBRequestScopeActivationInterceptor.aroundInvoke(AbstractEJBRequestScopeActivationInterceptor.java:87)
	at org.jboss.as.weld.common@8.1.1.GA-redhat-00051//org.jboss.as.weld.ejb.EjbRequestScopeActivationInterceptor.processInvocation(EjbRequestScopeActivationInterceptor.java:72)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.as.weld@8.1.1.GA-redhat-00051//org.jboss.as.weld.injection.WeldInjectionInterceptor.processInvocation(WeldInjectionInterceptor.java:36)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.as.ee@8.1.1.GA-redhat-00051//org.jboss.as.ee.component.AroundConstructInterceptorFactory$1.processInvocation(AroundConstructInterceptorFactory.java:33)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.as.weld@8.1.1.GA-redhat-00051//org.jboss.as.weld.injection.WeldInterceptorInjectionInterceptor.processInvocation(WeldInterceptorInjectionInterceptor.java:39)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.as.weld@8.1.1.GA-redhat-00051//org.jboss.as.weld.interceptors.Jsr299BindingsCreateInterceptor.processInvocation(Jsr299BindingsCreateInterceptor.java:94)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.as.ee@8.1.1.GA-redhat-00051//org.jboss.as.ee.component.NamespaceContextInterceptor.processInvocation(NamespaceContextInterceptor.java:33)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.as.ejb3@8.1.1.GA-redhat-00051//org.jboss.as.ejb3.tx.CMTTxInterceptor.invokeInOurTx(CMTTxInterceptor.java:237)
	at org.jboss.as.ejb3@8.1.1.GA-redhat-00051//org.jboss.as.ejb3.tx.CMTTxInterceptor.requiresNew(CMTTxInterceptor.java:399)
	at org.jboss.as.ejb3@8.1.1.GA-redhat-00051//org.jboss.as.ejb3.tx.LifecycleCMTTxInterceptor.processInvocation(LifecycleCMTTxInterceptor.java:51)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.as.weld@8.1.1.GA-redhat-00051//org.jboss.as.weld.injection.WeldInjectionContextInterceptor.processInvocation(WeldInjectionContextInterceptor.java:26)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.as.ejb3@8.1.1.GA-redhat-00051//org.jboss.as.ejb3.component.interceptors.CurrentInvocationContextInterceptor.processInvocation(CurrentInvocationContextInterceptor.java:24)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.wildfly.concurrency@8.1.1.GA-redhat-00051//org.jboss.as.ee.concurrent.ConcurrentContextInterceptor.processInvocation(ConcurrentContextInterceptor.java:28)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.ContextClassLoaderInterceptor.processInvocation(ContextClassLoaderInterceptor.java:60)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.as.ejb3@8.1.1.GA-redhat-00051//org.jboss.as.ejb3.component.singleton.StartupCountDownInterceptor.processInvocation(StartupCountDownInterceptor.java:30)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.InterceptorContext.proceed(InterceptorContext.java:422)
	at org.jboss.invocation@2.0.1.Final-redhat-00001//org.jboss.invocation.ChainedInterceptor.processInvocation(ChainedInterceptor.java:53)
	at org.jboss.as.ee@8.1.1.GA-redhat-00051//org.jboss.as.ee.component.BasicComponent.constructComponentInstance(BasicComponent.java:151)
	at org.jboss.as.ee@8.1.1.GA-redhat-00051//org.jboss.as.ee.component.BasicComponent.constructComponentInstance(BasicComponent.java:124)
	at org.jboss.as.ee@8.1.1.GA-redhat-00051//org.jboss.as.ee.component.BasicComponent.createInstance(BasicComponent.java:71)
	at org.jboss.as.ejb3@8.1.1.GA-redhat-00051//org.jboss.as.ejb3.component.singleton.SingletonComponent.getComponentInstance(SingletonComponent.java:110)
	at org.jboss.as.ejb3@8.1.1.GA-redhat-00051//org.jboss.as.ejb3.component.singleton.SingletonComponent.start(SingletonComponent.java:124)
	at org.jboss.as.ee@8.1.1.GA-redhat-00051//org.jboss.as.ee.component.ComponentStartService$1.run(ComponentStartService.java:37)
	at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:572)
	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:317)
	at org.jboss.threads@2.5.0.redhat-00001//org.jboss.threads.ContextClassLoaderSavingRunnable.run(ContextClassLoaderSavingRunnable.java:35)
	at org.jboss.threads@2.5.0.redhat-00001//org.jboss.threads.EnhancedQueueExecutor.safeRun(EnhancedQueueExecutor.java:2024)
	at org.jboss.threads@2.5.0.redhat-00001//org.jboss.threads.EnhancedQueueExecutor$ThreadBody.doRunTask(EnhancedQueueExecutor.java:1520)
	at org.jboss.threads@2.5.0.redhat-00001//org.jboss.threads.EnhancedQueueExecutor$ThreadBody.run(EnhancedQueueExecutor.java:1411)
	at java.base/java.lang.Thread.run(Thread.java:1583)
	at org.jboss.threads@2.5.0.redhat-00001//org.jboss.threads.JBossThread.run(JBossThread.java:513)
Caused by: org.xml.sax.SAXParseException; systemId: file:///home/vtsjbojr/vtpieJobs.xml; lineNumber: 6; columnNumber: 16; cvc-elt.1.a: Cannot find the declaration of element 'quartz'.
	at java.xml/com.sun.org.apache.xerces.internal.util.ErrorHandlerWrapper.createSAXParseException(ErrorHandlerWrapper.java:204)
	at java.xml/com.sun.org.apache.xerces.internal.util.ErrorHandlerWrapper.error(ErrorHandlerWrapper.java:135)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLErrorReporter.reportError(XMLErrorReporter.java:396)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLErrorReporter.reportError(XMLErrorReporter.java:327)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLErrorReporter.reportError(XMLErrorReporter.java:284)
	at java.xml/com.sun.org.apache.xerces.internal.impl.xs.XMLSchemaValidator.handleStartElement(XMLSchemaValidator.java:2133)
	at java.xml/com.sun.org.apache.xerces.internal.impl.xs.XMLSchemaValidator.startElement(XMLSchemaValidator.java:830)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLNSDocumentScannerImpl.scanStartElement(XMLNSDocumentScannerImpl.java:376)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLNSDocumentScannerImpl$NSContentDriver.scanRootElementHook(XMLNSDocumentScannerImpl.java:615)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLDocumentFragmentScannerImpl$FragmentContentDriver.next(XMLDocumentFragmentScannerImpl.java:3079)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLDocumentScannerImpl$PrologDriver.next(XMLDocumentScannerImpl.java:836)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLDocumentScannerImpl.next(XMLDocumentScannerImpl.java:605)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLNSDocumentScannerImpl.next(XMLNSDocumentScannerImpl.java:114)
	at java.xml/com.sun.org.apache.xerces.internal.impl.XMLDocumentFragmentScannerImpl.scanDocument(XMLDocumentFragmentScannerImpl.java:542)
	at java.xml/com.sun.org.apache.xerces.internal.parsers.XML11Configuration.parse(XML11Configuration.java:889)
	at java.xml/com.sun.org.apache.xerces.internal.parsers.XML11Configuration.parse(XML11Configuration.java:825)
	at java.xml/com.sun.org.apache.xerces.internal.parsers.XMLParser.parse(XMLParser.java:141)
	at java.xml/com.sun.org.apache.xerces.internal.parsers.DOMParser.parse(DOMParser.java:247)
	at java.xml/com.sun.org.apache.xerces.internal.jaxp.DocumentBuilderImpl.parse(DocumentBuilderImpl.java:342)
	at deployment.gpe-ear.ear//org.quartz.xml.XMLSchedulingDataProcessor.process(XMLSchedulingDataProcessor.java:499)
	at deployment.gpe-ear.ear//org.quartz.xml.XMLSchedulingDataProcessor.processFile(XMLSchedulingDataProcessor.java:462)
	... 73 more

[2026-12-09 16:23:15,560],   INFO,org.quartz.core.QuartzScheduler,user[], Scheduler VtpieScheduler_$_usgpetl6gst1796829792327 started.
[2026-12-09 16:23:15,574],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'AccountInfoAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.AccountInfoAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/AccountInfoAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.BEAccountInfoAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,627],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], Handling 3 trigger(s) that missed their scheduled fire-time.
[2026-12-09 16:23:15,729],   INFO,vtpieLogger,user[], Adapters bean AccountInfoAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.BEAccountInfoAdapter
[2026-12-09 16:23:15,730],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'AccountDataServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.AccountDataServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/AccountDataServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.account.BEAccountDataServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,731],   INFO,vtpieLogger,user[], Adapters bean AccountDataServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.account.BEAccountDataServiceAdapter
[2026-12-09 16:23:15,731],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'CustomerDataServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.CustomerDataServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/CustomerDataServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.customer.BECustomerDataService; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,732],   INFO,vtpieLogger,user[], Adapters bean CustomerDataServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.customer.BECustomerDataService
[2026-12-09 16:23:15,732],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'CreditorDataServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.CreditorDataServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/CreditorDataServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.creditor.BECreditorDataServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,733],   INFO,vtpieLogger,user[], Adapters bean CreditorDataServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.creditor.BECreditorDataServiceAdapter
[2026-12-09 16:23:15,733],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'CustomerInfoAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.CustomerInfoAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/CustomerInfoAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.customerInfo.BECustomerInfoAdapterJDBC; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,733],   INFO,vtpieLogger,user[], Adapters bean CustomerInfoAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.customerInfo.BECustomerInfoAdapterJDBC
[2026-12-09 16:23:15,733],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'MandateManagementFeeServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.MandateManagementFeeServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/MandateManagementFeeServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.fee.BEMandateManagementFeeServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,734],   INFO,vtpieLogger,user[], Adapters bean MandateManagementFeeServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.fee.BEMandateManagementFeeServiceAdapter
[2026-12-09 16:23:15,734],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'BookingServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.BookingServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/BookingServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.booking.BEBookingServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,735],   INFO,vtpieLogger,user[], Adapters bean BookingServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.booking.BEBookingServiceAdapter
[2026-12-09 16:23:15,735],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'AcquisizioneTrnAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.AcquisizioneTrnAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/AcquisizioneTrnAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.BEAcquisizioneTrnAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,743],   INFO,vtpieLogger,user[], Adapters bean AcquisizioneTrnAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.BEAcquisizioneTrnAdapter
[2026-12-09 16:23:15,744],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'DebtorProfilingConditionsServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.DebtorProfilingConditionsServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/DebtorProfilingConditionsServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.conditions.BEDebtorProfilingConditionsServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,744],   INFO,vtpieLogger,user[], Adapters bean DebtorProfilingConditionsServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.conditions.BEDebtorProfilingConditionsServiceAdapter
[2026-12-09 16:23:15,745],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'EmbargoFeedbackAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.EmbargoFeedbackAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/EmbargoFeedbackAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.BEEmbargoFeedbackLocalAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,745],   INFO,vtpieLogger,user[], Adapters bean EmbargoFeedbackAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.BEEmbargoFeedbackLocalAdapter
[2026-12-09 16:23:15,745],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'ServerInfoAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.network.ServerInfoAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/network/ServerInfoAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.network.BEWASServerInfoAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,781],   INFO,vtpieLogger,user[], Adapters bean ServerInfoAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.network.BEWASServerInfoAdapter
[2026-12-09 16:23:15,782],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'InterestRateAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.InterestRateAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/InterestRateAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.BEInterestRateAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,790],   INFO,vtpieLogger,user[], Adapters bean InterestRateAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.BEInterestRateAdapter
[2026-12-09 16:23:15,791],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'CreditorProfilingConditionServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.CreditorProfilingConditionServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/CreditorProfilingConditionServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.conditions.BECreditorProfilingConditionServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,791],   INFO,vtpieLogger,user[], Adapters bean CreditorProfilingConditionServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.conditions.BECreditorProfilingConditionServiceAdapter
[2026-12-09 16:23:15,792],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'StandardConventionRule' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.rules.vtpie.StandardConventionRuleImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/rules/vtpie/StandardConventionRuleImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.rules.be.BEStandardConventionRule; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,792],   INFO,vtpieLogger,user[], Adapters bean StandardConventionRule configured successfully with class:it.vtfinance.vtpie.rules.be.BEStandardConventionRule
[2026-12-09 16:23:15,792],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'AccountMasterDataAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.AccountMasterDataAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/AccountMasterDataAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.accountMasterData.BEAccountMasterDataJDBCExt; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,793],   INFO,vtpieLogger,user[], Adapters bean AccountMasterDataAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.accountMasterData.BEAccountMasterDataJDBCExt
[2026-12-09 16:23:15,793],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'SwifnetSenderAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.be.swiftNet.sender.BESwiftNetSender; scope=; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in class path resource [it/vtfinance/vtpie/adapters/be/resources/spring-jms.xml]] with [Root bean: class=it.vtfinance.vtpie.adapters.vtpie.SwiftnetSenderImpl; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,793],   INFO,vtpieLogger,user[], Adapters bean SwifnetSenderAdapter configured successfully with class:it.vtfinance.vtpie.adapters.vtpie.SwiftnetSenderImpl
[2026-12-09 16:23:15,794],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'ProfilingAccountCreditorAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.be.profilingAccountCreditor.BEProfilingAccountCreditorAdapter; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersBE.jar/it/vtfinance/vtpie/adapters/be/profilingAccountCreditor/BEProfilingAccountCreditorAdapter.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.profilingAccountCreditor.BEProfilingAccountCreditorAdapterJDBC; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,794],   INFO,vtpieLogger,user[], Adapters bean ProfilingAccountCreditorAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.profilingAccountCreditor.BEProfilingAccountCreditorAdapterJDBC
[2026-12-09 16:23:15,794],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'FinancingAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.FinancingAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/FinancingAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.financingAdapter.BEFinancingAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,795],   INFO,vtpieLogger,user[], Adapters bean FinancingAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.financingAdapter.BEFinancingAdapter
[2026-12-09 16:23:15,795],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'ProfilingAccountDebtorAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.be.profilingAccountDebtor.BEProfilingAccountDebtorAdapter; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersBE.jar/it/vtfinance/vtpie/adapters/be/profilingAccountDebtor/BEProfilingAccountDebtorAdapter.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.profilingAccountDebtor.BEProfilingAccountDebtorAdapterGPX; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,795],   INFO,vtpieLogger,user[], Adapters bean ProfilingAccountDebtorAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.profilingAccountDebtor.BEProfilingAccountDebtorAdapterGPX
[2026-12-09 16:23:15,795],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'ProfilingCustomerAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.be.profilingCustomer.BEProfilingCustomerAdapter; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersBE.jar/it/vtfinance/vtpie/adapters/be/profilingCustomer/BEProfilingCustomerAdapter.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.profilingCustomer.BEProfilingCustomerAdapterGPX; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 16:23:15,796],   INFO,vtpieLogger,user[], Adapters bean ProfilingCustomerAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.profilingCustomer.BEProfilingCustomerAdapterGPX
[2026-12-09 16:23:15,796],   INFO,vtpieLogger,user[], Adapters bean SironEmbargoAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.embargo.adapter.BEEmbargoSironAdapter
[2026-12-09 16:23:15,796],  DEBUG,vtpieLogger,user[], Reloading job 'RetryXmlFileGeneratorJob'...
[2026-12-09 16:23:15,800],   WARN,vtpieLogger,user[], Job 'RetryXmlFileGeneratorJob' is already configured.
[2026-12-09 16:23:15,801],  DEBUG,vtpieLogger,user[], Reloading job 'YearlyFeesGeneratorJob'...
[2026-12-09 16:23:15,802],   WARN,vtpieLogger,user[], Job 'YearlyFeesGeneratorJob' is already configured.
[2026-12-09 16:23:15,803],  DEBUG,vtpieLogger,user[], Reloading job 'sepaReachabilityAcquisitionJob'...
[2026-12-09 16:23:15,803],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_003_001_01_ISO'...
[2026-12-09 16:23:15,803],  DEBUG,vtpieLogger,user[], Reloading job 'bookingUpdaterJob'...
[2026-12-09 16:23:15,803],  DEBUG,vtpieLogger,user[], Reloading job 'GpxWeeklyReportFileTransferJob'...
[2026-12-09 16:23:15,804],   WARN,vtpieLogger,user[], Job 'GpxWeeklyReportFileTransferJob' is already configured.
[2026-12-09 16:23:15,804],  DEBUG,vtpieLogger,user[], Reloading job 'TaifPassiveRmsgSideFileJob'...
[2026-12-09 16:23:15,805],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_006_001_01_ISO'...
[2026-12-09 16:23:15,805],  DEBUG,vtpieLogger,user[], Reloading job 'AOSLatePresentationFeeGeneratorJob'...
[2026-12-09 16:23:15,805],  DEBUG,vtpieLogger,user[], Reloading job 'FailedTrxBulkNotificationJob'...
[2026-12-09 16:23:15,805],  DEBUG,vtpieLogger,user[], Reloading job 'EoniaJob'...
[2026-12-09 16:23:15,808],   WARN,vtpieLogger,user[], Job 'EoniaJob' is already configured.
[2026-12-09 16:23:15,808],  DEBUG,vtpieLogger,user[], Reloading job 'TaifValidationRmsgSideFileJob'...
[2026-12-09 16:23:15,808],  DEBUG,vtpieLogger,user[], Reloading job 'FileOutputB2BBatchJob'...
[2026-12-09 16:23:15,808],  DEBUG,vtpieLogger,user[], Reloading job 'IpceeFileGeneratorJob'...
[2026-12-09 16:23:15,812],  DEBUG,adapterLogger,user[], Default parameter LOAD: N Y
[2026-12-09 16:23:15,833],   WARN,vtpieLogger,user[], Job 'IpceeFileGeneratorJob' is already configured.
[2026-12-09 16:23:15,833],  DEBUG,vtpieLogger,user[], Reloading job 'BranchEmailFileAcquisitionJob'...
[2026-12-09 16:23:15,833],  DEBUG,vtpieLogger,user[], Reloading job 'settlementAccountingResponseTaifJob'...
[2026-12-09 16:23:15,833],  DEBUG,vtpieLogger,user[], Reloading job 'SDD_ExceptionHandlingForcedActionSpringJob'...
[2026-12-09 16:23:15,837],   WARN,vtpieLogger,user[], Job 'SDD_ExceptionHandlingForcedActionSpringJob' is already configured.
[2026-12-09 16:23:15,837],  DEBUG,vtpieLogger,user[], Reloading job 'InternalTransactionProcessorJob'...
[2026-12-09 16:23:15,837],  DEBUG,vtpieLogger,user[], Reloading job 'FailedWorkflowProcessorSpringJob'...
[2026-12-09 16:23:15,837],  DEBUG,vtpieLogger,user[], Reloading job 'BulkProcessCloseJob'...
[2026-12-09 16:23:15,840],   WARN,vtpieLogger,user[], Job 'BulkProcessCloseJob' is already configured.
[2026-12-09 16:23:15,840],  DEBUG,vtpieLogger,user[], Reloading job 'valGenJob'...
[2026-12-09 16:23:15,850],   WARN,vtpieLogger,user[], Job 'valGenJob' is already configured.
[2026-12-09 16:23:15,851],  DEBUG,vtpieLogger,user[], Reloading job 'RetryUnprocessedFilesJob'...
[2026-12-09 16:23:15,851],  DEBUG,vtpieLogger,user[], Reloading job 'DailyDirectDebitMovJob'...
[2026-12-09 16:23:15,852],   WARN,vtpieLogger,user[], Job 'DailyDirectDebitMovJob' is already configured.
[2026-12-09 16:23:15,852],  DEBUG,vtpieLogger,user[], Reloading job 'TablesCleanerJob'...
[2026-12-09 16:23:15,852],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_004_001_01_ISO'...
[2026-12-09 16:23:15,853],  DEBUG,vtpieLogger,user[], Reloading job 'AccompanyLetterBilateralBanksJob'...
[2026-12-09 16:23:15,853],  DEBUG,vtpieLogger,user[], Reloading job 'fileCleanerJob'...
[2026-12-09 16:23:15,853],  DEBUG,vtpieLogger,user[], Reloading job 'FileOutputCOREBatchJob'...
[2026-12-09 16:23:15,853],  DEBUG,vtpieLogger,user[], Reloading job 'returnFeeMonitoringNotificationSpringJob'...
[2026-12-09 16:23:15,853],  DEBUG,vtpieLogger,user[], Reloading job 'TaifFileOutputJob'...
[2026-12-09 16:23:15,853],  DEBUG,vtpieLogger,user[], Reloading job 'EstrJob'...
[2026-12-09 16:23:15,854],   WARN,vtpieLogger,user[], Job 'EstrJob' is already configured.
[2026-12-09 16:23:15,854],  DEBUG,vtpieLogger,user[], Reloading job 'ApcExportFileJob'...
[2026-12-09 16:23:15,854],  DEBUG,vtpieLogger,user[], Reloading job 'TaifFileGeneratorJob'...
[2026-12-09 16:23:15,855],  DEBUG,vtpieLogger,user[], Reloading job 'BulkRejectedFileGeneratorJob'...
[2026-12-09 16:23:15,855],  DEBUG,vtpieLogger,user[], Reloading job 'EventiAEAJob'...
[2026-12-09 16:23:15,856],   WARN,vtpieLogger,user[], Job 'EventiAEAJob' is already configured.
[2026-12-09 16:23:15,856],  DEBUG,vtpieLogger,user[], Reloading job 'DIRMAGenerationJob'...
[2026-12-09 16:23:15,857],   WARN,vtpieLogger,user[], Job 'DIRMAGenerationJob' is already configured.
[2026-12-09 16:23:15,858],  DEBUG,vtpieLogger,user[], Reloading job 'csaTransactionAggregatorJob'...
[2026-12-09 16:23:15,858],  DEBUG,vtpieLogger,user[], Reloading job 'CMTValidationMessagesJob'...
[2026-12-09 16:23:15,858],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PAIN_002_01_03_003_APC'...
[2026-12-09 16:23:15,858],  DEBUG,vtpieLogger,user[], Reloading job 'AOSTooLateDueDateFeeGeneratorJob'...
[2026-12-09 16:23:15,858],  DEBUG,vtpieLogger,user[], Reloading job 'ScadenziarioOpenerSpringJob'...
[2026-12-09 16:23:15,858],  DEBUG,vtpieLogger,user[], Reloading job 'VtpieTechQueriesJob'...
[2026-12-09 16:23:15,858],  DEBUG,vtpieLogger,user[], Reloading job 'goRmessageGeneratorSpringJob'...
[2026-12-09 16:23:15,871],  DEBUG,vtpieLogger,user[], Reloading job 'TaifActiveRmsgSideFileJob'...
[2026-12-09 16:23:15,871],  DEBUG,vtpieLogger,user[], Reloading job 'TaifActivePain002SideFileJob'...
[2026-12-09 16:23:15,871],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_007_001_01_ISO'...
[2026-12-09 16:23:15,871],  DEBUG,vtpieLogger,user[], Reloading job 'CSAValidationBulkEMailJob'...
[2026-12-09 16:23:15,871],  DEBUG,vtpieLogger,user[], Reloading job 'PartitioningAndStatisticsJob'...
[2026-12-09 16:23:15,871],  DEBUG,vtpieLogger,user[], Reloading job 'RmessageWaitingSpringJob'...
[2026-12-09 16:23:15,873],   WARN,vtpieLogger,user[], Job 'RmessageWaitingSpringJob' is already configured.
[2026-12-09 16:23:15,874],  DEBUG,vtpieLogger,user[], Reloading job 'EbaTrxTimeExpiredJob'...
[2026-12-09 16:23:15,874],  DEBUG,vtpieLogger,user[], Reloading job 'TaifDebtorSideFileJob'...
[2026-12-09 16:23:15,875],   WARN,vtpieLogger,user[], Job 'TaifDebtorSideFileJob' is already configured.
[2026-12-09 16:23:15,875],  DEBUG,vtpieLogger,user[], Reloading job 'StatisticsDailyJob'...
[2026-12-09 16:23:15,875],  DEBUG,vtpieLogger,user[], Reloading job 'YearlyFeeDetailsCheckerJob'...
[2026-12-09 16:23:15,877],   WARN,vtpieLogger,user[], Job 'YearlyFeeDetailsCheckerJob' is already configured.
[2026-12-09 16:23:15,877],  DEBUG,vtpieLogger,user[], Reloading job 'RecoverBulksInErrorSpringJob'...
[2026-12-09 16:23:15,877],  DEBUG,vtpieLogger,user[], Reloading job 'acquisitionIkpJob'...
[2026-12-09 16:23:15,877],  DEBUG,vtpieLogger,user[], Reloading job 'FileOutputCOR1BatchJob'...
[2026-12-09 16:23:15,877],  DEBUG,vtpieLogger,user[], Reloading job 'BookingResponseSpringJob'...
[2026-12-09 16:23:15,878],   WARN,vtpieLogger,user[], Job 'BookingResponseSpringJob' is already configured.
[2026-12-09 16:23:15,878],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_002_001_02_ISO'...
[2026-12-09 16:23:15,879],  DEBUG,vtpieLogger,user[], Reloading job 'ValidationMessagesSpringJob'...
[2026-12-09 16:23:15,880],   WARN,vtpieLogger,user[], Job 'ValidationMessagesSpringJob' is already configured.
[2026-12-09 16:23:15,880],  DEBUG,vtpieLogger,user[], Reloading job 'SuspendedTransactionNotificationSpringJob'...
[2026-12-09 16:23:15,880],  DEBUG,vtpieLogger,user[], Reloading job 'FileSystemScanner'...
[2026-12-09 16:23:15,880],  DEBUG,vtpieLogger,user[], Reloading job 'ABChannelScanner'...
[2026-12-09 16:23:15,880],  DEBUG,vtpieLogger,user[], Reloading job 'SddOutputSpringJob'...
[2026-12-09 16:23:15,883],   WARN,vtpieLogger,user[], Job 'SddOutputSpringJob' is already configured.
[2026-12-09 16:23:15,883],  DEBUG,vtpieLogger,user[], Reloading job 'EmbargoResponseSpringJob'...
[2026-12-09 16:23:15,884],   WARN,vtpieLogger,user[], Job 'EmbargoResponseSpringJob' is already configured.
[2026-12-09 16:23:15,884],  DEBUG,vtpieLogger,user[], Reloading job 'ContingencyPacs2ToCSIJob'...
[2026-12-09 16:23:15,886],   WARN,vtpieLogger,user[], Job 'ContingencyPacs2ToCSIJob' is already configured.
[2026-12-09 16:23:15,886],  DEBUG,vtpieLogger,user[], Reloading job 'FlatFileGeneratorJob'...
[2026-12-09 16:23:15,887],   WARN,vtpieLogger,user[], Job 'FlatFileGeneratorJob' is already configured.
[2026-12-09 16:23:15,887],  DEBUG,vtpieLogger,user[], Reloading job 'jobExecutionMonitorSpringJob'...
[2026-12-09 16:23:15,887],  DEBUG,vtpieLogger,user[], Reloading job 'RecoverCredClearingPaymentInErrorSpringJob'...
[2026-12-09 16:23:15,887],  DEBUG,vtpieLogger,user[], Reloading job 'CalculateSTPMonitoringJob'...
[2026-12-09 16:23:15,888],  DEBUG,vtpieLogger,user[], Reloading job 'sepaReachabilityFileDeployerJob'...
[2026-12-09 16:23:15,888],  DEBUG,vtpieLogger,user[], Reloading job 'acquisizioneBicPlusIbanJob'...
[2026-12-09 16:23:15,888],  DEBUG,vtpieLogger,user[], Reloading job 'UpdatePain002Job'...
[2026-12-09 16:23:15,888],  DEBUG,vtpieLogger,user[], Reloading job 'FileOutputBatchJob'...
[2026-12-09 16:23:15,888],  DEBUG,vtpieLogger,user[], Reloading job 'TaifCreditorSideFileJob'...
[2026-12-09 16:23:15,889],   WARN,vtpieLogger,user[], Job 'TaifCreditorSideFileJob' is already configured.
[2026-12-09 16:23:15,889],   INFO,vtpieLogger,user[], GPE START UP >> Spring context initialized
[2026-12-09 16:23:15,889],   INFO,vtpieLogger,user[], GPE START UP >> Check Parameter START_GPE_JBOSS
[2026-12-09 16:23:15,893],   INFO,vtpieLogger,user[], Param START_GPE_JBOSS retrieved from DB, value: Y
[2026-12-09 16:23:15,894],  DEBUG,vtpieLogger,user[], VTPConfig >> loading all property files.
[2026-12-09 16:23:15,899],   INFO,vtpieLogger,user[], GPE START UP >> Property files initialized.
[2026-12-09 16:23:15,899],   INFO,vtpieLogger,user[], GPE START UP >> Loading character conversion table.
[2026-12-09 16:23:20,068],   INFO,vtpieLogger,user[], GPE START UP >> File System initialized.
[2026-12-09 16:23:20,068],   INFO,vtpieLogger,user[], GPE START UP >> Check on pending jobExecution
[2026-12-09 16:23:22,024],  DEBUG,vtpieLogger,user[], Starting job EmbargoResponse, GroupName VtpieGroup, Job Name <EmbargoResponseSpringJob>, Spring-batch = true
[2026-12-09 16:23:22,310],   INFO,vtpieBatchLogger,user[], Starting spring batch FlowJob: [name=EmbargoResponseSpringJob]
[2026-12-09 16:23:22,407],  ERROR,vtpieLogger,user[], GPE START UP >> Error in check for job execution pending: Failed to deserialize object
[2026-12-09 16:23:22,407],  DEBUG,vtpieLogger,user[], GPE START UP >> Loading listeners
[2026-12-09 16:23:22,413],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener ABContainer is active.
[2026-12-09 16:23:22,413],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileNotificationContainer is active.
[2026-12-09 16:23:22,413],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileOutputContainer is active.
[2026-12-09 16:23:22,413],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileSystemContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOBulkContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOFileStandardContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOFileUrgentiContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GONotificaEventiContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOPaymentContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOStandardContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOStoricoCanaliContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOUrgentiContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GoRmessageGeneratorContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener MessageFromEbaContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener MessageToEbaContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener MessaggiOutputContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener NotificationManagerContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener PmgContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener TaifTaskContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerBG is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerCZ is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerE2 is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerHU is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerLT is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerRO is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerSI is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerSK is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerV2 is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironB2bInBlockContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironB2bInReleaseContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironB2bOutBlockContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironB2bOutReleaseContainer is active.
[2026-12-09 16:23:22,414],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironCoreInBlockContainer is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironCoreInReleaseContainer is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironCoreOutBlockContainer is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironCoreOutReleaseContainer is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironLateOutBlockContainer is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironLateOutReleaseContainer is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileOutputContainerAPC is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileOutputContainerGPY is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileOutputContainerIPCEE is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener SwiftNetContainer is active.
[2026-12-09 16:23:22,415],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GONotificaAzioniContainer is active.
[2026-12-09 16:23:22,418],   WARN,vtpieLogger,user[], ABContainer Started
[2026-12-09 16:23:22,419],   WARN,vtpieLogger,user[], FileNotificationContainer Started
[2026-12-09 16:23:22,424],   WARN,vtpieLogger,user[], FileOutputContainer Started
[2026-12-09 16:23:22,425],   WARN,vtpieLogger,user[], FileSystemContainer Started
[2026-12-09 16:23:22,426],   WARN,vtpieLogger,user[], GOBulkContainer Started
[2026-12-09 16:23:22,426],   WARN,vtpieLogger,user[], GOFileStandardContainer Started
[2026-12-09 16:23:22,426],   WARN,vtpieLogger,user[], GOFileUrgentiContainer Started
[2026-12-09 16:23:22,426],   WARN,vtpieLogger,user[], GONotificaEventiContainer Started
[2026-12-09 16:23:22,448],   WARN,vtpieLogger,user[], GOPaymentContainer Started
[2026-12-09 16:23:22,451],   WARN,vtpieLogger,user[], GOStandardContainer Started
[2026-12-09 16:23:22,451],   WARN,vtpieLogger,user[], GOStoricoCanaliContainer Started
[2026-12-09 16:23:22,455],   WARN,vtpieLogger,user[], GOUrgentiContainer Started
[2026-12-09 16:23:22,460],   WARN,vtpieLogger,user[], GoRmessageGeneratorContainer Started
[2026-12-09 16:23:22,460],   WARN,vtpieLogger,user[], MessageFromEbaContainer Started
[2026-12-09 16:23:22,463],   WARN,vtpieLogger,user[], MessageToEbaContainer Started
[2026-12-09 16:23:22,463],   WARN,vtpieLogger,user[], MessaggiOutputContainer Started
[2026-12-09 16:23:22,464],   WARN,vtpieLogger,user[], NotificationManagerContainer Started
[2026-12-09 16:23:22,465],   WARN,vtpieLogger,user[], PmgContainer Started
[2026-12-09 16:23:22,465],   WARN,vtpieLogger,user[], TaifTaskContainer Started
[2026-12-09 16:23:22,470],   WARN,vtpieLogger,user[], BEIpceeContainerBG Started
[2026-12-09 16:23:22,475],   WARN,vtpieLogger,user[], BEIpceeContainerCZ Started
[2026-12-09 16:23:22,479],   WARN,vtpieLogger,user[], BEIpceeContainerE2 Started
[2026-12-09 16:23:22,484],   WARN,vtpieLogger,user[], BEIpceeContainerHU Started
[2026-12-09 16:23:22,491],   WARN,vtpieLogger,user[], BEIpceeContainerLT Started
[2026-12-09 16:23:22,495],   WARN,vtpieLogger,user[], BEIpceeContainerRO Started
[2026-12-09 16:23:22,500],   WARN,vtpieLogger,user[], BEIpceeContainerSI Started
[2026-12-09 16:23:22,504],   WARN,vtpieLogger,user[], BEIpceeContainerSK Started
[2026-12-09 16:23:22,521],   WARN,vtpieLogger,user[], BEIpceeContainerV2 Started
[2026-12-09 16:23:22,524],   WARN,vtpieLogger,user[], EmbargoContainer Started
[2026-12-09 16:23:22,526],   WARN,vtpieLogger,user[], EmbargoSironB2bInBlockContainer Started
[2026-12-09 16:23:22,529],   WARN,vtpieLogger,user[], EmbargoSironB2bInReleaseContainer Started
[2026-12-09 16:23:22,529],   WARN,vtpieLogger,user[], EmbargoSironB2bOutBlockContainer Started
[2026-12-09 16:23:22,530],   WARN,vtpieLogger,user[], EmbargoSironB2bOutReleaseContainer Started
[2026-12-09 16:23:22,531],   WARN,vtpieLogger,user[], EmbargoSironCoreInBlockContainer Started
[2026-12-09 16:23:22,531],   WARN,vtpieLogger,user[], EmbargoSironCoreInReleaseContainer Started
[2026-12-09 16:23:22,531],   WARN,vtpieLogger,user[], EmbargoSironCoreOutBlockContainer Started
[2026-12-09 16:23:22,532],   WARN,vtpieLogger,user[], EmbargoSironCoreOutReleaseContainer Started
[2026-12-09 16:23:22,533],   WARN,vtpieLogger,user[], EmbargoSironLateOutBlockContainer Started
[2026-12-09 16:23:22,534],   WARN,vtpieLogger,user[], EmbargoSironLateOutReleaseContainer Started
[2026-12-09 16:23:22,539],   WARN,vtpieLogger,user[], FileOutputContainerAPC Started
[2026-12-09 16:23:22,544],   WARN,vtpieLogger,user[], FileOutputContainerGPY Started
[2026-12-09 16:23:22,548],   WARN,vtpieLogger,user[], FileOutputContainerIPCEE Started
[2026-12-09 16:23:22,560],   WARN,vtpieLogger,user[], SwiftNetContainer Started
[2026-12-09 16:23:22,608],   WARN,vtpieLogger,user[], GONotificaAzioniContainer Started
[2026-12-09 16:23:22,609],   INFO,vtpieLogger,user[], GPE START UP >> Listeners loaded
[2026-12-09 16:23:22,609],   INFO,vtpieLogger,user[], GPE START UP >> Node Info initialization.
[2026-12-09 16:23:22,609],   INFO,vtpieLogger,user[], GPE START UP >> Node Info usgpetl6gst
[2026-12-09 16:23:22,613],   INFO,vtpieLogger.cache,user[], Lookup for session in session :  MISS
[2026-12-09 16:23:22,613],   INFO,vtpieLogger,user[], GPE START UP >> Trying to create new cluster session...
[2026-12-09 16:23:22,616],   INFO,org.springframework.batch.core.launch.support.TaskExecutorJobLauncher,user[], Job: [FlowJob: [name=EmbargoResponseSpringJob]] launched with the following parameters: [{'jobName':'{value=EmbargoResponseSpringJob, type=class java.lang.String, identifying=true}','currTime':'{value=1796829802025, type=class java.lang.Long, identifying=true}'}]
[2026-12-09 16:23:22,627],   INFO,vtpieLogger,user[], SessionManager >> Created new Session [Id: 5a988690-a254-45b1-b116-c5cc971278d6]
[2026-12-09 16:23:22,627],   INFO,vtpieLogger.cache,user[], Stored new element session [it.vtfinance.vtpie.commons.dto.Session@4f774e10] in session
[2026-12-09 16:23:22,628],   INFO,vtpieLogger,user[], GPE START UP >> Black Bic loading.
[2026-12-09 16:23:23,111],   INFO,org.springframework.batch.core.job.SimpleStepHandler,user[], Executing step: [EmbargoResponseStep]
[2026-12-09 16:23:23,135],  DEBUG,vtpieLogger,user[], Path normalization: from [/mnt/data/jbossapps/vtsgpej01/log/batch/] to [/mnt/data/jbossapps/vtsgpej01/log/batch/]
[2026-12-09 16:23:23,135],  DEBUG,vtpieLogger,user[], EmbargoResponseJob START
[2026-12-09 16:23:23,135],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob START
[2026-12-09 16:23:23,143],  DEBUG,performanceLogger,user[], ; 1796829803143 ; START ; FILL_INTERNAL_BUFFER ;
[2026-12-09 16:23:23,143],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - nextBlock START - blockSize=10
[2026-12-09 16:23:23,143],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - nextBlock START - blockSize=10
[2026-12-09 16:23:23,143],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - open cursor on database
[2026-12-09 16:23:23,143],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - open cursor on database
[2026-12-09 16:23:23,144],  DEBUG,vtpieLogger,user[], Gets Embargo Return, Open Cursor
[2026-12-09 16:23:23,152],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - open cursor on database
[2026-12-09 16:23:23,152],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - open cursor on database
[2026-12-09 16:23:23,152],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - no more rows on database to process
[2026-12-09 16:23:23,152],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - no more rows on database to process
[2026-12-09 16:23:23,152],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - nextBlock END - workers.size=0
[2026-12-09 16:23:23,152],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - nextBlock END - workers.size=0
[2026-12-09 16:23:23,153],   INFO,vtpieLogger,user[], No more workers to retrieve. IsSupplierEmpty true
[2026-12-09 16:23:23,153],  DEBUG,performanceLogger,user[], ; 1796829803153 ; END ; FILL_INTERNAL_BUFFER ;
[2026-12-09 16:23:23,153],   INFO,vtpieLogger,user[], There are no works to schedule. End.
[2026-12-09 16:23:23,153],  DEBUG,vtpieLogger,user[], Batch Executor : Ok
[2026-12-09 16:23:23,154],  DEBUG,vtpieBatchLogger,user[], Batch Executor : Ok
[2026-12-09 16:23:23,154],  DEBUG,vtpieLogger,user[], EmbargoResponseJob END
[2026-12-09 16:23:23,154],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob END
[2026-12-09 16:23:23,161],   INFO,org.springframework.batch.core.step.AbstractStep,user[], Step: [EmbargoResponseStep] executed in 48ms
[2026-12-09 16:23:23,189],   INFO,org.springframework.batch.core.launch.support.TaskExecutorJobLauncher,user[], Job: [FlowJob: [name=EmbargoResponseSpringJob]] completed with the following parameters: [{'jobName':'{value=EmbargoResponseSpringJob, type=class java.lang.String, identifying=true}','currTime':'{value=1796829802025, type=class java.lang.Long, identifying=true}'}] and the following status: [COMPLETED] in 510ms
[2026-12-09 16:23:23,189],   INFO,vtpieLogger,user[], >> GPE START UP Application process ended.
[2026-12-09 16:23:23,286],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "gpeservices.ear" (runtime-name : "gpeservices.ear")
[2026-12-09 16:23:23,286],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "workmanager-ra.rar" (runtime-name : "workmanager-ra.rar")
[2026-12-09 16:23:23,286],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "wmq.jakarta.jmsra.rar" (runtime-name : "wmq.jakarta.jmsra.rar")
[2026-12-09 16:23:23,286],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "gpe-ear.ear" (runtime-name : "gpe-ear.ear")
[2026-12-09 16:23:23,286],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "XA-GPY.ear" (runtime-name : "XA-GPY.ear")
[2026-12-09 16:23:23,369],   INFO,org.jboss.as.server,user[], WFLYSRV0212: Resuming server
[2026-12-09 16:23:23,376],   INFO,org.jboss.as,user[], WFLYSRV0060: Http management interface listening on http://127.0.0.1:14364/management
[2026-12-09 16:23:23,376],   INFO,org.jboss.as,user[], WFLYSRV0051: Admin console listening on http://127.0.0.1:14364
[2026-12-09 16:23:23,403],   INFO,org.jboss.as,user[], WFLYSRV0025: JBoss EAP 8.1 Update 9.0 (WildFly Core 27.1.20.Final-redhat-00001) started in 43333ms - Started 3599 of 3803 services (494 services are lazy, passive or on-demand) - Server configuration file in use: standalone.xml
[2026-12-09 16:23:24,760],   INFO,org.wildfly.prospero,user[], PRSP000022: Listing subscribed channels
