[2026-12-09 09:49:38,589],   INFO,org.jboss.modules,user[], JBoss Modules version 2.1.6.Final-redhat-00001
[2026-12-09 09:49:39,135],   INFO,org.jboss.msc,user[], JBoss MSC version 1.5.5.Final-redhat-00001
[2026-12-09 09:49:39,142],   INFO,org.jboss.threads,user[], JBoss Threads version 2.5.0.redhat-00001
[2026-12-09 09:49:39,230],   INFO,org.jboss.as,user[], WFLYSRV0049: JBoss EAP 8.1 Update 9.0 (WildFly Core 27.1.20.Final-redhat-00001) starting
[2026-12-09 09:49:39,231],  DEBUG,org.jboss.as.config,user[], Configured system properties:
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
[2026-12-09 09:49:39,232],  DEBUG,org.jboss.as.config,user[], VM Arguments: -D[Standalone] -javaagent:/opt/jboss_8.1/jboss-modules.jar -Djdk.serialFilter=maxbytes=10485760;maxdepth=128;maxarray=100000;maxrefs=300000 -Xms1024m -Xmx4096m -Djboss.node.name=vtsgpej01-usgpetl6gst -Djvm.node.number=vtsgpej01-usgpetl6gst -Djava.net.preferIPv4Stack=true -Dorg.jboss.resolver.warning=true -Djboss.modules.system.pkgs=org.jboss.byteman,com.sun.crypto.provider -Djava.awt.headless=true -Djboss.server.default.config=standalone.xml -Djboss.server.config.dir=/opt/jbossapps/vtsgpej01/configuration -Djboss.server.log.dir=/mnt/data/jbossapps/vtsgpej01/log -Djboss.server.data.dir=/opt/jbossapps/vtsgpej01/data -Djboss.server.temp.dir=/opt/jbossapps/vtsgpej01/tmp -Djavax.net.ssl.trustStore=/opt/SSLRACF/ugiscerts -Djboss.server.base.dir=/opt/jbossapps/vtsgpej01 -Xlog:gc:/mnt/data/jbossapps/vtsgpej01/log/gc.log:time,level,tags -Djboss.as.management.blocking.timeout=900 -DGPE_NAS_HOME=/QA00GPETEST -Dorg.apache.catalina.connector.URI_ENCODING=Cp1252 -Dfile.encoding=Cp1252 -Djboss.modules.metrics=true -Dwildfly.statistics-enabled=true --add-exports=java.desktop/sun.awt=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldap=ALL-UNNAMED --add-exports=java.naming/com.sun.jndi.url.ldaps=ALL-UNNAMED --add-exports=jdk.naming.dns/com.sun.jndi.dns=ALL-UNNAMED --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.net=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.management/javax.management=ALL-UNNAMED --add-opens=java.naming/javax.naming=ALL-UNNAMED -Dorg.jboss.boot.log.file=/mnt/data/jbossapps/vtsgpej01/log/server.log -Dlogging.configuration=file:/opt/jbossapps/vtsgpej01/configuration/logging.properties 
[2026-12-09 09:49:40,219],   INFO,org.wildfly.security,user[], ELY00001: WildFly Elytron version 2.6.12.Final-redhat-00002
[2026-12-09 09:49:40,714],   INFO,org.jboss.as.controller.management-deprecated,user[], WFLYCTL0028: Attribute 'use-transaction-setup-provider' in the resource at address '/subsystem=ee/context-service=default' is deprecated, and may be removed in a future version. See the attribute description in the output of the read-resource-description operation to learn more about the deprecation.
[2026-12-09 09:49:40,724],   WARN,org.jboss.as.server.deployment.scanner,user[], WFLYDS0006: Reliable deployment behaviour is not possible when auto-deployment of exploded content is enabled (i.e. deployment without use of ".dodeploy"' marker files). Configuration of auto-deployment of exploded content is not recommended in any situation where reliability is desired. Configuring the deployment scanner's auto-deploy-exploded setting to "false" is recommended.
[2026-12-09 09:49:42,066],   INFO,org.jboss.as.server,user[], WFLYSRV0039: Creating http management service using socket-binding (management-http)
[2026-12-09 09:49:42,082],   INFO,  org.xnio,user[], XNIO version 3.8.16.Final-redhat-00001
[2026-12-09 09:49:42,087],   INFO,org.xnio.nio,user[], XNIO NIO Implementation Version 3.8.16.Final-redhat-00001
[2026-12-09 09:49:42,167],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "workmanager-ra.rar" (runtime-name: "workmanager-ra.rar")
[2026-12-09 09:49:42,168],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "gpe-ear.ear" (runtime-name: "gpe-ear.ear")
[2026-12-09 09:49:42,168],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "gpeservices.ear" (runtime-name: "gpeservices.ear")
[2026-12-09 09:49:42,167],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "wmq.jakarta.jmsra.rar" (runtime-name: "wmq.jakarta.jmsra.rar")
[2026-12-09 09:49:42,169],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0027: Starting deployment of "XA-GPY.ear" (runtime-name: "XA-GPY.ear")
[2026-12-09 09:49:42,306],   INFO,org.wildfly.extension.elytron.oidc._private,user[], WFLYOIDC0001: Activating WildFly Elytron OIDC Subsystem
[2026-12-09 09:49:42,315],   INFO,org.jboss.as.clustering.infinispan,user[], WFLYCLINF0001: Activating Infinispan subsystem.
[2026-12-09 09:49:42,322],   INFO,org.wildfly.extension.io,user[], WFLYIO001: Worker 'default' has auto-configured to 8 IO threads with 64 max task threads based on your 4 available processors
[2026-12-09 09:49:42,376],   INFO,org.wildfly.extension.health,user[], WFLYHEALTH0001: Activating Base Health Subsystem
[2026-12-09 09:49:42,401],   INFO,org.jboss.as.naming,user[], WFLYNAM0001: Activating Naming Subsystem
[2026-12-09 09:49:42,418],   INFO,org.jboss.as.jsf,user[], WFLYJSF0007: Activated the following Jakarta Server Faces Implementations: [main]
[2026-12-09 09:49:42,426],   INFO,org.jboss.as.naming,user[], WFLYNAM0003: Starting Naming Service
[2026-12-09 09:49:42,453],   INFO,org.jboss.as.connector,user[], WFLYJCA0009: Starting Jakarta Connectors Subsystem (WildFly/IronJacamar 3.0.22.Final-redhat-00001)
[2026-12-09 09:49:42,481],   INFO,org.wildfly.extension.metrics,user[], WFLYMETRICS0001: Activating Base Metrics Subsystem
[2026-12-09 09:49:42,482],   INFO,org.jboss.as.jaxrs,user[], WFLYRS0016: RESTEasy version 6.2.19.Final-redhat-00002
[2026-12-09 09:49:42,590],   INFO,org.jboss.as.webservices,user[], WFLYWS0002: Activating WebServices Extension
[2026-12-09 09:49:42,592],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0112: The value 'require-host-http11' attribute in the '/subsystem=undertow/server=default-server/http-listener=default' resource is 'false', which will be ignored. The server now always enforces the RFC 9112 requirement that HTTP/1.1 request messages include a Host header.
[2026-12-09 09:49:42,600],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0112: The value 'require-host-http11' attribute in the '/subsystem=undertow/server=default-server/https-listener=https' resource is 'false', which will be ignored. The server now always enforces the RFC 9112 requirement that HTTP/1.1 request messages include a Host header.
[2026-12-09 09:49:42,648],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0014: Creating file handler for path '/opt/jboss_8.1/welcome-content' with options [directory-listing: 'false', follow-symlink: 'false', case-sensitive: 'true', safe-symlink-paths: '[]']
[2026-12-09 09:49:42,665],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0004: Deploying JDBC-compliant driver class oracle.jdbc.OracleDriver (version 19.21)
[2026-12-09 09:49:42,690],   WARN,org.wildfly.extension.elytron,user[], WFLYELY00023: KeyStore file '/opt/jbossapps/vtsgpej01/configuration/application.keystore' does not exist. Used blank.
[2026-12-09 09:49:42,695],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0004: Deploying JDBC-compliant driver class com.ibm.db2.jcc.DB2Driver (version 4.33)
[2026-12-09 09:49:42,698],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0004: Deploying JDBC-compliant driver class org.h2.Driver (version 2.2)
[2026-12-09 09:49:42,704],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0003: Undertow 2.3.26.SP3-redhat-00001 starting
[2026-12-09 09:49:42,735],   INFO,org.jboss.as.mail.extension,user[], WFLYMAIL0001: Bound mail session [java:/mail/US0MAIL]
[2026-12-09 09:49:42,764],   INFO,org.jboss.as.connector.deployers.jdbc,user[], WFLYJCA0018: Started Driver service with driver-name = oracle
[2026-12-09 09:49:42,764],   INFO,org.jboss.as.connector.deployers.jdbc,user[], WFLYJCA0018: Started Driver service with driver-name = db2
[2026-12-09 09:49:42,764],   INFO,org.jboss.as.connector.deployers.jdbc,user[], WFLYJCA0018: Started Driver service with driver-name = h2
[2026-12-09 09:49:42,765],   WARN,org.wildfly.extension.elytron,user[], WFLYELY01084: KeyStore /opt/jbossapps/vtsgpej01/configuration/application.keystore not found, it will be auto-generated on first use with a self-signed certificate for host localhost
[2026-12-09 09:49:42,783],   INFO,org.jboss.remoting,user[], JBoss Remoting version 5.0.31.SP2-redhat-00001
[2026-12-09 09:49:42,855],   INFO,org.jboss.as.ejb3,user[], WFLYEJB0482: Strict pool mdb-strict-max-pool is using a max instance size of 16 (per class), which is derived from the number of CPUs on this host.
[2026-12-09 09:49:42,855],   INFO,org.jboss.as.ejb3,user[], WFLYEJB0481: Strict pool slsb-strict-max-pool is using a max instance size of 64 (per class), which is derived from thread worker pool sizing.
[2026-12-09 09:49:42,896],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0012: Started server default-server.
[2026-12-09 09:49:42,904],   INFO,org.wildfly.extension.undertow,user[], Queuing requests.
[2026-12-09 09:49:42,915],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0018: Host default-host starting
[2026-12-09 09:49:42,926],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0006: Undertow HTTP listener default listening on 0.0.0.0:14361
[2026-12-09 09:49:43,065],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0006: Undertow HTTPS listener https listening on 0.0.0.0:14363
[2026-12-09 09:49:43,397],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0098: Bound non-transactional data source: java:/jdbc/vtpie
[2026-12-09 09:49:43,429],   INFO,org.jboss.as.ejb3,user[], WFLYEJB0493: Jakarta Enterprise Beans subsystem suspension complete
[2026-12-09 09:49:43,496],   INFO,org.wildfly.prospero,user[], jboss-eap-installation-manager version: 1.3.15.Final-redhat-00001
[2026-12-09 09:49:43,535],   INFO,org.jboss.ws.common.management,user[], JBWS022052: Starting JBossWS 7.4.1.Final-redhat-00001 (Apache CXF 4.1.8.redhat-00001) 
[2026-12-09 09:49:43,588],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0098: Bound non-transactional data source: java:/jdbc/XFR-GPX-ORA
[2026-12-09 09:49:43,593],   INFO,org.jboss.as.server.deployment.scanner,user[], WFLYDS0013: Started FileSystemDeploymentService for directory /opt/jbossapps/vtsgpej01/deployments/GPE/deployments
[2026-12-09 09:49:43,788],   INFO,org.jboss.as.connector.subsystems.datasources.AbstractDataSourceService$AS7DataSourceDeployer,user[], IJ020018: Enabling <validate-on-match> for java:/jdbc/XA-AUX-DB2
[2026-12-09 09:49:43,984],   INFO,org.jboss.as.connector.subsystems.datasources,user[], WFLYJCA0001: Bound data source [java:/jdbc/XA-AUX-DB2]
[2026-12-09 09:49:44,840],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/eis/WorkManager
[2026-12-09 09:49:44,845],   INFO,org.jboss.as.connector.deployers.RaXmlDeployer,user[], IJ020002: Deployed: file:/opt/jbossapps/vtsgpej01/tmp/vfs/temp/tempdc637b5c450346ae/content-408db063d453812/contents/
[2026-12-09 09:49:44,871],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/eis/WorkManager]
[2026-12-09 09:49:45,373],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "GPEServices.war")
[2026-12-09 09:49:46,188],   INFO,org.wildfly.core.installationmanager,user[], WFLYIM0023: Installation was provisioned using the following channel manifest versions: org.jboss.eap.channels:eap-8.1:1.9.0.GA-redhat-00005 (JBoss EAP 8.1 Update 9.0)
[2026-12-09 09:49:46,761],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0016: Registered HTTP upgrade for activemq-remoting protocol handled by http-acceptor acceptor
[2026-12-09 09:49:46,772],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0016: Registered HTTP upgrade for activemq-remoting protocol handled by http-acceptor-throughput acceptor
[2026-12-09 09:49:46,776],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0016: Registered HTTP upgrade for activemq-remoting protocol handled by http-acceptor acceptor
[2026-12-09 09:49:46,761],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0016: Registered HTTP upgrade for activemq-remoting protocol handled by http-acceptor-throughput acceptor
[2026-12-09 09:49:47,598],   INFO,org.wildfly.extension.messaging-activemq,user[], WFLYMSGAMQ0002: Bound messaging object to jndi name java:jboss/exported/jms/RemoteConnectionFactory
[2026-12-09 09:49:47,836],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/JmsXA
[2026-12-09 09:49:48,159],   INFO,org.jboss.as.connector.services.resourceadapters.ResourceAdapterActivatorService$ResourceAdapterActivator,user[], IJ020002: Deployed: file://RaActivatoractivemq-ra
[2026-12-09 09:49:48,222],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/JmsXA]
[2026-12-09 09:49:48,243],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0118: Binding connection factory named java:/JmsXA to alias java:jboss/DefaultJMSConnectionFactory
[2026-12-09 09:49:48,367],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "XA-GPY-WS.war")
[2026-12-09 09:49:48,369],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "XA-GPY-BF.jar")
[2026-12-09 09:49:48,370],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "XA-GPY-PF.war")
[2026-12-09 09:49:48,731],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear.XA-GPY-PF.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:49:48,744],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear.XA-GPY-WS.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:49:48,746],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear.XA-GPY-BF.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:49:48,749],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:49:48,749],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.XA-GPY.ear" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:49:48,785],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment XA-GPY.ear
[2026-12-09 09:49:48,976],   INFO,org.hibernate.validator.internal.util.Version,user[], HV000001: Hibernate Validator 8.0.2.Final-redhat-00001
[2026-12-09 09:49:49,138],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment XA-GPY-PF.war
[2026-12-09 09:49:49,157],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment XA-GPY-WS.war
[2026-12-09 09:49:49,180],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment XA-GPY-BF.jar
[2026-12-09 09:49:49,188],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'DummyBean' in deployment unit 'subdeployment "XA-GPY-BF.jar" of deployment "XA-GPY.ear"' are as follows:

	java:global/XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBeanHome
	java:app/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBeanHome
	java:module/DummyBean!it.usi.xframe.gpy.ejb.DummyBeanHome
	java:jboss/exported/XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBeanHome
	java:global/XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBean
	java:app/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBean
	java:module/DummyBean!it.usi.xframe.gpy.ejb.DummyBean
	java:jboss/exported/XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBean
	ejb:XA-GPY/XA-GPY-BF/DummyBean!it.usi.xframe.gpy.ejb.DummyBean

