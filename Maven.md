## Introduction

  Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.

  Maven addresses two aspects of building software: first, it describes how software is built, and second, it describes its dependencies. An XML file describes the software project being built, its dependencies on other external modules and components, the build order, directories, and required plug-ins. It comes with pre-defined targets for performing certain well-defined tasks such as compilation of code and its packaging.

  When you converts your Java project into maven project or creates a new maven project it generates a "pom.xml" file. Structure of pom.xml file looks like:


  <project>
    <!-- model version is always 4.0.0 for Maven 2.x POMs -->
      <modelVersion>4.0.0</modelVersion>
  
    <!-- project coordinates, i.e. a group of values which
       uniquely identify this project -->
  
    <groupId>com.mycompany.app</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0</version>

    <!-- library dependencies -->
  
    <dependencies>
      <dependency>
    
        <!-- coordinates of the required library -->
      
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
         <version>3.8.1</version>
      
        <!-- this dependency is only used for running and compiling tests -->
      
        <scope>test</scope>
      
      </dependency>
    </dependencies>
  </project>

  Maven uses the concept of <dependency> which has the following attributes.
     
     <dependency>
        <groupId>orgnization/company name</groupId>
        <artifactId>project name</artifactId>
         <version>version ID</version>
     </dependency>

  which helps to download third party .jar/.war files, required for our project. When we add any dependency in pom.xml file maven automatically downloads the .jar/.war files over the internet, and stores it in a local repository. It minimizes the task of manually adding jar files t our project.

## Advantages

* Making the build process easy
* Providing a uniform build system
* Providing quality project information
* Providing guidelines for best practices development
* Allowing transparent migration to new features