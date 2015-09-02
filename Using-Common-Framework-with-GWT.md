Because some of our utilities use GWT as a user interface, the common framework plays nicely with GWT.  
You can use anything in any package under soleng.framework.core from GWT clients if you do the following:

Edit pom.xml. 

In addition to the normal common-framework <dependency>, you also need a second common-framework dependency that specifies <classifier>sources</classifier>. 

For example: 

    <dependency>
    <groupId>com.blackducksoftware.soleng</groupId>
    <artifactId>common-framework</artifactId>
    <version>1.5.0</version>
    </dependency>
     <!-- also need the common-framework sources for the GWT-client code -->
    <dependency>
    <groupId>com.blackducksoftware.soleng</groupId>
    <artifactId>common-framework</artifactId>
    <version>1.5.0</version>
    <classifier>sources</classifier>  <!-- THIS GETS THE SOURCE CODE -->
    </dependency>

Edit your .gwt.xml file and add:

    <!--  Common Framework -->
    <inherits name='com.blackducksoftware.tools.commonframework.core'/>