[2026-12-09 09:49:49,544],   INFO,org.jboss.weld.Version,user[], WELD-000900: 5.1.6 (redhat)
[2026-12-09 09:49:50,976],   INFO,org.jboss.as.connector.deployers.RADeployer,user[], IJ020001: Required license terms for file:/opt/jbossapps/vtsgpej01/tmp/vfs/temp/tempdc637b5c450346ae/content-891efb8efe343920/contents/
[2026-12-09 09:49:51,092],   INFO,org.jboss.as.connector.deployers.RaXmlDeployer,user[], IJ020001: Required license terms for file:/opt/jbossapps/vtsgpej01/tmp/vfs/temp/tempdc637b5c450346ae/content-891efb8efe343920/contents/
[2026-12-09 09:49:51,103],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/jms/QA01GPEGPECONN
[2026-12-09 09:49:51,103],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/jms/QA01GPEGPYCONN
[2026-12-09 09:49:51,104],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/jms/SIRONGPEFACTORY
[2026-12-09 09:49:51,104],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/jms/QA00GPEGPEFACTORYMQ
[2026-12-09 09:49:51,106],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0007: Registered connection factory java:/topic/QA00GPEGPETOPICFACTORY
[2026-12-09 09:49:51,108],   INFO,org.jboss.as.connector.deployers.RaXmlDeployer,user[], wmq.jakarta.jmsra.rar: MQJCA5003: 'maxSequentialDeliveryFailures' cannot be set outside Websphere Liberty Profile
[2026-12-09 09:49:51,169],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEABRISPOSTEDEST
[2026-12-09 09:49:51,182],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYFeedbackQueue
[2026-12-09 09:49:51,183],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.SDD.FROM.SWIFT.CONTROL
[2026-12-09 09:49:51,183],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBACXSI22BAPayloadQueue
[2026-12-09 09:49:51,184],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMLateOut
[2026-12-09 09:49:51,185],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPECoreOutRelease
[2026-12-09 09:49:51,185],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPEB2BInRelease
[2026-12-09 09:49:51,186],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYRequestTriggerQueue
[2026-12-09 09:49:51,186],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYUNCRLT22BAPayloadQueue
[2026-12-09 09:49:51,187],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_ET02_TEFADDR1_LEG2GPE_TRIGGER
[2026-12-09 09:49:51,188],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2BACXROBPayloadQueue
[2026-12-09 09:49:51,188],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYFeedbackPayloadQueue
[2026-12-09 09:49:51,189],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPEB2BOutRelease
[2026-12-09 09:49:51,189],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEMESSAGETOEBA
[2026-12-09 09:49:51,190],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEFILENOTOFIQUEUE
[2026-12-09 09:49:51,191],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.EMBARGO.RESPONSE
[2026-12-09 09:49:51,191],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEGORMESSGENDEST
[2026-12-09 09:49:51,192],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.SDD.FROM.SWIFT.PAYLOAD
[2026-12-09 09:49:51,192],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPECoreOutBlock
[2026-12-09 09:49:51,193],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE_REQUEST_CEE_IN
[2026-12-09 09:49:51,193],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2BACXCZPPayloadQueue
[2026-12-09 09:49:51,194],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.SDD.TO.SWIFT.PAYLOAD
[2026-12-09 09:49:51,194],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.SDD.TO.SWIFT.CONTROL
[2026-12-09 09:49:51,198],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2UNCRLT2PayloadQueue
[2026-12-09 09:49:51,199],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2BACXSI2PayloadQueue
[2026-12-09 09:49:51,199],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPECoreInRelease
[2026-12-09 09:49:51,200],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEPHYSMESGENCONTAINER
[2026-12-09 09:49:51,200],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPENOTIFICAEVENTIDEST
[2026-12-09 09:49:51,200],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPECHANNELSHISTORY
[2026-12-09 09:49:51,201],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEACQUIMSGSTANDARDDEST
[2026-12-09 09:49:51,201],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2BACXHUHPayloadQueue
[2026-12-09 09:49:51,202],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEATTIVAPOOLDIRDEST
[2026-12-09 09:49:51,202],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEMESSAGEFROMEBA
[2026-12-09 09:49:51,203],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2UNCRBGSPayloadQueue
[2026-12-09 09:49:51,203],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEBULKRECIPIENTQUEU
[2026-12-09 09:49:51,203],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.DFU.FEEDBACK.QUEUE
[2026-12-09 09:49:51,204],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMCoreOut
[2026-12-09 09:49:51,204],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBACXHUH2BAPayloadQueue
[2026-12-09 09:49:51,205],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYUNCRBGS2BAPayloadQueue
[2026-12-09 09:49:51,205],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPELateOutRelease
[2026-12-09 09:49:51,205],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_ET02_TEFADDR1_GPE2LEG_TRIGGER
[2026-12-09 09:49:51,206],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE_REQUEST_CEE_OUT
[2026-12-09 09:49:51,206],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPEB2BInBlock
[2026-12-09 09:49:51,207],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPENOTOFICATIONMANAGERDEST
[2026-12-09 09:49:51,213],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.BATCH.REQUEST
[2026-12-09 09:49:51,213],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYSepa2PacsTriggerQueue
[2026-12-09 09:49:51,214],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBACXCZP2BAPayloadQueue
[2026-12-09 09:49:51,214],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPEB2BOutBlock
[2026-12-09 09:49:51,215],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMB2BOut
[2026-12-09 09:49:51,215],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEPAYMENTRECIPIENT
[2026-12-09 09:49:51,216],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEACQUISIZIONEMESURGENTEDEST
[2026-12-09 09:49:51,216],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2UNCREE2PayloadQueue
[2026-12-09 09:49:51,217],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2UNCRSKBPayloadQueue
[2026-12-09 09:49:51,217],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYVBRILV22BAPayloadQueue
[2026-12-09 09:49:51,218],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEMESSAGIOUTPUTDEST
[2026-12-09 09:49:51,218],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBA2VBRILV2PayloadQueue
[2026-12-09 09:49:51,219],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYUNCRSKB2BAPayloadQueue
[2026-12-09 09:49:51,219],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYGPY2GPEQueue
[2026-12-09 09:49:51,219],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYUNCREE22BAPayloadQueue
[2026-12-09 09:49:51,220],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.BATCH.HOST2UNIX
[2026-12-09 09:49:51,220],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYPacs2SepaTriggerQueue
[2026-12-09 09:49:51,221],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.BATCH.MONITOR
[2026-12-09 09:49:51,221],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBatchMonitorQueue
[2026-12-09 09:49:51,222],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPECONCURRENTTASKTAIF
[2026-12-09 09:49:51,224],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEACQFILEURGDEST
[2026-12-09 09:49:51,228],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEC_GPE.TO.ARCHIVE
[2026-12-09 09:49:51,229],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMB2BIn
[2026-12-09 09:49:51,230],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPETOEEMCoreIn
[2026-12-09 09:49:51,230],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYRequestPayloadQueue
[2026-12-09 09:49:51,230],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPECoreInBlock
[2026-12-09 09:49:51,231],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/QA00GPEACQUIFILESTANDARDDEST
[2026-12-09 09:49:51,231],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/queue/EEMTOGPELateOutBlock
[2026-12-09 09:49:51,232],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/GPEGPYBACXROB2BAPayloadQueue
[2026-12-09 09:49:51,234],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/topic/QA00GPEATTLISTENERFISYSTOPICDEST
[2026-12-09 09:49:51,234],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0006: Registered admin object at java:/jms/topic/QA00GPENOTIFYACTIONS
[2026-12-09 09:49:51,255],   INFO,org.jboss.as.connector.deployers.RaXmlDeployer,user[], IJ020002: Deployed: file:/opt/jbossapps/vtsgpej01/tmp/vfs/temp/tempdc637b5c450346ae/content-891efb8efe343920/contents/
[2026-12-09 09:49:51,264],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYGPY2GPEQueue]
[2026-12-09 09:49:51,264],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2BACXHUHPayloadQueue]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPENOTOFICATIONMANAGERDEST]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.BATCH.HOST2UNIX]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/jms/QA01GPEGPYCONN]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPECHANNELSHISTORY]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPECoreInRelease]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEACQUISIZIONEMESURGENTEDEST]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.BATCH.MONITOR]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYSepa2PacsTriggerQueue]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_ET02_TEFADDR1_LEG2GPE_TRIGGER]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYUNCREE22BAPayloadQueue]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYRequestPayloadQueue]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEMESSAGETOEBA]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYUNCRLT22BAPayloadQueue]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBACXROB2BAPayloadQueue]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBACXSI22BAPayloadQueue]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPENOTIFICAEVENTIDEST]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPEB2BInBlock]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPECoreOutBlock]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEACQUIFILESTANDARDDEST]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEGORMESSGENDEST]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2BACXCZPPayloadQueue]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.SDD.FROM.SWIFT.CONTROL]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/topic/QA00GPEATTLISTENERFISYSTOPICDEST]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.SDD.TO.SWIFT.CONTROL]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.TO.ARCHIVE]
[2026-12-09 09:49:51,264],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPECoreInBlock]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBACXCZP2BAPayloadQueue]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.EMBARGO.RESPONSE]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2UNCREE2PayloadQueue]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEATTIVAPOOLDIRDEST]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBACXHUH2BAPayloadQueue]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPECONCURRENTTASKTAIF]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2UNCRSKBPayloadQueue]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMCoreIn]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.DFU.FEEDBACK.QUEUE]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEPHYSMESGENCONTAINER]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2BACXROBPayloadQueue]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.BATCH.REQUEST]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEFILENOTOFIQUEUE]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYFeedbackPayloadQueue]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2VBRILV2PayloadQueue]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_ET02_TEFADDR1_GPE2LEG_TRIGGER]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYUNCRSKB2BAPayloadQueue]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPEB2BOutRelease]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/jms/QA00GPEGPEFACTORYMQ]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEMESSAGIOUTPUTDEST]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/topic/QA00GPEGPETOPICFACTORY]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPEB2BInRelease]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYRequestTriggerQueue]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.SDD.TO.SWIFT.PAYLOAD]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEPAYMENTRECIPIENT]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYVBRILV22BAPayloadQueue]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEBULKRECIPIENTQUEU]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMCoreOut]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/jms/SIRONGPEFACTORY]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE.SDD.FROM.SWIFT.PAYLOAD]
[2026-12-09 09:49:51,268],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMLateOut]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBatchMonitorQueue]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEABRISPOSTEDEST]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEMESSAGEFROMEBA]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEACQFILEURGDEST]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2UNCRLT2PayloadQueue]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYUNCRBGS2BAPayloadQueue]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMB2BIn]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors ConnectionFactory [java:/jms/QA01GPEGPECONN]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2BACXSI2PayloadQueue]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYFeedbackQueue]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/topic/QA00GPENOTIFYACTIONS]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYPacs2SepaTriggerQueue]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPELateOutBlock]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPECoreOutRelease]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPELateOutRelease]
[2026-12-09 09:49:51,269],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPEGPYBA2UNCRBGSPayloadQueue]
[2026-12-09 09:49:51,270],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/queue/EEMTOGPEB2BOutBlock]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE_REQUEST_CEE_OUT]
[2026-12-09 09:49:51,265],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/GPETOEEMB2BOut]
[2026-12-09 09:49:51,267],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEC_GPE_REQUEST_CEE_IN]
[2026-12-09 09:49:51,266],   INFO,org.jboss.as.connector.deployment,user[], WFLYJCA0002: Bound Jakarta Connectors AdminObject [java:/jms/QA00GPEACQUIMSGSTANDARDDEST]
[2026-12-09 09:49:51,375],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 09:49:51,382],   INFO,io.undertow.servlet,user[], Initializing Spring root WebApplicationContext
[2026-12-09 09:49:51,382],   INFO,org.springframework.web.context.ContextLoader,user[], Root WebApplicationContext: initialization started
[2026-12-09 09:49:51,385],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 09:49:51,463],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/XA-GPY-WS' for server 'default-server'
[2026-12-09 09:49:53,249],   INFO,it.usi.xframe.gpy.ApplicationConfig,user[], GPY.ApplicationConfig: received reference for spring:ApplicationContext. Type: org.springframework.web.context.support.XmlWebApplicationContext
[2026-12-09 09:49:53,251],  DEBUG,it.usi.xframe.gpy.ApplicationConfig,user[], Loading [gpy.properties] in ApplicationConfig...
[2026-12-09 09:49:53,252],   INFO,it.usi.xframe.gpy.ApplicationConfig,user[], ApplicationConfig: initialization completed
[2026-12-09 09:49:53,326],   INFO,it.usi.xframe.gpy.GpyMessageListenerContainer,user[], initialize() - GpyMessageListenerContainer for destination 'jms/QA00GPEC_GPE.BATCH.REQUEST' is switched ON
[2026-12-09 09:49:53,354],   INFO,it.usi.xframe.gpy.GpyMessageListenerContainer,user[], initialize() - GpyMessageListenerContainer for destination 'jms/GPEGPYRequestTriggerQueue' is switched ON
[2026-12-09 09:49:53,416],  DEBUG,it.usi.xframe.gpy.GpyMessageListenerContainer,user[], Resumed paused task: org.springframework.jms.listener.DefaultMessageListenerContainer$AsyncMessageListenerInvoker@4a577e13
[2026-12-09 09:49:53,418],  DEBUG,it.usi.xframe.gpy.GpyMessageListenerContainer,user[], Resumed paused task: org.springframework.jms.listener.DefaultMessageListenerContainer$AsyncMessageListenerInvoker@3ef2b1ef
[2026-12-09 09:49:53,421],   INFO,org.springframework.web.context.ContextLoader,user[], Root WebApplicationContext initialized in 2037 ms
[2026-12-09 09:49:53,422],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/XA-GPY-PF' for server 'default-server'
[2026-12-09 09:49:54,292],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpeservices.ear" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:49:54,422],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpeservices.ear.GPEServices.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:49:54,424],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment gpeservices.ear
[2026-12-09 09:49:54,503],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment GPEServices.war
[2026-12-09 09:49:54,743],  DEBUG,vtpieLogger,user[], VTPConfig >> loading vtpConfig property files.
[2026-12-09 09:49:54,845],   INFO,org.jboss.ws.cxf.metadata,user[], JBWS024061: Adding service endpoint metadata: id=it.vtfinance.gpeservices.services.impl.ExternalSystemWsService
 address=http://10.111.120.48:14361/GPEServices/ExternalSystemWsService
 implementor=it.vtfinance.gpeservices.services.impl.ExternalSystemWsService
 serviceName={http://ws.ai.banks.msit.at}ExternalSystemWsServiceService
 portName={http://ws.ai.banks.msit.at}ExternalSystemWsPort
 annotationWsdlLocation=null
 wsdlLocationOverride=null
 mtomEnabled=false
[2026-12-09 09:49:54,846],   INFO,org.jboss.ws.cxf.metadata,user[], JBWS024061: Adding service endpoint metadata: id=it.vtfinance.gpeservices.services.business.cidwatchlist.CIDWatchList
 address=http://10.111.120.48:14361/GPEServices/CIDWatchList
 implementor=it.vtfinance.gpeservices.services.business.cidwatchlist.CIDWatchList
 serviceName={http://cidwatchlist.business.services.gpeservices.vtfinance.it/}CIDWatchListService
 portName={http://cidwatchlist.business.services.gpeservices.vtfinance.it/}CIDWatchListPort
 annotationWsdlLocation=null
 wsdlLocationOverride=null
 mtomEnabled=false
[2026-12-09 09:49:55,545],   WARN,org.springframework.web.context.support.SpringBeanAutowiringSupport,user[], Current WebApplicationContext is not available for processing of ExternalSystemWsService: Make sure this class gets constructed in a Spring web application after the Spring WebApplicationContext has been initialized. Proceeding without injection.
[2026-12-09 09:49:55,967],   INFO,org.jboss.ws.cxf.deployment,user[], JBWS024074: WSDL published to: file:/var/log/jbossapps/vtsgpej01/data/wsdl/gpeservices.ear/GPEServices.war/ExternalSystemWsServiceService.wsdl
[2026-12-09 09:49:55,993],   INFO,org.jboss.ws.cxf.deployment,user[], JBWS024074: WSDL published to: file:/var/log/jbossapps/vtsgpej01/data/wsdl/gpeservices.ear/GPEServices.war/CIDWatchListService.wsdl
[2026-12-09 09:49:56,022],   INFO,org.jboss.as.webservices,user[], WFLYWS0003: Starting service jboss.ws.endpoint."gpeservices.ear"."GPEServices.war"."it.vtfinance.gpeservices.services.business.cidwatchlist.CIDWatchList"
[2026-12-09 09:49:56,025],   INFO,org.jboss.as.webservices,user[], WFLYWS0003: Starting service jboss.ws.endpoint."gpeservices.ear"."GPEServices.war"."it.vtfinance.gpeservices.services.impl.ExternalSystemWsService"
[2026-12-09 09:49:56,639],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 09:49:56,645],   INFO,io.undertow.servlet,user[], Initializing Spring root WebApplicationContext
[2026-12-09 09:49:56,645],   INFO,org.springframework.web.context.ContextLoader,user[], Root WebApplicationContext: initialization started
[2026-12-09 09:49:57,122],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/bsh-1.2b7.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 09:49:57,139],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/GLUE-STD.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 09:49:57,140],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/quartz.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 09:49:57,140],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/osuser-1.0-dev-2Feb05.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 09:49:57,140],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/propertyset-1.4.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 09:49:57,140],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry lib/commons-logging.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 09:49:57,140],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry oscore-2.2.5.jar in /content/gpe-ear.ear/lib/opensymphony-osworkflow-2.8.0.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 09:49:57,152],   INFO,org.wildfly.naming,user[], WildFly Naming version 2.0.1.Final-redhat-00001
[2026-12-09 09:49:57,626],   INFO,org.springframework.web.context.ContextLoader,user[], Root WebApplicationContext initialized in 981 ms
[2026-12-09 09:49:57,629],   INFO,vtpieLogger,user[], GpeServicesInit: Context initialized: Proceeding to initialize GPEServices...
[2026-12-09 09:49:57,636],  DEBUG,vtpieLogger,user[], GpeServicesConfig: Searching for resource: GPEServices.properties
[2026-12-09 09:49:57,637],  DEBUG,vtpieLogger,user[], GpeServicesConfig: Loading: GPEServices.properties
[2026-12-09 09:49:57,638],   INFO,vtpieLogger,user[], GPEServices init >> Spring context initialized.
[2026-12-09 09:49:57,727],   INFO,jakarta.enterprise.resource.webcontainer.faces.config,user[], Initializing Mojarra 4.0.22.redhat-00001 for context '/GPEServices'
[2026-12-09 09:49:58,426],   INFO,io.undertow.servlet,user[], Initializing Spring MessageDispatcherServlet 'services'
[2026-12-09 09:49:58,426],   INFO,org.springframework.ws.transport.http.MessageDispatcherServlet,user[], Initializing Servlet 'services'
[2026-12-09 09:49:58,865],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "vtpie-console.war")
[2026-12-09 09:49:58,865],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "vtpie-input.war")
[2026-12-09 09:49:58,867],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "gpe-init.jar")
[2026-12-09 09:49:58,867],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "businessdelegate.jar")
[2026-12-09 09:49:58,867],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "AdapterTester.war")
[2026-12-09 09:49:58,867],   INFO,org.jboss.as.server.deployment,user[], WFLYSRV0207: Starting subdeployment (runtime-name: "vtpiebanking.war")
[2026-12-09 09:49:58,935],   INFO,org.springframework.ws.transport.http.MessageDispatcherServlet,user[], Completed initialization in 509 ms
[2026-12-09 09:49:58,935],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/GPEServices' for server 'default-server'
[2026-12-09 09:49:59,939],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry iText-toolbox.jar in /content/gpe-ear.ear/vtpiebanking.war/WEB-INF/lib/itext-2.1.5.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 09:49:59,940],   WARN,org.jboss.as.server.deployment,user[], WFLYSRV0059: Class Path entry iText-toolbox-2.1.5.jar in /content/gpe-ear.ear/vtpiebanking.war/WEB-INF/lib/itext-2.1.5.jar  does not point to a valid jar for a Class-Path reference.
[2026-12-09 09:50:00,373],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.commons.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,373],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.commons.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,377],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.vtpie-console.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,384],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.process-dispatcher.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,384],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.process-dispatcher.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,385],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdapterTester.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,390],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.gpe-init.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,401],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.access-bridge.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,401],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.access-bridge.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,403],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.GUIController.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,404],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.GUIController.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,404],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersUI.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,405],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersUI.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,408],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.businessdelegate.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,414],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersBE.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,414],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersBE.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,415],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.mlp.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,416],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.mlp.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,417],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.parser.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,418],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.parser.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,418],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersVTPIE.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,419],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.AdaptersVTPIE.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,423],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,424],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,426],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.operation-manager.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,426],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.operation-manager.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,431],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.adapters.jar" is using a private module ("org.jboss.ironjacamar.jdbcadapters") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,432],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.adapters.jar" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,432],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.vtpie-input.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,581],   WARN,org.jboss.as.dependency.private,user[], WFLYSRV0018: Deployment "deployment.gpe-ear.ear.vtpiebanking.war" is using a private module ("org.jboss.vfs") which may be changed or removed in future versions without notice.
[2026-12-09 09:50:00,659],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment gpe-ear.ear
[2026-12-09 09:50:00,700],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment vtpie-console.war
[2026-12-09 09:50:00,704],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment gpe-init.jar
[2026-12-09 09:50:00,706],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'StartUpServiceBean' in deployment unit 'subdeployment "gpe-init.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/gpe-init/StartUpServiceBean!it.vtfinance.vtpie.ejbs.startup.StartUpServiceBean
	java:app/gpe-init/StartUpServiceBean!it.vtfinance.vtpie.ejbs.startup.StartUpServiceBean
	java:module/StartUpServiceBean!it.vtfinance.vtpie.ejbs.startup.StartUpServiceBean
	java:global/gpe-ear/gpe-init/StartUpServiceBean
	java:app/gpe-init/StartUpServiceBean
	java:module/StartUpServiceBean

