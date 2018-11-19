## Issue
Sometimes is necessary or you can need some classes but only for tests, and you do not want to include the dependency (for example because you also distribute the tests as library)

## Solution
Since v1.1.0 you can copy this classes using the same configuration but changing the goal to **copy-test-classes**.
Example:
```xml
(...)
<build>
   <plugins>
      (...)
      <plugin>
         <groupId>org.bytemechanics.maven</groupId>
         <artifactId>copyclasses-maven-plugin</artifactId>
         <version>0.1.0-SNAPSHOT</version>
         <executions>
            <execution>
               <goals>
                  <goal>copy-test-classes</goal>
               </goals>
               <configuration>
                  <copies>
                     <copy>
                        <artifact>[source-groupId]:[source-artifactId]:[source-version]</artifact>
                        <classes>
                           <class>[cannonical-name-of-origin-source. Example:org.bytemechanics.commons.functional.LambdaUnchecker]</class>
                           (...)
                        </classes>
                        <fromPackage>[package-segment-to-replace. Example: org.bytemechanics.commons]</fromPackage>
                        <toPackage>[package-segment-to-replace. Example: org.bytemechanics.standalone.ignite.internal.commons]</toPackage>
                     </copy>
                  </copies>
               </configuration>
            </execution>
         </executions>
      </plugin>
      (...)
   </plugins>
</build>
(...)
```
