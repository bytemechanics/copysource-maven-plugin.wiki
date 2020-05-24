## Issue
By default the downloaded source code comes from **sources** classifier but maybe in some cases its necessary to get the source from another classifier, for example from **test-sources** in order to copy a test source class.

## Solution
Since v1.3.0 you can copy this classes using other classifiers just adding at the end of the Maven coordinate.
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
                        <artifact>[source-groupId]:[source-artifactId]:[source-version]:[classifier]</artifact>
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
