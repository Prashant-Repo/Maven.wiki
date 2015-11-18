Maven(Build Automation tool)
############################


Installing Maven
-----------------

[root@buildserver ~]# yum -y install maven


[root@buildserver ~]# mvn -version
Apache Maven 3.1.1 (NON-CANONICAL_2015-03-16_14-07_mockbuild; 2015-03-16 07:07:43-0700)
Maven home: /usr/share/maven
Java version: 1.7.0_75, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-1.7.0-openjdk-1.7.0.75-2.5.4.2.fc20.x86_64/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "3.18.9-100.fc20.x86_64", arch: "amd64", family: "unix"

Maven Directory Structure(https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
-------------------------

src/main/java (Maven looks inside this directory for any source code)


[root@buildserver workspace]# cat maven-hello-world/src/main/java/HelloWorld.java 
package com.example.maven;
public class HelloWorld {
   public static void main(String[] args) {
       System.out.println("Hello World");
   }
}


[root@buildserver workspace]# cat maven-hello-world/pom.xml 
<project>
    <modelVersion>4.0.0</modelVersion>  # For Maven2 and 3 this is required
    <artifactId>maven-hello-world</artifactId> 
    <groupId>com.example.maven</groupId>
    <version>1.0</version>
    <packaging>jar</packaging>
</project>

**By Default packaging element is jar



[root@buildserver maven-hello-world]# mvn package
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building maven-hello-world 1.0
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-hello-world ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /root/workspace/maven-hello-world/src/main/resources
[INFO] 
[INFO] --- maven-compiler-plugin:2.5.1:compile (default-compile) @ maven-hello-world ---
[WARNING] File encoding has not been set, using platform encoding UTF-8, i.e. build is platform dependent!
[INFO] Compiling 1 source file to /root/workspace/maven-hello-world/target/classes
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ maven-hello-world ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /root/workspace/maven-hello-world/src/test/resources
[INFO] 
[INFO] --- maven-compiler-plugin:2.5.1:testCompile (default-testCompile) @ maven-hello-world ---
[INFO] No sources to compile
[INFO] 
[INFO] --- maven-surefire-plugin:2.12.4:test (default-test) @ maven-hello-world ---
[INFO] No tests to run.
[INFO] 
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ maven-hello-world ---
[INFO] Building jar: /root/workspace/maven-hello-world/target/maven-hello-world-1.0.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 3.033s
[INFO] Finished at: Sun Nov 15 11:49:21 PST 2015
[INFO] Final Memory: 11M/106M
[INFO] ------------------------------------------------------------------------

It's not recommended to change the standard directory layout,but if we want to change then inside pom.xml

<build>
<sourceDirectory>src/mynewdir/java</sourceDirectory>
<directory>mynewtarget</directory>
</build>

So now its going to save jars inside /root/workspace/maven-hello-world1/mynewtarget/maven-hello-world1-1.0.jar


[root@buildserver maven-hello-world1]# mvn package
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building maven-hello-world1 1.0
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-hello-world1 ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] Copying 0 resource
[INFO] 
[INFO] --- maven-compiler-plugin:2.5.1:compile (default-compile) @ maven-hello-world1 ---
[INFO] No sources to compile
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ maven-hello-world1 ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] Copying 0 resource
[INFO] 
[INFO] --- maven-compiler-plugin:2.5.1:testCompile (default-testCompile) @ maven-hello-world1 ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-surefire-plugin:2.12.4:test (default-test) @ maven-hello-world1 ---
[INFO] 
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ maven-hello-world1 ---
[INFO] Building jar: /root/workspace/maven-hello-world1/mynewtarget/maven-hello-world1-1.0.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1.281s
[INFO] Finished at: Sun Nov 15 12:30:30 PST 2015
[INFO] Final Memory: 9M/102M
[INFO] ------------------------------------------------------------------------

 
	
Parent POM/Super POM

/usr/share/java/maven/maven-model-builder.jar

To extract a jar file

jar xf maven-model-builder.jar

and then inside org/apache/maven/model/pom-4.0.0.xml

    <directory>${project.basedir}/target</directory>
    <outputDirectory>${project.build.directory}/classes</outputDirectory>
    <finalName>${project.artifactId}-${project.version}</finalName>
    <testOutputDirectory>${project.build.directory}/test-classes</testOutputDirectory>
    <sourceDirectory>${project.basedir}/src/main/java</sourceDirectory>
    <scriptSourceDirectory>${project.basedir}/src/main/scripts</scriptSourceDirectory>
    <testSourceDirectory>${project.basedir}/src/test/java</testSourceDirectory>



