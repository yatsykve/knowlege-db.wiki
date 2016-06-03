## Deploy war into Tomcat

1. Add tomcat plugin into your `pom.xml`  

    ```
    <plugin>
      <groupId>org.apache.tomcat.maven</groupId>
      <artifactId>tomcat7-maven-plugin</artifactId>
      <version>2.2</version>
      <configuration>
        <path>/${project.artifactId}</path>
        <update>true</update>
        <url>http://localhost:8080/manager/text</url>
        <username>tomcat</username>
        <password>tomcatuser</password>
      </configuration>
    </plugin>
    ```

1. Configure user rights in the `tomcat-user.xml` which is in the `tomcat -> conf` folder.

    ```
    <role rolename="tomcat" />
    <role rolename="manager-gui" />
    <role rolename="manager-script" />
    <role rolename="admin-gui" />
    <user username="tomcat" password="tomcatuser" 
          roles="tomcat,manager-gui,admin-gui,manager-script" />
    ```

1. You can deploy the war by running the following maven goals:

    `mvn tomcat7:deploy`, `mvn tomcat7:redeploy`

1. More details of the [Apache Tomcat Maven Plugin](http://tomcat.apache.org/maven-plugin-2.2/)