[2026-12-09 09:50:00,727],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment AdapterTester.war
[2026-12-09 09:50:00,775],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment businessdelegate.jar
[2026-12-09 09:50:00,776],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'CreditorSDDServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	java:app/businessdelegate/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	java:module/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	java:jboss/exported/gpe-ear/businessdelegate/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	ejb:gpe-ear/businessdelegate/CreditorSDDServiceBean!it.vtfinance.vtpie.commons.service.CreditorSDDService
	java:global/gpe-ear/businessdelegate/CreditorSDDServiceBean
	java:app/businessdelegate/CreditorSDDServiceBean
	java:module/CreditorSDDServiceBean

[2026-12-09 09:50:00,777],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'SDDServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	java:app/businessdelegate/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	java:module/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	java:jboss/exported/gpe-ear/businessdelegate/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	ejb:gpe-ear/businessdelegate/SDDServiceBean!it.vtfinance.vtpie.commons.service.SDDService
	java:global/gpe-ear/businessdelegate/SDDServiceBean
	java:app/businessdelegate/SDDServiceBean
	java:module/SDDServiceBean

[2026-12-09 09:50:00,777],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'WsMandateManagementBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	java:app/businessdelegate/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	java:module/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	java:jboss/exported/gpe-ear/businessdelegate/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	ejb:gpe-ear/businessdelegate/WsMandateManagementBean!it.vtfinance.vtpie.commons.service.WsMandateManagement
	java:global/gpe-ear/businessdelegate/WsMandateManagementBean
	java:app/businessdelegate/WsMandateManagementBean
	java:module/WsMandateManagementBean