[root@buildserver maven-hello-world1]# mvn help:effective-pom  (To see the effective POM)
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building maven-hello-world1 1.0
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-help-plugin:2.2:effective-pom (default-cli) @ maven-hello-world1 ---
[INFO] 
Effective POMs, after inheritance, interpolation, and profiles are applied:

<!-- ====================================================================== -->
<!--                                                                        -->
<!-- Generated by Maven Help Plugin on 2015-11-15T12:47:37                  -->
<!-- See: http://maven.apache.org/plugins/maven-help-plugin/                -->
<!--                                                                        -->
<!-- ====================================================================== -->

<!-- ====================================================================== -->
<!--                                                                        -->
<!-- Effective POM for project                                              -->
<!-- 'com.example.maven:maven-hello-world1:jar:1.0'                         -->
<!--                                                                        -->
<!-- ====================================================================== -->


To have one pom inherit from other pom

<parent>
<artifactId> </artifactId>
<groupId></groupId> --> remove this from child pom
<version></version> --> remove this from child pom	
</parent>


and then run mvn install (It will take parent pom and put in our local repo)

[root@buildserver repository]# pwd
/root/.m2/repository


Profiles(So that we can deploy in different environment(DEV/QA/PRD)
--------


  <profiles>
  <profile>
  <id>PRD</id>
  <build>
  <directory>/root/workspace/maven-hello-world1/newtarget</directory>
  </build>
  </profile>
  </profiles>



[root@buildserver maven-hello-world1]# mvn -PPRD package
[INFO] Scanning for projects...
[INFO]                                                          

               
[INFO] ------------------------------------------------------------------------
[INFO] Building maven-hello-world1 1.0
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-hello-world1 ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] Copying 0 resource
[INFO] 
[INFO] --- maven-compiler-plugin:2.5.1:compile (default-compile) @ maven-hello-world1 ---
[INFO] No sources to compile
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ maven-hello-world1 ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] Copying 0 resource
[INFO] 
[INFO] --- maven-compiler-plugin:2.5.1:testCompile (default-testCompile) @ maven-hello-world1 ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-surefire-plugin:2.12.4:test (default-test) @ maven-hello-world1 ---
[INFO] 
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ maven-hello-world1 ---
[INFO] Building jar: /root/workspace/maven-hello-world1/newtarget/maven-hello-world1-1.0.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1.219s
[INFO] Finished at: Sun Nov 15 13:10:31 PST 2015
[INFO] Final Memory: 9M/102M
[INFO] ------------------------------------------------------------------------


Also if we dont want to specify this value manually

export PACKAGE_ENV=PRD (in /etc/profile)

  <id>PRD</id>
  <activation>
  <property>
  <name>env.PACKAGE_ENV</name>
  <value>PRD</value>
  </property>
  </activation>
  <build>
  <directory>/root/workspace/maven-hello-world1/newtarget</directory>
  </build>



Archetype Plugin(Pre-build templates)
------------------------------------- 

[root@buildserver workspace]# mvn archetype:generate



Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): 689: 
Choose org.apache.maven.archetypes:maven-archetype-quickstart version: 
1: 1.0-alpha-1
2: 1.0-alpha-2
3: 1.0-alpha-3
4: 1.0-alpha-4
5: 1.0
6: 1.1
Choose a number: 6: 6
Define value for property 'groupId': : com.example.maven
Define value for property 'artifactId': : maven-new-world          
Define value for property 'version':  1.0-SNAPSHOT: : 1.0
Define value for property 'package':  com.example.maven: : 
Confirm properties configuration:
groupId: com.example.maven
artifactId: maven-new-world
version: 1.0
package: com.example.maven
 Y: : Y
[INFO] ----------------------------------------------------------------------------
[INFO] Using following parameters for creating project from Old (1.x) Archetype: maven-archetype-quickstart:1.1
[INFO] ----------------------------------------------------------------------------
[INFO] Parameter: groupId, Value: com.example.maven
[INFO] Parameter: packageName, Value: com.example.maven
[INFO] Parameter: package, Value: com.example.maven
[INFO] Parameter: artifactId, Value: maven-new-world
[INFO] Parameter: basedir, Value: /root/workspace
[INFO] Parameter: version, Value: 1.0
[INFO] project created from Old (1.x) Archetype in dir: /root/workspace/maven-new-world
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1:08.212s
[INFO] Finished at: Sun Nov 15 13:30:00 PST 2015
[INFO] Final Memory: 13M/172M
[INFO] ------------------------------------------------------------------------
[root@buildserver workspace]# pwd
/root/workspace
[root@buildserver workspace]# ls
maven-hello-world  maven-hello-world1  maven-new-world


