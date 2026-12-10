if (JavaVersion.current().java8Compatible || !JavaVersion.current().java6Compatible) {
	throw new GradleException("The build script must be run with JDK 1.6 or 1.7")
}
buildscript {
	repositories {
		maven {
			credentials { 
				username = "${mavenUser}" 
				password = "${mavenPassword}" 
			}
			url "http://nexus.internal.unicreditgroup.eu:8081/nexus/content/groups/public"
		}
	}
}

ext.releaseDir = new File(buildDir, 'release')

loadGPEConfiguration()

apply from: 'versioner.gradle'

allprojects {
	apply plugin: 'project-report'
	apply plugin: XmlValidatorPlugin
	group = 'it.vtfinance.vtpie'
	version = versionInfo.version + "." + versionInfo.revision
}

// Dependencies of this task defined later
task release

subprojects {
	if (project.name != 'sql' && project.name != 'properties') {
		apply plugin: 'java', to: project
		apply plugin: 'idea', to: project
		apply plugin: 'eclipse', to: project

		repositories {
			maven {
				credentials  { 
                username = "${mavenUser}" 
                password = "${mavenPassword}" 
            }
				url "http://nexus.internal.unicreditgroup.eu:8081/nexus/content/groups/public"
			}
		}

		configurations {
			provided
		}

		sourceSets {
			main { compileClasspath += configurations.provided }
			test { 
				compileClasspath += configurations.provided
				runtimeClasspath += configurations.provided
			}
		}

		compileJava {
			sourceCompatibility = 1.6
			targetCompatibility = 1.6

			/* Tell Gradle that it must use the IBM java compiler */
			options.fork = true
			options.forkOptions.executable = javaHome + '/bin/javac';

			/* GG ENSURE Proper Encoding under Linux */
			options.encoding = 'ISO-8859-1'

			build.dependsOn += validateXml
		}

		test {
			systemProperties(project.rootProject.ext.testProperties)
		}

		jar {
			manifest {
				attributes("Application-Name": "GPE",
					"Implementation-Title": project.name,
					"Implementation-Version": version)
			}
		}

		validate {
			dtd(publicId: '-//ibatis.apache.org//DTD SQL Map 2.0//EN', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/ibatis-2.3.4.734.jar', resource: '/com/ibatis/sqlmap/engine/builder/xml/sql-map-2.1.dtd'))
			dtd(publicId: '-//iBATIS.com//DTD SQL Map 2.0//EN', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/ibatis-2.3.4.734.jar', resource: '/com/ibatis/sqlmap/engine/builder/xml/sql-map-2.dtd'))
			dtd(publicId: '-//ibatis.apache.org//DTD SQL Map Config 2.0//EN', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/ibatis-2.3.4.734.jar', resource: '/com/ibatis/sqlmap/engine/builder/xml/sql-map-config-2.dtd'))
			dtd(publicId: '-//mybatis.org//DTD Config 3.0//EN', resource: rootProject.jarUrl.url(file: 'vtpiebanking/WebContent/WEB-INF/lib/mybatis-3.0.2.jar', resource: '/org/apache/ibatis/builder/xml/mybatis-3-config.dtd'))
			dtd(publicId: '-//mybatis.org//DTD Mapper 3.0//EN', resource: rootProject.jarUrl.url(file: 'vtpiebanking/WebContent/WEB-INF/lib/mybatis-3.0.2.jar', resource: '/org/apache/ibatis/builder/xml/mybatis-3-mapper.dtd'))
			dtd(publicId: '-//ibatis.apache.org//DTD DAO Configuration 2.0//EN', resource: rootProject.jarUrl.url(file: 'vtpiebanking/WebContent/WEB-INF/lib/ibatis-dao-2.jar', resource: '/com/ibatis/dao/engine/builder/xml/dao-2.dtd'))
			dtd(publicId: '-//Apache Software Foundation//DTD Apache iBATIS Ibator Configuration 1.0//EN', resource: rootProject.file('commons/src/main/java/it/vtfinance/vtpie/commons/resources/ibatis/config/ibator-config_1_0.dtd'))
			dtd(publicId: '-//Apache Software Foundation//DTD Abator for iBATIS Configuration 1.0//EN', resource: rootProject.file('commons/src/main/java/it/vtfinance/vtpie/commons/resources/ibatis/config/abator-config_1_0.dtd'))
			dtd(publicId: '-//GPE//Workflows//EN', resource: rootProject.file('mlp/src/main/java/it/vtfinance/vtpie/mlp/resources/osWorkflow/workflows.dtd'))
			dtd(publicId: '-//OpenSymphony Group//DTD OSWorkflow 2.8//EN', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/osworkflow-2.8.0.jar', resource: '/META-INF/workflow_2_8.dtd'))
			dtd(publicId: '-//JIBX//DTD BEAN 2.0//EN', resource: rootProject.file('operation-manager/src/main/java/it/vtfinance/vtpie/go/resources/jibx/binding.dtd'))
			dtd(publicId: '-//SPRING//DTD BEAN//EN', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/spring-2.5.6.jar', resource: '/org/springframework/beans/factory/xml/spring-beans.dtd'))
			dtd(publicId: '-//SPRING//DTD BEAN 2.0//EN', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/spring-2.5.6.jar', resource: '/org/springframework/beans/factory/xml/spring-beans-2.0.dtd'))
			xsd(systemId: 'http://www.springframework.org/schema/beans/spring-beans-2.5.xsd', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/spring-2.5.6.jar', resource: '/org/springframework/beans/factory/xml/spring-beans-2.5.xsd'))
			xsd(systemId: 'http://www.springframework.org/schema/beans/spring-beans-2.0.xsd', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/spring-2.5.6.jar', resource: '/org/springframework/beans/factory/xml/spring-beans-2.0.xsd'))
			xsd(systemId: 'http://www.springframework.org/schema/context/spring-context-2.5.xsd', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/spring-2.5.6.jar', resource: '/org/springframework/context/config/spring-context-2.5.xsd'))
			xsd(systemId: 'http://www.springframework.org/schema/tx/spring-tx-2.5.xsd', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/spring-2.5.6.jar', resource: '/org/springframework/transaction/config/spring-tx-2.5.xsd'))
			xsd(systemId: 'http://www.springframework.org/schema/util/spring-util-2.5.xsd', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/spring-2.5.6.jar', resource: '/org/springframework/beans/factory/xml/spring-util-2.5.xsd'))
			xsd(systemId: 'http://www.springframework.org/schema/aop/spring-aop-2.5.xsd', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/spring-2.5.6.jar', resource: '/org/springframework/aop/config/spring-aop-2.5.xsd'))
			xsd(systemId: 'http://www.springframework.org/schema/batch/spring-batch.xsd', resource: rootProject.jarUrl.url(file: 'gpe-ear/lib/spring-batch-core-2.1.9.RELEASE.jar', resource: '/org/springframework/batch/core/configuration/xml/spring-batch-2.1.xsd'))
			xsd(systemId: 'it/vtfinance/vtpie/commons/resources/cache/ehcache.xsd', resource: rootProject.file('commons/src/main/java/it/vtfinance/vtpie/commons/resources/cache/ehcache.xsd'))
			xsd(systemId: 'http://java.sun.com/xml/ns/javaee/ejb-jar_3_0.xsd', resource: rootProject.jarUrl.url(file: wasRuntime.filter( { File f -> f.name == 'com.ibm.ws.admin.client_7.0.0.jar' })[0], resource: '/ejb-jar_3_0.xsd'))
			xsd(systemId: 'http://java.sun.com/xml/ns/j2ee/ejb-jar_2_1.xsd', resource: rootProject.jarUrl.url(file: wasRuntime.filter( { File f -> f.name == 'com.ibm.ws.admin.client_7.0.0.jar' })[0], resource: '/ejb-jar_2_1.xsd'))
			xsd(systemId: 'http://www.w3.org/2001/xml.xsd', resource: rootProject.jarUrl.url(file: wasRuntime.filter( { File f -> f.name == 'com.ibm.ws.admin.client_7.0.0.jar' })[0], resource: '/xml.xsd'))
		}

		afterEvaluate { project ->
			if (project.plugins.hasPlugin('war')) {
				dependencies {
					providedCompile fileTree(dir: './WS-EXT-LIBS/provided', include: '*.jar')
					providedCompile wasRuntime
				}
				eclipse.classpath.plusConfigurations += configurations.providedCompile
				idea.module.scopes.PROVIDED.plus += [ configurations.providedCompile ]
			} else {
				dependencies {
					provided fileTree(dir: './WS-EXT-LIBS/provided', include: '*.jar')
					provided wasRuntime
				}
				eclipse.classpath.plusConfigurations += configurations.provided
				idea.module.scopes.PROVIDED.plus += [ configurations.provided ]
			}
			dependencies {
				testCompile fileTree(dir: './WS-EXT-LIBS/test', include: '*.jar', exclude: 'junit*')
				testCompile 'junit:junit:4.11'
			}
		}
	}

	afterEvaluate { project ->
		if (project.tasks.findByPath("integrationTest")) {
			rootProject.release.dependsOn project.integrationTest
		}
	}
}

task wrapper(type: Wrapper) {
	gradleVersion = '2.0'
}

task clean(type: Delete) {
	delete buildDir
}

String getOptionalPathProperty(Properties props, String propertyName) {
	String path = props.getProperty(propertyName)
	if (path == null || "".equals(path.trim())) {
		return null
	}
	if(! file(path).exists()) {
		throw new GradleException("Property '${propertyName}' refers to the directory '${path}' that does not exist")
	}
	return path
}

void loadGPEConfiguration() {
	File propFile = file('gpe.build.properties')
	if(! propFile.exists()) {
		throw new GradleException("Missing GPE build properties file: ${propFile.name}.")
	}

	Properties props = new Properties()
	propFile.withInputStream {
		InputStream is -> props.load(is)
	}

	String wasInstallPath = getOptionalPathProperty(props, 'gpe.was.install.path')
	String javaHome = getOptionalPathProperty(props, 'gpe.java.home')
	String wasLibs = getOptionalPathProperty(props, 'gpe.was.libs')

	if (wasInstallPath == null && (javaHome == null || wasLibs == null)) {
		throw new GradleException("GPE build properties file missing gpe.was.install.path, gpe.java.home or gpe.was.libs")
	}

	if (wasInstallPath != null) {
		project.ext.javaHome = wasInstallPath + '/java'
		project.ext.wasRuntime = fileTree(dir: wasInstallPath, 
			includes: [
				'lib/j2ee.jar',
				'plugins/com.ibm.ws.prereq.commonj-twm.jar',
				'runtimes/com.ibm.ws.ejb.thinclient_7.0.0.jar',
				'runtimes/com.ibm.jaxws.thinclient_7.0.0.jar',
				'runtimes/com.ibm.ws.admin.client_7.0.0.jar',
				'plugins/com.ibm.ws.runtime.jar'
			]
		)
		project.ext.wasInstallPath = wasInstallPath
		project.ext.wasProfile = props.getProperty('gpe.was.profile')
		project.ext.wasCell = props.getProperty('gpe.was.cell')
		project.ext.wasNode = props.getProperty('gpe.was.node')
		project.ext.wasServer = props.getProperty('gpe.was.server')
		project.ext.wasAppName = props.getProperty('gpe.was.app.name')
	} else {
		project.ext.javaHome = javaHome
		project.ext.wasRuntime = fileTree(dir: wasLibs, includes: ['**/*.jar'])
	}

	project.ext.testProperties = [ \
		'gpe.dbms.url': props.getProperty('gpe.dbms.url'), \
		'gpe.dbms.user': props.getProperty('gpe.dbms.user'), \
		'gpe.dbms.password': props.getProperty('gpe.dbms.password')  \
	]

	if ((project.ext.testProperties['gpe.dbms.url'] == null) ||
		(project.ext.testProperties['gpe.dbms.user'] == null) ||
		(project.ext.testProperties['gpe.dbms.password'] == null)) {
		throw new GradleException("GPE build properties file must specify gpe.dbms.url, gpe.dbms.user and gpe.dbms.password (see gpe.build.properties.example)")
	}

	println("> Java home: ${project.ext.javaHome}")
}