[2026-12-09 09:50:00,777],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'VtpieTechServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	java:app/businessdelegate/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	java:module/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	java:jboss/exported/gpe-ear/businessdelegate/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	ejb:gpe-ear/businessdelegate/VtpieTechServiceBean!it.vtfinance.vtpie.commons.service.vtpietech.VtpieTechService
	java:global/gpe-ear/businessdelegate/VtpieTechServiceBean
	java:app/businessdelegate/VtpieTechServiceBean
	java:module/VtpieTechServiceBean

[2026-12-09 09:50:00,777],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'WSSedaTaxCodeServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	java:app/businessdelegate/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	java:module/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	java:jboss/exported/gpe-ear/businessdelegate/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	ejb:gpe-ear/businessdelegate/WSSedaTaxCodeServiceBean!it.vtfinance.vtpie.commons.service.WSSedaTaxCodeService
	java:global/gpe-ear/businessdelegate/WSSedaTaxCodeServiceBean
	java:app/businessdelegate/WSSedaTaxCodeServiceBean
	java:module/WSSedaTaxCodeServiceBean

[2026-12-09 09:50:00,777],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'UtilityManagerServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	java:app/businessdelegate/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	java:module/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	java:jboss/exported/gpe-ear/businessdelegate/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	ejb:gpe-ear/businessdelegate/UtilityManagerServiceBean!it.vtfinance.vtpie.commons.service.UtilityManagerService
	java:global/gpe-ear/businessdelegate/UtilityManagerServiceBean
	java:app/businessdelegate/UtilityManagerServiceBean
	java:module/UtilityManagerServiceBean

[2026-12-09 09:50:00,777],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'SBServiceImpl' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	java:app/businessdelegate/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	java:module/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	java:jboss/exported/gpe-ear/businessdelegate/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	ejb:gpe-ear/businessdelegate/SBServiceImpl!it.vtfinance.businessdelegate.ejb.SBService
	java:global/gpe-ear/businessdelegate/SBServiceImpl
	java:app/businessdelegate/SBServiceImpl
	java:module/SBServiceImpl

[2026-12-09 09:50:00,777],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'ItemLockServiceBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	java:app/businessdelegate/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	java:module/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	java:jboss/exported/gpe-ear/businessdelegate/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	ejb:gpe-ear/businessdelegate/ItemLockServiceBean!it.vtfinance.vtpie.commons.service.ItemLockService
	java:global/gpe-ear/businessdelegate/ItemLockServiceBean
	java:app/businessdelegate/ItemLockServiceBean
	java:module/ItemLockServiceBean

[2026-12-09 09:50:00,777],   INFO,org.jboss.as.ejb3.deployment,user[], WFLYEJB0473: JNDI bindings for session bean named 'DebtorProfileBean' in deployment unit 'subdeployment "businessdelegate.jar" of deployment "gpe-ear.ear"' are as follows:

	java:global/gpe-ear/businessdelegate/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	java:app/businessdelegate/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	java:module/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	java:jboss/exported/gpe-ear/businessdelegate/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	ejb:gpe-ear/businessdelegate/DebtorProfileBean!it.vtfinance.vtpie.commons.service.WsDebtorProfile
	java:global/gpe-ear/businessdelegate/DebtorProfileBean
	java:app/businessdelegate/DebtorProfileBean
	java:module/DebtorProfileBean