Dependency Management
---------------------

[root@buildserver maven-new-world]# mvn dependency:copy-dependencies  # Pull down all dependencies and copy it in our local repo


Transitive Dependencies
-----------------------
http://search.maven.org/#artifactdetails|junit|junit|4.12|jar

  <dependencies>
        <dependency>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest-core</artifactId>
            <version>1.3</version>
        </dependency>
    </dependencies>

[root@buildserver maven-new-world]# mvn help:effective-pom


  <repositories>
    <repository>
      <snapshots>
        <enabled>false</enabled>
      </snapshots>
      <id>central</id>
      <name>Central Repository</name>
      <url>http://repo.maven.apache.org/maven2</url>
    </repository>
  </repositories>
  <pluginRepositories>
    <pluginRepository>
      <releases>
        <updatePolicy>never</updatePolicy>
      </releases>
      <snapshots>
        <enabled>false</enabled>
      </snapshots>
      <id>central</id>
      <name>Central Repository</name>
      <url>http://repo.maven.apache.org/maven2</url>
    </pluginRepository>
  </pluginRepositories>


Remote Repositories
-------------------

/etc/maven/settings.xml(To add remote repository)
 
<profiles>
  <profile>
      <id>spring_remote</id>
      <repositories>
        <repository>
          <id>spring_repository</id>
          <url>http://repo.spring.io/release</url>
        </repository>
      </repositories>
    </profile>
</profiles>

  <activeProfiles>
    <activeProfile>spring_remote</activeProfile>
    </activeProfiles>


Dependency Scope (Default Scope is Compile) 
----------------

  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>3.8.1</version>
      <scope>test</scope>     --> So it's only required during test phase
    </dependency>
  </dependencies>
</project>


Maven LifeCycle(Phases)
-----------------------

[root@buildserver maven-new-world]# mvn help:describe -Dcmd=clean
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building maven-new-world 1.0
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-help-plugin:2.2:describe (default-cli) @ maven-new-world ---
[INFO] 'clean' is a lifecycle with the following phases: 
* pre-clean: Not defined
* clean: org.apache.maven.plugins:maven-clean-plugin:2.5:clean
* post-clean: Not defined

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 11.861s
[INFO] Finished at: Wed Nov 18 09:49:00 PST 2015
[INFO] Final Memory: 9M/60M
[INFO] ------------------------------------------------------------------------


[root@buildserver maven-new-world]# mvn help:describe -Dcmd=deploy (Default lifecycle has 23 phases)
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building maven-new-world 1.0
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-help-plugin:2.2:describe (default-cli) @ maven-new-world ---
[INFO] 'deploy' is a phase corresponding to this plugin:
org.apache.maven.plugins:maven-deploy-plugin:2.7:deploy

It is a part of the lifecycle for the POM packaging 'jar'. This lifecycle includes the following phases:
* validate: Not defined
* initialize: Not defined
* generate-sources: Not defined
* process-sources: Not defined
* generate-resources: Not defined
* process-resources: org.apache.maven.plugins:maven-resources-plugin:2.6:resources
* compile: org.apache.maven.plugins:maven-compiler-plugin:2.5.1:compile
* process-classes: Not defined
* generate-test-sources: Not defined
* process-test-sources: Not defined
* generate-test-resources: Not defined
* process-test-resources: org.apache.maven.plugins:maven-resources-plugin:2.6:testResources
* test-compile: org.apache.maven.plugins:maven-compiler-plugin:2.5.1:testCompile
* process-test-classes: Not defined
* test: org.apache.maven.plugins:maven-surefire-plugin:2.12.4:test
* prepare-package: Not defined
* package: org.apache.maven.plugins:maven-jar-plugin:2.4:jar
* pre-integration-test: Not defined
* integration-test: Not defined
* post-integration-test: Not defined
* verify: Not defined
* install: org.apache.maven.plugins:maven-install-plugin:2.4:install
* deploy: org.apache.maven.plugins:maven-deploy-plugin:2.7:deploy

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 2.131s
[INFO] Finished at: Wed Nov 18 09:51:48 PST 2015
[INFO] Final Memory: 9M/102M
[INFO] ------------------------------------------------------------------------


[root@buildserver maven-new-world]# mvn help:describe -Dplugin=compiler