[2026-12-09 09:50:00,874],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment vtpie-input.war
[2026-12-09 09:50:00,910],   INFO,org.jboss.weld.deployer,user[], WFLYWELD0003: Processing weld deployment vtpiebanking.war
[2026-12-09 09:50:01,060],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.NavigatorsTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,061],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.availability.isServiceAvailable due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,062],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.TOCItemTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,066],  DEBUG,vtpieLogger,user[], VTPConfig >> loading vtpConfig property files.
[2026-12-09 09:50:01,067],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.help.VtHelp due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,067],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.availability.isMultiLangApplication due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,068],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.funzione.VtFunction due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,069],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.IndexItemTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,070],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.page.VtOutProperty due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,064],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.vtparamcontext.VtParamContext due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,076],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.funzione.VtFunction due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,098],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.vttable.vttableulli.VtTableUlLi due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,099],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.page.VtAuthPageSection due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,101],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.vttable.vttabletrtd.VtTableTrTd due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,103],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component it.vtfinance.tag.struts.Button due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,104],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.SearchTOCItemTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:01,104],   WARN,org.jboss.as.ee,user[], WFLYEE0007: Not installing optional component javax.help.tagext.ValidateTag due to an exception (enable DEBUG log level to see the cause)
[2026-12-09 09:50:02,064],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 09:50:02,066],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 09:50:02,089],   INFO,vtpieLogger,user[], Istanza MBeanServer creata.
[2026-12-09 09:50:02,090],   INFO,vtpieLogger,user[], VtpieDomain:name=FileSystemListener,type=file registrato.
[2026-12-09 09:50:02,091],   INFO,vtpieLogger,user[], VtpieDomain:name=localhost,type=server registrato.
[2026-12-09 09:50:02,091],   INFO,vtpieLogger,user[], VtpieDomain:name=ConfigurationManager,type=config registrato.
[2026-12-09 09:50:02,092],   INFO,vtpieLogger,user[], VtpieDomain:name=VtpieLogger,type=logger registrato.
[2026-12-09 09:50:02,092],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 09:50:02,093],   INFO,vtpieLogger,user[], VtpieDomain:name=BatchManagement,type=batch registrato.
[2026-12-09 09:50:02,093],   INFO,vtpieLogger,user[], VtpieDomain:name=AccessBridgeManagement,type=accessBridge registrato.
[2026-12-09 09:50:02,094],   INFO,vtpieLogger,user[], VtpieDomain:name=JMSMonitoring,type=Monitoring registrato.
[2026-12-09 09:50:02,094],  DEBUG,vtpieLogger,user[], Inizializzazione HTMLAdaptor.
[2026-12-09 09:50:02,095],   INFO,io.undertow.servlet,user[], No Spring WebApplicationInitializer types detected on classpath
[2026-12-09 09:50:02,097],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], :: Loading application configuration ... ::
[2026-12-09 09:50:02,098],   INFO,    stdout,user[], INFO [VTPie-Input] :: Loading application configuration ... ::
[2026-12-09 09:50:02,122],  DEBUG,vtpieLogger,user[], Inizializzazione Notification Listener.
[2026-12-09 09:50:02,123],   INFO,vtpieLogger,user[], VtpieAgent is running
[2026-12-09 09:50:02,123],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/vtpie-console' for server 'default-server'
[2026-12-09 09:50:02,139],   INFO,vtpieLogger,user[], GPE START UP >> Application process begin ...
[2026-12-09 09:50:02,166],   INFO,vtpieLogger,user[], GPE invoked but not yet inited. Initializing...
[2026-12-09 09:50:02,167],  DEBUG,vtpieLogger,user[], GPE | Loading all configuration files ...
[2026-12-09 09:50:02,169],  DEBUG,vtpieLogger,user[], Loading resource: vtpConfig.properties
[2026-12-09 09:50:02,205],   INFO,vtpieLogger,user[], Loaded vtpConfig.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpConfig.properties
[2026-12-09 09:50:02,205],  DEBUG,vtpieLogger,user[], Loading resource: vtpiebatch.properties
[2026-12-09 09:50:02,207],   INFO,vtpieLogger,user[], Loaded vtpiebatch.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpiebatch.properties
[2026-12-09 09:50:02,207],  DEBUG,vtpieLogger,user[], Loading resource: vtpieJndi.properties
[2026-12-09 09:50:02,218],   INFO,vtpieLogger,user[], Loaded vtpieJndi.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpieJndi.properties
[2026-12-09 09:50:02,219],  DEBUG,vtpieLogger,user[], Loading resource: notification.properties
[2026-12-09 09:50:02,220],   INFO,vtpieLogger,user[], Loaded notification.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./notification.properties
[2026-12-09 09:50:02,220],  DEBUG,vtpieLogger,user[], Loading resource: sepaReachability.properties
[2026-12-09 09:50:02,221],   INFO,vtpieLogger,user[], Loaded sepaReachability.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./sepaReachability.properties
[2026-12-09 09:50:02,221],  DEBUG,vtpieLogger,user[], Loading resource: adaptersMapping.properties
[2026-12-09 09:50:02,223],   INFO,vtpieLogger,user[], Loaded adaptersMapping.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./adaptersMapping.properties
[2026-12-09 09:50:02,223],  DEBUG,vtpieLogger,user[], Loading resource: authentication.properties
[2026-12-09 09:50:02,235],   INFO,vtpieLogger,user[], Loaded authentication.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./authentication.properties
[2026-12-09 09:50:02,235],  DEBUG,vtpieLogger,user[], Loading resource: vtpie-input.properties
[2026-12-09 09:50:02,237],   INFO,vtpieLogger,user[], Loaded vtpie-input.properties on base path: file:///opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpie-input.properties
[2026-12-09 09:50:02,238],   INFO,vtpieLogger,user[], GPEConfiguration ready. Initializing spring context..
[2026-12-09 09:50:02,263],  DEBUG,vtpieLogger,user[], Splitting entries found in key: it/vtfinance/vtpie/commons/resources/spring/spring-context-be.xml
[2026-12-09 09:50:02,266],  DEBUG,vtpieLogger,user[], GPEFileSystem: placeHolderPath map created: {nasPath=/QA00GPETEST, localPath=/US00GPEWORK/QA}
[2026-12-09 09:50:02,267],  DEBUG,vtpieLogger,user[], Path normalization: from [/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpieJndi.properties] to [/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpieJndi.properties]
[2026-12-09 09:50:02,267],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], VTPie Installed on Bank -> BE
[2026-12-09 09:50:02,267],   INFO,    stdout,user[], INFO [VTPie-Input] VTPie Installed on Bank -> BE
[2026-12-09 09:50:02,268],  ERROR,    stderr,user[], log4j:WARN No appenders could be found for logger (it.vtfinance.vtpie.ui.commons.ApplicationConfigurator).
[2026-12-09 09:50:02,268],  ERROR,    stderr,user[], log4j:WARN Please initialize the log4j system properly.
[2026-12-09 09:50:02,269],  DEBUG,vtpieLogger,user[], Path normalization: from [/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpConfig.properties] to [/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./vtpConfig.properties]
[2026-12-09 09:50:02,269],  DEBUG,vtpieLogger,user[], Path normalization: from [/QA00GPETEST/starchive/] to [/QA00GPETEST/starchive/]
[2026-12-09 09:50:02,271],  DEBUG,vtpieLogger,user[], Path normalization: from [/QA00GPETEST/tempUpload] to [/QA00GPETEST/tempUpload]
[2026-12-09 09:50:02,275],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[],  PATH STARCHIVE -> /QA00GPETEST/starchive/
[2026-12-09 09:50:02,275],   INFO,    stdout,user[], INFO [VTPie-Input]  PATH STARCHIVE -> /QA00GPETEST/starchive/
[2026-12-09 09:50:02,275],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[],  PATH UPLOAD 	 -> /QA00GPETEST/tempUpload
[2026-12-09 09:50:02,275],   INFO,    stdout,user[], INFO [VTPie-Input]  PATH UPLOAD 	 -> /QA00GPETEST/tempUpload
[2026-12-09 09:50:02,288],   WARN,io.undertow.servlet,user[], UT015020: Path /* is secured for some HTTP methods, however it is not secured for [TRACE, HEAD, DELETE, CONNECT, OPTIONS, PUT]
[2026-12-09 09:50:02,328],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load State...
[2026-12-09 09:50:02,328],   INFO,    stdout,user[], INFO [VTPie-Input] Load State...
[2026-12-09 09:50:02,328],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_STATE_FILE
[2026-12-09 09:50:02,328],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_STATE_FILE
[2026-12-09 09:50:02,329],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_STATE_FILE
[2026-12-09 09:50:02,329],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_STATE_FILE
[2026-12-09 09:50:02,400],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/AdapterTester' for server 'default-server'
[2026-12-09 09:50:03,056],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load FormatType...
[2026-12-09 09:50:03,057],   INFO,    stdout,user[], INFO [VTPie-Input] Load FormatType...
[2026-12-09 09:50:03,057],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_FORMAT_TYPE
[2026-12-09 09:50:03,057],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_FORMAT_TYPE
[2026-12-09 09:50:03,057],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_FORMAT_TYPE
[2026-12-09 09:50:03,057],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_FORMAT_TYPE
[2026-12-09 09:50:03,109],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load MessageType...
[2026-12-09 09:50:03,109],   INFO,    stdout,user[], INFO [VTPie-Input] Load MessageType...
[2026-12-09 09:50:03,109],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_MESSAGE_TYPE
[2026-12-09 09:50:03,109],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_MESSAGE_TYPE
[2026-12-09 09:50:03,110],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_MESSAGE_TYPE
[2026-12-09 09:50:03,110],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_MESSAGE_TYPE
[2026-12-09 09:50:03,140],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load Channel...
[2026-12-09 09:50:03,140],   INFO,    stdout,user[], INFO [VTPie-Input] Load Channel...
[2026-12-09 09:50:03,140],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Loading all channels ...
[2026-12-09 09:50:03,140],   INFO,    stdout,user[], INFO [VTPie-Input] Loading all channels ...
[2026-12-09 09:50:03,140],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_CHANNEL_NO_FILTER
[2026-12-09 09:50:03,140],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_CHANNEL_NO_FILTER
[2026-12-09 09:50:03,439],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'GestioneJobsForm' already exists in FormSet[language=en] - ignoring.
[2026-12-09 09:50:03,528],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load Channel Access Bridge...
[2026-12-09 09:50:03,528],   INFO,    stdout,user[], INFO [VTPie-Input] Load Channel Access Bridge...
[2026-12-09 09:50:03,529],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_CHANNEL_ACCESSBRIDGE
[2026-12-09 09:50:03,529],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_CHANNEL_ACCESSBRIDGE
[2026-12-09 09:50:03,529],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : INIT_GET_CHANNEL_ACCESSBRIDGE
[2026-12-09 09:50:03,529],   INFO,    stdout,user[], INFO [VTPie-Input] Query : INIT_GET_CHANNEL_ACCESSBRIDGE
[2026-12-09 09:50:03,567],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Load VT Table Name...
[2026-12-09 09:50:03,568],   INFO,    stdout,user[], INFO [VTPie-Input] Load VT Table Name...
[2026-12-09 09:50:03,568],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : GET_TABLES_NAME
[2026-12-09 09:50:03,568],   INFO,    stdout,user[], INFO [VTPie-Input] Query : GET_TABLES_NAME
[2026-12-09 09:50:03,568],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Query : GET_TABLES_NAME
[2026-12-09 09:50:03,568],   INFO,    stdout,user[], INFO [VTPie-Input] Query : GET_TABLES_NAME
[2026-12-09 09:50:03,967],   INFO,it.vtfinance.vtpie.tool.input.logger.Logger,user[], Started with DB Connection
[2026-12-09 09:50:03,967],   INFO,    stdout,user[], INFO [VTPie-Input] Started with DB Connection
[2026-12-09 09:50:03,968],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/vtpie-input' for server 'default-server'
[2026-12-09 09:50:04,937],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SearchOrigTrxForm' already exists in FormSet[language=en] - ignoring.
[2026-12-09 09:50:04,937],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SaveCommitForm' already exists in FormSet[language=en] - ignoring.
[2026-12-09 09:50:04,990],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SearchOrigTrxForm' already exists in FormSet[language=de] - ignoring.
[2026-12-09 09:50:04,991],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SaveCommitForm' already exists in FormSet[language=de] - ignoring.
[2026-12-09 09:50:05,002],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29SearchOrigTrxForm' already exists in FormSet[language=de] - ignoring.
[2026-12-09 09:50:05,002],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29SaveCommitForm' already exists in FormSet[language=de] - ignoring.
[2026-12-09 09:50:05,073],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SearchOrigTrxForm' already exists in FormSet[language=it] - ignoring.
[2026-12-09 09:50:05,074],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt56SaveCommitForm' already exists in FormSet[language=it] - ignoring.
[2026-12-09 09:50:05,081],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29SearchOrigTrxForm' already exists in FormSet[language=it] - ignoring.
[2026-12-09 09:50:05,082],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29SaveCommitForm' already exists in FormSet[language=it] - ignoring.
[2026-12-09 09:50:05,082],  ERROR,org.apache.commons.validator.FormSet,user[], Form 'initiationCamt29Form' already exists in FormSet[language=it] - ignoring.
[2026-12-09 09:50:05,115],   INFO,org.wildfly.extension.undertow,user[], WFLYUT0021: Registered web context: '/vtpiebanking' for server 'default-server'
[2026-12-09 09:50:06,188],   WARN,org.springframework.context.support.PostProcessorRegistrationDelegate$BeanPostProcessorChecker,user[], Bean 'jobRegistry' of type [org.springframework.batch.core.configuration.support.MapJobRegistry] is not eligible for getting processed by all BeanPostProcessors (for example: not eligible for auto-proxying). Is this bean getting eagerly injected/applied to a currently created BeanPostProcessor [org.springframework.batch.core.configuration.support.JobRegistryBeanPostProcessor#0]? Check the corresponding BeanPostProcessor declaration and its dependencies/advisors. If this bean does not have to be post-processed, declare it with ROLE_INFRASTRUCTURE.
[2026-12-09 09:50:09,958],   INFO,org.quartz.impl.StdSchedulerFactory,user[], Using default implementation for ThreadExecutor
[2026-12-09 09:50:10,018],   INFO,org.quartz.core.SchedulerSignalerImpl,user[], Initialized Scheduler Signaller of type: class org.quartz.core.SchedulerSignalerImpl
[2026-12-09 09:50:10,018],   INFO,org.quartz.core.QuartzScheduler,user[], Quartz Scheduler v2.5.1 created.
[2026-12-09 09:50:10,019],   INFO,org.quartz.plugins.xml.XMLSchedulingDataProcessorPlugin,user[], Registering Quartz Job Initialization Plug-in.
[2026-12-09 09:50:10,021],   INFO,org.quartz.plugins.management.ShutdownHookPlugin,user[], Registering Quartz shutdown hook.
[2026-12-09 09:50:10,022],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], Using db table-based data access locking (synchronization).
[2026-12-09 09:50:10,023],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], JobStoreTX initialized.
[2026-12-09 09:50:10,024],   INFO,org.quartz.core.QuartzScheduler,user[], Scheduler meta-data: Quartz Scheduler (v2.5.1) 'VtpieScheduler' with instanceId 'usgpetl6gst1796806209970'
  Scheduler class: 'org.quartz.core.QuartzScheduler' - running locally.
  NOT STARTED.
  Currently in standby mode.
  Number of jobs executed: 0
  Using thread pool 'org.quartz.simpl.SimpleThreadPool' - with 10 threads.
  Using job-store 'org.quartz.impl.jdbcjobstore.JobStoreTX' - which supports persistence. and is clustered.

[2026-12-09 09:50:10,024],   INFO,org.quartz.impl.StdSchedulerFactory,user[], Quartz scheduler 'VtpieScheduler' initialized from an externally provided properties instance.
[2026-12-09 09:50:10,024],   INFO,org.quartz.impl.StdSchedulerFactory,user[], Quartz scheduler version: 2.5.1
[2026-12-09 09:50:10,025],   INFO,org.quartz.core.QuartzScheduler,user[], JobFactory set to: org.springframework.scheduling.quartz.AdaptableJobFactory@58343a1e
[2026-12-09 09:50:10,059],   INFO,org.springframework.batch.core.repository.support.JobRepositoryFactoryBean,user[], No database type set, using meta data indicating: ORACLE
[2026-12-09 09:50:10,095],   INFO,org.springframework.batch.core.launch.support.TaskExecutorJobLauncher,user[], No TaskExecutor has been set, defaulting to synchronous executor.
[2026-12-09 09:50:10,360],   INFO,vtpieLogger,user[], Application started on bank : BE [BKAUATWWXXX] 
[2026-12-09 09:50:10,536],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_FILE - From 295806 to 295815
[2026-12-09 09:50:10,542],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_DISTINTE - From 9158542 to 9158551
[2026-12-09 09:50:10,547],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_DISPOSIZIONI - From 9037461179066 to 9037471179065
[2026-12-09 09:50:10,553],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_ORDINANTI - From 815156216 to 815186215
[2026-12-09 09:50:10,558],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_CONTROPARTI - From 2590288686 to 2590318685
[2026-12-09 09:50:10,563],  DEBUG,vtpieLogger,user[], Got Sequence VT_SEQ_PARTY_ID - From 836782775 to 836812774
[2026-12-09 09:50:10,567],  DEBUG,vtpieLogger,user[], Got Sequence SEQ_FILE_TECHNICAL_CODE - From 397273 to 397282
[2026-12-09 09:50:10,572],  DEBUG,vtpieLogger,user[], Got Sequence SEQ_BULK_TECHNICAL_CODE - From 1582401 to 1582450
[2026-12-09 09:50:10,577],  DEBUG,vtpieLogger,user[], Got Sequence SEQ_TRANSACTION_TECHNICAL_CODE - From 20115920 to 20116419
[2026-12-09 09:50:10,715],   INFO,vtpieLogger,user[], Init new cachableSvc
[2026-12-09 09:50:11,403],   INFO,vtpieLogger,user[], Unmarshalling succedeed from resource: file:/opt/jbossapps/vtsgpej01/module_path/system/layers/base/gpe/configuration/main/./statusControllerRules.xml. Action created: 16
[2026-12-09 09:50:11,487],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.ResourceLockInfo [host=null, referenced=null]] in files
[2026-12-09 09:50:11,488],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.SharableLockInfo [host=null, shared=false, count=1]] in bulks
[2026-12-09 09:50:11,489],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.ResourceLockInfo [host=null, referenced=null]] in payments
[2026-12-09 09:50:11,489],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.ResourceLockInfo [host=null, referenced=null]] in rmsgs
[2026-12-09 09:50:11,489],  DEBUG,vtpieLogger.cache,user[], create new cache slot mandates
[2026-12-09 09:50:11,489],   INFO,vtpieLogger.cache,user[], Stored new element sample [it.vtfinance.vtpie.commons.acl.ResourceLockInfo [host=null, referenced=null]] in mandates
[2026-12-09 09:50:11,608],   INFO,org.springframework.ws.soap.saaj.SaajSoapMessageFactory,user[], Creating SAAJ 1.3 MessageFactory with SOAP 1.1 Protocol
[2026-12-09 09:50:12,712],   INFO,vtpieLogger,user[], Param DEFAULT_BADGE retrieved from DB, value: 99741
[2026-12-09 09:50:12,717],   INFO,vtpieLogger,user[], Param DEFAULT_BRANCH retrieved from DB, value: 9216
[2026-12-09 09:50:13,062],   INFO,org.springframework.scheduling.quartz.SchedulerFactoryBean,user[], Starting Quartz Scheduler now
[2026-12-09 09:50:13,098],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], ClusterManager: detected 1 failed or restarted instances.
[2026-12-09 09:50:13,099],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], ClusterManager: Scanning for instance "usgpetl6gst1796805792137"'s failed in-progress jobs.
[2026-12-09 09:50:13,117],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], ClusterManager: ......Freed 1 acquired trigger(s).
[2026-12-09 09:50:13,213],   INFO,org.quartz.xml.XMLSchedulingDataProcessor,user[], Parsing XML file: vtpieJobs.xml with systemId: vtpieJobs.xml
[2026-12-09 09:50:13,227],   INFO,org.quartz.impl.jdbcjobstore.JobStoreTX,user[], Handling 2 trigger(s) that missed their scheduled fire-time.
[2026-12-09 09:50:13,240],  ERROR,org.quartz.plugins.xml.XMLSchedulingDataProcessorPlugin,user[], Error scheduling jobs: Encountered 1 validation exceptions.: org.quartz.xml.ValidationException: Encountered 1 validation exceptions.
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

[2026-12-09 09:50:13,242],   INFO,org.quartz.core.QuartzScheduler,user[], Scheduler VtpieScheduler_$_usgpetl6gst1796806209970 started.
[2026-12-09 09:50:13,303],  DEBUG,vtpieLogger,user[], Starting job BulkRejectedFileGenerator, GroupName VtpieFileOutputGroup, Job Name <BulkRejectedFileGeneratorJob>, Spring-batch = true
[2026-12-09 09:50:13,350],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'AccountInfoAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.AccountInfoAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/AccountInfoAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.BEAccountInfoAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,371],  DEBUG,vtpieLogger,user[], Starting job FileOutputAB_CORE_RMSG, GroupName VtpieFileOutputGroup, Job Name <FileOutputCOREBatchJob>, Spring-batch = true
[2026-12-09 09:50:13,484],  DEBUG,vtpieLogger,user[], Starting job InternalTransactionProcessing, GroupName VtpieGroup, Job Name <InternalTransactionProcessorJob>, Spring-batch = true
[2026-12-09 09:50:13,519],   INFO,vtpieLogger,user[], Adapters bean AccountInfoAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.BEAccountInfoAdapter
[2026-12-09 09:50:13,520],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'AccountDataServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.AccountDataServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/AccountDataServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.account.BEAccountDataServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,521],   INFO,vtpieLogger,user[], Adapters bean AccountDataServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.account.BEAccountDataServiceAdapter
[2026-12-09 09:50:13,521],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'CustomerDataServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.CustomerDataServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/CustomerDataServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.customer.BECustomerDataService; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,521],   INFO,vtpieLogger,user[], Adapters bean CustomerDataServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.customer.BECustomerDataService
[2026-12-09 09:50:13,522],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'CreditorDataServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.CreditorDataServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/CreditorDataServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.creditor.BECreditorDataServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,522],   INFO,vtpieLogger,user[], Adapters bean CreditorDataServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.creditor.BECreditorDataServiceAdapter
[2026-12-09 09:50:13,523],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'CustomerInfoAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.CustomerInfoAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/CustomerInfoAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.customerInfo.BECustomerInfoAdapterJDBC; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,527],   INFO,vtpieLogger,user[], Adapters bean CustomerInfoAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.customerInfo.BECustomerInfoAdapterJDBC
[2026-12-09 09:50:13,528],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'MandateManagementFeeServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.MandateManagementFeeServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/MandateManagementFeeServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.fee.BEMandateManagementFeeServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,527],  DEBUG,vtpieLogger,user[], Starting job FileOutputAB_CORE_DD, GroupName VtpieFileOutputGroup, Job Name <FileOutputCOREBatchJob>, Spring-batch = true
[2026-12-09 09:50:13,528],   INFO,vtpieLogger,user[], Adapters bean MandateManagementFeeServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.fee.BEMandateManagementFeeServiceAdapter
[2026-12-09 09:50:13,528],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'BookingServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.BookingServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/BookingServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.booking.BEBookingServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,529],   INFO,vtpieLogger,user[], Adapters bean BookingServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.booking.BEBookingServiceAdapter
[2026-12-09 09:50:13,529],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'AcquisizioneTrnAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.AcquisizioneTrnAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/AcquisizioneTrnAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.BEAcquisizioneTrnAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,535],   INFO,vtpieLogger,user[], Adapters bean AcquisizioneTrnAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.BEAcquisizioneTrnAdapter
[2026-12-09 09:50:13,536],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'DebtorProfilingConditionsServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.DebtorProfilingConditionsServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/DebtorProfilingConditionsServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.conditions.BEDebtorProfilingConditionsServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,536],   INFO,vtpieLogger,user[], Adapters bean DebtorProfilingConditionsServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.conditions.BEDebtorProfilingConditionsServiceAdapter
[2026-12-09 09:50:13,536],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'EmbargoFeedbackAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.EmbargoFeedbackAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/EmbargoFeedbackAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.BEEmbargoFeedbackLocalAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,537],   INFO,vtpieLogger,user[], Adapters bean EmbargoFeedbackAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.BEEmbargoFeedbackLocalAdapter
[2026-12-09 09:50:13,537],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'ServerInfoAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.network.ServerInfoAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/network/ServerInfoAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.network.BEWASServerInfoAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,581],   INFO,vtpieLogger,user[], Adapters bean ServerInfoAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.network.BEWASServerInfoAdapter
[2026-12-09 09:50:13,582],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'InterestRateAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.InterestRateAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/InterestRateAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.BEInterestRateAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,587],  DEBUG,vtpieLogger,user[], Starting job apcExportFileJob, GroupName VtpieGroup, Job Name <ApcExportFileJob>, Spring-batch = true
[2026-12-09 09:50:13,594],   INFO,vtpieLogger,user[], Adapters bean InterestRateAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.BEInterestRateAdapter
[2026-12-09 09:50:13,594],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'CreditorProfilingConditionServiceAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.CreditorProfilingConditionServiceAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/CreditorProfilingConditionServiceAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.services.conditions.BECreditorProfilingConditionServiceAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,595],   INFO,vtpieLogger,user[], Adapters bean CreditorProfilingConditionServiceAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.services.conditions.BECreditorProfilingConditionServiceAdapter
[2026-12-09 09:50:13,595],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'StandardConventionRule' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.rules.vtpie.StandardConventionRuleImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/rules/vtpie/StandardConventionRuleImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.rules.be.BEStandardConventionRule; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,596],   INFO,vtpieLogger,user[], Adapters bean StandardConventionRule configured successfully with class:it.vtfinance.vtpie.rules.be.BEStandardConventionRule
[2026-12-09 09:50:13,596],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'AccountMasterDataAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.AccountMasterDataAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/AccountMasterDataAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.accountMasterData.BEAccountMasterDataJDBCExt; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,597],   INFO,vtpieLogger,user[], Adapters bean AccountMasterDataAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.accountMasterData.BEAccountMasterDataJDBCExt
[2026-12-09 09:50:13,597],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'SwifnetSenderAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.be.swiftNet.sender.BESwiftNetSender; scope=; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in class path resource [it/vtfinance/vtpie/adapters/be/resources/spring-jms.xml]] with [Root bean: class=it.vtfinance.vtpie.adapters.vtpie.SwiftnetSenderImpl; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,597],   INFO,vtpieLogger,user[], Adapters bean SwifnetSenderAdapter configured successfully with class:it.vtfinance.vtpie.adapters.vtpie.SwiftnetSenderImpl
[2026-12-09 09:50:13,597],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'ProfilingAccountCreditorAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.be.profilingAccountCreditor.BEProfilingAccountCreditorAdapter; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersBE.jar/it/vtfinance/vtpie/adapters/be/profilingAccountCreditor/BEProfilingAccountCreditorAdapter.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.profilingAccountCreditor.BEProfilingAccountCreditorAdapterJDBC; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,598],   INFO,vtpieLogger,user[], Adapters bean ProfilingAccountCreditorAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.profilingAccountCreditor.BEProfilingAccountCreditorAdapterJDBC
[2026-12-09 09:50:13,598],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'FinancingAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.vtpie.FinancingAdapterImpl; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersVTPIE.jar/it/vtfinance/vtpie/adapters/vtpie/FinancingAdapterImpl.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.financingAdapter.BEFinancingAdapter; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,599],   INFO,vtpieLogger,user[], Adapters bean FinancingAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.financingAdapter.BEFinancingAdapter
[2026-12-09 09:50:13,599],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'ProfilingAccountDebtorAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.be.profilingAccountDebtor.BEProfilingAccountDebtorAdapter; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersBE.jar/it/vtfinance/vtpie/adapters/be/profilingAccountDebtor/BEProfilingAccountDebtorAdapter.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.profilingAccountDebtor.BEProfilingAccountDebtorAdapterGPX; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,599],   INFO,vtpieLogger,user[], Adapters bean ProfilingAccountDebtorAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.profilingAccountDebtor.BEProfilingAccountDebtorAdapterGPX
[2026-12-09 09:50:13,599],   INFO,org.springframework.beans.factory.support.DefaultListableBeanFactory,user[], Overriding bean definition for bean 'ProfilingCustomerAdapter' with a different definition: replacing [Generic bean: class=it.vtfinance.vtpie.adapters.be.profilingCustomer.BEProfilingCustomerAdapter; scope=singleton; abstract=false; lazyInit=true; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null; defined in VFS resource ["/content/gpe-ear.ear/AdaptersBE.jar/it/vtfinance/vtpie/adapters/be/profilingCustomer/BEProfilingCustomerAdapter.class"]] with [Root bean: class=it.vtfinance.vtpie.adapters.be.profilingCustomer.BEProfilingCustomerAdapterGPX; scope=; abstract=false; lazyInit=null; autowireMode=0; dependencyCheck=0; autowireCandidate=true; primary=false; fallback=false; factoryBeanName=null; factoryMethodName=null; initMethodNames=null; destroyMethodNames=null]
[2026-12-09 09:50:13,600],   INFO,vtpieLogger,user[], Adapters bean ProfilingCustomerAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.profilingCustomer.BEProfilingCustomerAdapterGPX
[2026-12-09 09:50:13,600],   INFO,vtpieLogger,user[], Adapters bean SironEmbargoAdapter configured successfully with class:it.vtfinance.vtpie.adapters.be.embargo.adapter.BEEmbargoSironAdapter
[2026-12-09 09:50:13,600],  DEBUG,vtpieLogger,user[], Reloading job 'RetryXmlFileGeneratorJob'...
[2026-12-09 09:50:13,604],   WARN,vtpieLogger,user[], Job 'RetryXmlFileGeneratorJob' is already configured.
[2026-12-09 09:50:13,604],  DEBUG,vtpieLogger,user[], Reloading job 'YearlyFeesGeneratorJob'...
[2026-12-09 09:50:13,606],   WARN,vtpieLogger,user[], Job 'YearlyFeesGeneratorJob' is already configured.
[2026-12-09 09:50:13,606],  DEBUG,vtpieLogger,user[], Reloading job 'sepaReachabilityAcquisitionJob'...
[2026-12-09 09:50:13,606],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_003_001_01_ISO'...
[2026-12-09 09:50:13,606],  DEBUG,vtpieLogger,user[], Reloading job 'bookingUpdaterJob'...
[2026-12-09 09:50:13,606],  DEBUG,vtpieLogger,user[], Reloading job 'GpxWeeklyReportFileTransferJob'...
[2026-12-09 09:50:13,608],   WARN,vtpieLogger,user[], Job 'GpxWeeklyReportFileTransferJob' is already configured.
[2026-12-09 09:50:13,608],  DEBUG,vtpieLogger,user[], Reloading job 'TaifPassiveRmsgSideFileJob'...
[2026-12-09 09:50:13,608],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_006_001_01_ISO'...
[2026-12-09 09:50:13,608],  DEBUG,vtpieLogger,user[], Reloading job 'AOSLatePresentationFeeGeneratorJob'...
[2026-12-09 09:50:13,608],  DEBUG,vtpieLogger,user[], Reloading job 'FailedTrxBulkNotificationJob'...
[2026-12-09 09:50:13,608],  DEBUG,vtpieLogger,user[], Reloading job 'EoniaJob'...
[2026-12-09 09:50:13,611],   WARN,vtpieLogger,user[], Job 'EoniaJob' is already configured.
[2026-12-09 09:50:13,611],  DEBUG,vtpieLogger,user[], Reloading job 'TaifValidationRmsgSideFileJob'...
[2026-12-09 09:50:13,611],  DEBUG,vtpieLogger,user[], Reloading job 'FileOutputB2BBatchJob'...
[2026-12-09 09:50:13,611],  DEBUG,vtpieLogger,user[], Reloading job 'IpceeFileGeneratorJob'...
[2026-12-09 09:50:13,613],   INFO,vtpieBatchLogger,user[], Starting spring batch FlowJob: [name=BulkRejectedFileGeneratorJob]
[2026-12-09 09:50:13,614],  DEBUG,adapterLogger,user[], Default parameter LOAD: N Y
[2026-12-09 09:50:13,633],   WARN,vtpieLogger,user[], Job 'IpceeFileGeneratorJob' is already configured.
[2026-12-09 09:50:13,634],  DEBUG,vtpieLogger,user[], Reloading job 'BranchEmailFileAcquisitionJob'...
[2026-12-09 09:50:13,634],  DEBUG,vtpieLogger,user[], Reloading job 'settlementAccountingResponseTaifJob'...
[2026-12-09 09:50:13,634],  DEBUG,vtpieLogger,user[], Reloading job 'SDD_ExceptionHandlingForcedActionSpringJob'...
[2026-12-09 09:50:13,636],   WARN,vtpieLogger,user[], Job 'SDD_ExceptionHandlingForcedActionSpringJob' is already configured.
[2026-12-09 09:50:13,637],  DEBUG,vtpieLogger,user[], Reloading job 'InternalTransactionProcessorJob'...
[2026-12-09 09:50:13,637],  DEBUG,vtpieLogger,user[], Reloading job 'FailedWorkflowProcessorSpringJob'...
[2026-12-09 09:50:13,637],  DEBUG,vtpieLogger,user[], Reloading job 'BulkProcessCloseJob'...
[2026-12-09 09:50:13,639],   WARN,vtpieLogger,user[], Job 'BulkProcessCloseJob' is already configured.
[2026-12-09 09:50:13,639],  DEBUG,vtpieLogger,user[], Reloading job 'valGenJob'...
[2026-12-09 09:50:13,641],  DEBUG,vtpieLogger,user[], Starting job AccompanyLetterBilateral, GroupName VtpieWorkflowGroups, Job Name <AccompanyLetterBilateralBanksJob>, Spring-batch = true
[2026-12-09 09:50:13,647],   WARN,vtpieLogger,user[], Job 'valGenJob' is already configured.
[2026-12-09 09:50:13,647],  DEBUG,vtpieLogger,user[], Reloading job 'RetryUnprocessedFilesJob'...
[2026-12-09 09:50:13,647],  DEBUG,vtpieLogger,user[], Reloading job 'DailyDirectDebitMovJob'...
[2026-12-09 09:50:13,648],   WARN,vtpieLogger,user[], Job 'DailyDirectDebitMovJob' is already configured.
[2026-12-09 09:50:13,649],  DEBUG,vtpieLogger,user[], Reloading job 'TablesCleanerJob'...
[2026-12-09 09:50:13,649],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_004_001_01_ISO'...
[2026-12-09 09:50:13,649],  DEBUG,vtpieLogger,user[], Reloading job 'AccompanyLetterBilateralBanksJob'...
[2026-12-09 09:50:13,649],  DEBUG,vtpieLogger,user[], Reloading job 'fileCleanerJob'...
[2026-12-09 09:50:13,649],  DEBUG,vtpieLogger,user[], Reloading job 'FileOutputCOREBatchJob'...
[2026-12-09 09:50:13,649],  DEBUG,vtpieLogger,user[], Reloading job 'returnFeeMonitoringNotificationSpringJob'...
[2026-12-09 09:50:13,649],  DEBUG,vtpieLogger,user[], Reloading job 'TaifFileOutputJob'...
[2026-12-09 09:50:13,649],  DEBUG,vtpieLogger,user[], Reloading job 'EstrJob'...
[2026-12-09 09:50:13,650],   WARN,vtpieLogger,user[], Job 'EstrJob' is already configured.
[2026-12-09 09:50:13,650],  DEBUG,vtpieLogger,user[], Reloading job 'ApcExportFileJob'...
[2026-12-09 09:50:13,651],  DEBUG,vtpieLogger,user[], Reloading job 'TaifFileGeneratorJob'...
[2026-12-09 09:50:13,651],  DEBUG,vtpieLogger,user[], Reloading job 'BulkRejectedFileGeneratorJob'...
[2026-12-09 09:50:13,651],  DEBUG,vtpieLogger,user[], Reloading job 'EventiAEAJob'...
[2026-12-09 09:50:13,652],   WARN,vtpieLogger,user[], Job 'EventiAEAJob' is already configured.
[2026-12-09 09:50:13,652],  DEBUG,vtpieLogger,user[], Reloading job 'DIRMAGenerationJob'...
[2026-12-09 09:50:13,654],   WARN,vtpieLogger,user[], Job 'DIRMAGenerationJob' is already configured.
[2026-12-09 09:50:13,654],  DEBUG,vtpieLogger,user[], Reloading job 'csaTransactionAggregatorJob'...
[2026-12-09 09:50:13,654],  DEBUG,vtpieLogger,user[], Reloading job 'CMTValidationMessagesJob'...
[2026-12-09 09:50:13,654],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PAIN_002_01_03_003_APC'...
[2026-12-09 09:50:13,654],  DEBUG,vtpieLogger,user[], Reloading job 'AOSTooLateDueDateFeeGeneratorJob'...
[2026-12-09 09:50:13,654],  DEBUG,vtpieLogger,user[], Reloading job 'ScadenziarioOpenerSpringJob'...
[2026-12-09 09:50:13,654],  DEBUG,vtpieLogger,user[], Reloading job 'VtpieTechQueriesJob'...
[2026-12-09 09:50:13,655],  DEBUG,vtpieLogger,user[], Reloading job 'goRmessageGeneratorSpringJob'...
[2026-12-09 09:50:13,655],  DEBUG,vtpieLogger,user[], Reloading job 'TaifActiveRmsgSideFileJob'...
[2026-12-09 09:50:13,655],  DEBUG,vtpieLogger,user[], Reloading job 'TaifActivePain002SideFileJob'...
[2026-12-09 09:50:13,655],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_007_001_01_ISO'...
[2026-12-09 09:50:13,655],  DEBUG,vtpieLogger,user[], Reloading job 'CSAValidationBulkEMailJob'...
[2026-12-09 09:50:13,655],  DEBUG,vtpieLogger,user[], Reloading job 'PartitioningAndStatisticsJob'...
[2026-12-09 09:50:13,655],  DEBUG,vtpieLogger,user[], Reloading job 'RmessageWaitingSpringJob'...
[2026-12-09 09:50:13,656],   WARN,vtpieLogger,user[], Job 'RmessageWaitingSpringJob' is already configured.
[2026-12-09 09:50:13,657],  DEBUG,vtpieLogger,user[], Reloading job 'EbaTrxTimeExpiredJob'...
[2026-12-09 09:50:13,657],  DEBUG,vtpieLogger,user[], Reloading job 'TaifDebtorSideFileJob'...
[2026-12-09 09:50:13,658],   WARN,vtpieLogger,user[], Job 'TaifDebtorSideFileJob' is already configured.
[2026-12-09 09:50:13,658],  DEBUG,vtpieLogger,user[], Reloading job 'StatisticsDailyJob'...
[2026-12-09 09:50:13,658],  DEBUG,vtpieLogger,user[], Reloading job 'YearlyFeeDetailsCheckerJob'...
[2026-12-09 09:50:13,659],   WARN,vtpieLogger,user[], Job 'YearlyFeeDetailsCheckerJob' is already configured.
[2026-12-09 09:50:13,660],  DEBUG,vtpieLogger,user[], Reloading job 'RecoverBulksInErrorSpringJob'...
[2026-12-09 09:50:13,660],  DEBUG,vtpieLogger,user[], Reloading job 'acquisitionIkpJob'...
[2026-12-09 09:50:13,660],  DEBUG,vtpieLogger,user[], Reloading job 'FileOutputCOR1BatchJob'...
[2026-12-09 09:50:13,660],  DEBUG,vtpieLogger,user[], Reloading job 'BookingResponseSpringJob'...
[2026-12-09 09:50:13,661],   WARN,vtpieLogger,user[], Job 'BookingResponseSpringJob' is already configured.
[2026-12-09 09:50:13,662],  DEBUG,vtpieLogger,user[], Reloading job 'xmlFileGeneratorSpringJob_PACS_002_001_02_ISO'...
[2026-12-09 09:50:13,662],  DEBUG,vtpieLogger,user[], Reloading job 'ValidationMessagesSpringJob'...
[2026-12-09 09:50:13,663],   WARN,vtpieLogger,user[], Job 'ValidationMessagesSpringJob' is already configured.
[2026-12-09 09:50:13,663],  DEBUG,vtpieLogger,user[], Reloading job 'SuspendedTransactionNotificationSpringJob'...
[2026-12-09 09:50:13,663],  DEBUG,vtpieLogger,user[], Reloading job 'FileSystemScanner'...
[2026-12-09 09:50:13,663],  DEBUG,vtpieLogger,user[], Reloading job 'ABChannelScanner'...
[2026-12-09 09:50:13,664],  DEBUG,vtpieLogger,user[], Reloading job 'SddOutputSpringJob'...
[2026-12-09 09:50:13,666],   WARN,vtpieLogger,user[], Job 'SddOutputSpringJob' is already configured.
[2026-12-09 09:50:13,666],  DEBUG,vtpieLogger,user[], Reloading job 'EmbargoResponseSpringJob'...
[2026-12-09 09:50:13,667],   WARN,vtpieLogger,user[], Job 'EmbargoResponseSpringJob' is already configured.
[2026-12-09 09:50:13,667],  DEBUG,vtpieLogger,user[], Reloading job 'ContingencyPacs2ToCSIJob'...
[2026-12-09 09:50:13,669],   WARN,vtpieLogger,user[], Job 'ContingencyPacs2ToCSIJob' is already configured.
[2026-12-09 09:50:13,669],  DEBUG,vtpieLogger,user[], Reloading job 'FlatFileGeneratorJob'...
[2026-12-09 09:50:13,671],   WARN,vtpieLogger,user[], Job 'FlatFileGeneratorJob' is already configured.
[2026-12-09 09:50:13,671],  DEBUG,vtpieLogger,user[], Reloading job 'jobExecutionMonitorSpringJob'...
[2026-12-09 09:50:13,671],  DEBUG,vtpieLogger,user[], Reloading job 'RecoverCredClearingPaymentInErrorSpringJob'...
[2026-12-09 09:50:13,671],  DEBUG,vtpieLogger,user[], Reloading job 'CalculateSTPMonitoringJob'...
[2026-12-09 09:50:13,671],  DEBUG,vtpieLogger,user[], Reloading job 'sepaReachabilityFileDeployerJob'...
[2026-12-09 09:50:13,671],  DEBUG,vtpieLogger,user[], Reloading job 'acquisizioneBicPlusIbanJob'...
[2026-12-09 09:50:13,671],  DEBUG,vtpieLogger,user[], Reloading job 'UpdatePain002Job'...
[2026-12-09 09:50:13,671],  DEBUG,vtpieLogger,user[], Reloading job 'FileOutputBatchJob'...
[2026-12-09 09:50:13,671],  DEBUG,vtpieLogger,user[], Reloading job 'TaifCreditorSideFileJob'...
[2026-12-09 09:50:13,673],   WARN,vtpieLogger,user[], Job 'TaifCreditorSideFileJob' is already configured.
[2026-12-09 09:50:13,673],   INFO,vtpieLogger,user[], GPE START UP >> Spring context initialized
[2026-12-09 09:50:13,673],   INFO,vtpieLogger,user[], GPE START UP >> Check Parameter START_GPE_JBOSS
[2026-12-09 09:50:13,677],   INFO,vtpieLogger,user[], Param START_GPE_JBOSS retrieved from DB, value: Y
[2026-12-09 09:50:13,677],  DEBUG,vtpieLogger,user[], VTPConfig >> loading all property files.
[2026-12-09 09:50:13,683],   INFO,vtpieLogger,user[], GPE START UP >> Property files initialized.
[2026-12-09 09:50:13,683],   INFO,vtpieLogger,user[], GPE START UP >> Loading character conversion table.
[2026-12-09 09:50:13,699],  DEBUG,vtpieLogger,user[], Starting job FlatFileGeneratorJOB, GroupName VtpieGroup, Job Name <FlatFileGeneratorJob>, Spring-batch = true
[2026-12-09 09:50:14,009],   INFO,org.springframework.batch.core.launch.support.TaskExecutorJobLauncher,user[], Job: [FlowJob: [name=BulkRejectedFileGeneratorJob]] launched with the following parameters: [{'jobName':'{value=BulkRejectedFileGeneratorJob, type=class java.lang.String, identifying=true}','currTime':'{value=1796806213305, type=class java.lang.Long, identifying=true}'}]

[2026-12-09 09:50:22,484],  ERROR,vtpieLogger,user[], GPE START UP >> Error in check for job execution pending: Failed to deserialize object
[2026-12-09 09:50:22,485],  DEBUG,vtpieLogger,user[], GPE START UP >> Loading listeners
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener ABContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileNotificationContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileOutputContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileSystemContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOBulkContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOFileStandardContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOFileUrgentiContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GONotificaEventiContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOPaymentContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOStandardContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOStoricoCanaliContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GOUrgentiContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GoRmessageGeneratorContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener MessageFromEbaContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener MessageToEbaContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener MessaggiOutputContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener NotificationManagerContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener PmgContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener TaifTaskContainer is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerBG is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerCZ is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerE2 is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerHU is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerLT is active.
[2026-12-09 09:50:22,494],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerRO is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerSI is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerSK is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener BEIpceeContainerV2 is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironB2bInBlockContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironB2bInReleaseContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironB2bOutBlockContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironB2bOutReleaseContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironCoreInBlockContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironCoreInReleaseContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironCoreOutBlockContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironCoreOutReleaseContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironLateOutBlockContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener EmbargoSironLateOutReleaseContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileOutputContainerAPC is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileOutputContainerGPY is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener FileOutputContainerIPCEE is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener SwiftNetContainer is active.
[2026-12-09 09:50:22,495],   INFO,vtpieLogger,user[], GPE START UP >> Loading listeners. This listener GONotificaAzioniContainer is active.
[2026-12-09 09:50:22,524],   WARN,vtpieLogger,user[], ABContainer Started
[2026-12-09 09:50:22,535],   WARN,vtpieLogger,user[], FileNotificationContainer Started
[2026-12-09 09:50:22,549],   WARN,vtpieLogger,user[], FileOutputContainer Started
[2026-12-09 09:50:22,550],   WARN,vtpieLogger,user[], FileSystemContainer Started
[2026-12-09 09:50:22,551],   WARN,vtpieLogger,user[], GOBulkContainer Started
[2026-12-09 09:50:22,557],   WARN,vtpieLogger,user[], GOFileStandardContainer Started
[2026-12-09 09:50:22,563],   WARN,vtpieLogger,user[], GOFileUrgentiContainer Started
[2026-12-09 09:50:22,563],   WARN,vtpieLogger,user[], GONotificaEventiContainer Started
[2026-12-09 09:50:22,572],   INFO,org.springframework.batch.core.job.SimpleStepHandler,user[], Executing step: [EmbargoResponseStep]
[2026-12-09 09:50:22,584],   WARN,vtpieLogger,user[], GOPaymentContainer Started
[2026-12-09 09:50:22,593],   WARN,vtpieLogger,user[], GOStandardContainer Started
[2026-12-09 09:50:22,595],   WARN,vtpieLogger,user[], GOStoricoCanaliContainer Started
[2026-12-09 09:50:22,603],   WARN,vtpieLogger,user[], GOUrgentiContainer Started
[2026-12-09 09:50:22,606],  DEBUG,vtpieLogger,user[], Path normalization: from [/mnt/data/jbossapps/vtsgpej01/log/batch/] to [/mnt/data/jbossapps/vtsgpej01/log/batch/]
[2026-12-09 09:50:22,606],  DEBUG,vtpieLogger,user[], EmbargoResponseJob START
[2026-12-09 09:50:22,606],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob START
[2026-12-09 09:50:22,612],   WARN,vtpieLogger,user[], GoRmessageGeneratorContainer Started
[2026-12-09 09:50:22,613],   WARN,vtpieLogger,user[], MessageFromEbaContainer Started
[2026-12-09 09:50:22,617],  DEBUG,performanceLogger,user[], ; 1796806222617 ; START ; FILL_INTERNAL_BUFFER ;
[2026-12-09 09:50:22,617],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - nextBlock START - blockSize=10
[2026-12-09 09:50:22,617],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - nextBlock START - blockSize=10
[2026-12-09 09:50:22,617],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - open cursor on database
[2026-12-09 09:50:22,617],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - open cursor on database
[2026-12-09 09:50:22,618],  DEBUG,vtpieLogger,user[], Gets Embargo Return, Open Cursor
[2026-12-09 09:50:22,628],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - open cursor on database
[2026-12-09 09:50:22,628],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - open cursor on database
[2026-12-09 09:50:22,628],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - no more rows on database to process
[2026-12-09 09:50:22,628],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - no more rows on database to process
[2026-12-09 09:50:22,628],  DEBUG,vtpieLogger,user[], EmbargoResponseJob - nextBlock END - workers.size=0
[2026-12-09 09:50:22,628],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob - nextBlock END - workers.size=0
[2026-12-09 09:50:22,628],   INFO,vtpieLogger,user[], No more workers to retrieve. IsSupplierEmpty true
[2026-12-09 09:50:22,628],  DEBUG,performanceLogger,user[], ; 1796806222628 ; END ; FILL_INTERNAL_BUFFER ;
[2026-12-09 09:50:22,628],   INFO,vtpieLogger,user[], There are no works to schedule. End.
[2026-12-09 09:50:22,629],  DEBUG,vtpieLogger,user[], Batch Executor : Ok
[2026-12-09 09:50:22,629],  DEBUG,vtpieBatchLogger,user[], Batch Executor : Ok
[2026-12-09 09:50:22,629],  DEBUG,vtpieLogger,user[], EmbargoResponseJob END
[2026-12-09 09:50:22,629],  DEBUG,vtpieBatchLogger,user[], EmbargoResponseJob END
[2026-12-09 09:50:22,637],   INFO,org.springframework.batch.core.step.AbstractStep,user[], Step: [EmbargoResponseStep] executed in 64ms
[2026-12-09 09:50:22,644],   WARN,vtpieLogger,user[], MessageToEbaContainer Started
[2026-12-09 09:50:22,644],   WARN,vtpieLogger,user[], MessaggiOutputContainer Started
[2026-12-09 09:50:22,645],   WARN,vtpieLogger,user[], NotificationManagerContainer Started
[2026-12-09 09:50:22,655],   WARN,vtpieLogger,user[], PmgContainer Started
[2026-12-09 09:50:22,662],   WARN,vtpieLogger,user[], TaifTaskContainer Started
[2026-12-09 09:50:22,666],   WARN,vtpieLogger,user[], BEIpceeContainerBG Started
[2026-12-09 09:50:22,672],   INFO,org.springframework.batch.core.launch.support.TaskExecutorJobLauncher,user[], Job: [FlowJob: [name=EmbargoResponseSpringJob]] completed with the following parameters: [{'jobName':'{value=EmbargoResponseSpringJob, type=class java.lang.String, identifying=true}','currTime':'{value=1796806222023, type=class java.lang.Long, identifying=true}'}] and the following status: [COMPLETED] in 264ms
[2026-12-09 09:50:22,674],   WARN,vtpieLogger,user[], BEIpceeContainerCZ Started
[2026-12-09 09:50:22,678],   WARN,vtpieLogger,user[], BEIpceeContainerE2 Started
[2026-12-09 09:50:22,681],   WARN,vtpieLogger,user[], BEIpceeContainerHU Started
[2026-12-09 09:50:22,698],   WARN,vtpieLogger,user[], BEIpceeContainerLT Started
[2026-12-09 09:50:22,704],   WARN,vtpieLogger,user[], BEIpceeContainerRO Started
[2026-12-09 09:50:22,709],   WARN,vtpieLogger,user[], BEIpceeContainerSI Started
[2026-12-09 09:50:22,722],   WARN,vtpieLogger,user[], BEIpceeContainerSK Started
[2026-12-09 09:50:22,727],   WARN,vtpieLogger,user[], BEIpceeContainerV2 Started
[2026-12-09 09:50:22,743],   WARN,vtpieLogger,user[], EmbargoContainer Started
[2026-12-09 09:50:22,743],   WARN,vtpieLogger,user[], EmbargoSironB2bInBlockContainer Started
[2026-12-09 09:50:22,747],   WARN,vtpieLogger,user[], EmbargoSironB2bInReleaseContainer Started
[2026-12-09 09:50:22,751],   WARN,vtpieLogger,user[], EmbargoSironB2bOutBlockContainer Started
[2026-12-09 09:50:22,751],   WARN,vtpieLogger,user[], EmbargoSironB2bOutReleaseContainer Started
[2026-12-09 09:50:22,758],   WARN,vtpieLogger,user[], EmbargoSironCoreInBlockContainer Started
[2026-12-09 09:50:22,759],   WARN,vtpieLogger,user[], EmbargoSironCoreInReleaseContainer Started
[2026-12-09 09:50:22,759],   WARN,vtpieLogger,user[], EmbargoSironCoreOutBlockContainer Started
[2026-12-09 09:50:22,760],   WARN,vtpieLogger,user[], EmbargoSironCoreOutReleaseContainer Started
[2026-12-09 09:50:22,761],   WARN,vtpieLogger,user[], EmbargoSironLateOutBlockContainer Started
[2026-12-09 09:50:22,762],   WARN,vtpieLogger,user[], EmbargoSironLateOutReleaseContainer Started
[2026-12-09 09:50:22,768],   WARN,vtpieLogger,user[], FileOutputContainerAPC Started
[2026-12-09 09:50:22,774],   WARN,vtpieLogger,user[], FileOutputContainerGPY Started
[2026-12-09 09:50:22,778],   WARN,vtpieLogger,user[], FileOutputContainerIPCEE Started
[2026-12-09 09:50:22,780],   WARN,vtpieLogger,user[], SwiftNetContainer Started
[2026-12-09 09:50:22,798],   WARN,vtpieLogger,user[], GONotificaAzioniContainer Started
[2026-12-09 09:50:22,799],   INFO,vtpieLogger,user[], GPE START UP >> Listeners loaded
[2026-12-09 09:50:22,799],   INFO,vtpieLogger,user[], GPE START UP >> Node Info initialization.
[2026-12-09 09:50:22,799],   INFO,vtpieLogger,user[], GPE START UP >> Node Info usgpetl6gst
[2026-12-09 09:50:22,802],   INFO,vtpieLogger.cache,user[], Lookup for session in session :  MISS
[2026-12-09 09:50:22,802],   INFO,vtpieLogger,user[], GPE START UP >> Trying to create new cluster session...
[2026-12-09 09:50:22,810],   INFO,vtpieLogger,user[], SessionManager >> Created new Session [Id: ef7c7fec-0ee0-4382-9b0b-4f3a5ba5c24d]
[2026-12-09 09:50:22,810],   INFO,vtpieLogger.cache,user[], Stored new element session [it.vtfinance.vtpie.commons.dto.Session@1e663e78] in session
[2026-12-09 09:50:22,813],   INFO,vtpieLogger,user[], GPE START UP >> Black Bic loading.
[2026-12-09 09:50:23,384],   INFO,vtpieLogger,user[], >> GPE START UP Application process ended.
[2026-12-09 09:50:23,555],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "gpeservices.ear" (runtime-name : "gpeservices.ear")
[2026-12-09 09:50:23,555],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "workmanager-ra.rar" (runtime-name : "workmanager-ra.rar")
[2026-12-09 09:50:23,555],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "wmq.jakarta.jmsra.rar" (runtime-name : "wmq.jakarta.jmsra.rar")
[2026-12-09 09:50:23,555],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "gpe-ear.ear" (runtime-name : "gpe-ear.ear")
[2026-12-09 09:50:23,555],   INFO,org.jboss.as.server,user[], WFLYSRV0010: Deployed "XA-GPY.ear" (runtime-name : "XA-GPY.ear")
[2026-12-09 09:50:23,684],   INFO,org.jboss.as.server,user[], WFLYSRV0212: Resuming server
[2026-12-09 09:50:23,691],   INFO,org.jboss.as,user[], WFLYSRV0060: Http management interface listening on http://127.0.0.1:14364/management
[2026-12-09 09:50:23,691],   INFO,org.jboss.as,user[], WFLYSRV0051: Admin console listening on http://127.0.0.1:14364
[2026-12-09 09:50:23,703],   INFO,org.jboss.as,user[], WFLYSRV0025: JBoss EAP 8.1 Update 9.0 (WildFly Core 27.1.20.Final-redhat-00001) started in 45504ms - Started 3599 of 3803 services (494 services are lazy, passive or on-demand) - Server configuration file in use: standalone.xml