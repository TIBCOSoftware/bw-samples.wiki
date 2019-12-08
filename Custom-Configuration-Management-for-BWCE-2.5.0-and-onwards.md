# Connecting to a custom config management Server in BWCE 2.5.0 and onwards
Open the Bussiness Works (BW) studio. Go to File and select the plug-in project from the list. Provide it a suitable name e.g. **com.tibco.custom.configuration.management** in this case. After the project is created successfully, right-click on the src folder of the project to create a new package e.g. com.tibco.custom.configuration.management and right-click on this package to create a new Java class e.g. **GetPropertyValues**. 

[[Structure.PNG]]

Import **com.tibco.bw.runtime.customProps** package in this class and implement the custom config management by implementing the interface **ExternalApplicationProperties** provided in this package. The implementation of custom configuration management should register an OSGi service implementing the ExternalApplicationProperties interface. The interface has a method **getExternalApplicationProperties()** of return type Map<String, String> that should return the properties and their corresponding values fetched from the custom configuration management server. In the sample, the declarative OSGi service uses the **com.tibco.custom.configuration.management/OSGI-INF/customAppProps.xml** file.

[[osgi.png]]

Following is a code snippet of the implementation of a custom configuration management server from the provided sample.

```java
 public class GetPropertyValues implements ExternalApplicationProperties {
    private final Logger logger = LoggerFactory.getLogger(CONFIG_MANAGEMENT_LOGGER);
    @Override
    public Map<String, String> getExternalApplicationProperties(String appName) {
        Map<String, String> valueMap = new HashMap<>();
        try {
            getPropValues(valueMap);
        } catch (Exception e) {
            logger.error("Application Prop updated" + e.getMessage());
        }
        return valueMap;
    }
    private Map<String, String> getPropValues(Map<String, String> valueMap)
            throws Exception {
        try {
            Properties props = new Properties();
            try (InputStream configFile = GetPropertyValues.class.getResourceAsStream("/resources/config.properties")) {
                props.load(configFile);
            } catch (IOException ex) {
                logger.error("Could not read properties from the config file due to error: " + ex);;
            }
            @SuppressWarnings("unchecked")
            Enumeration<String> enums = (Enumeration<String>) props.propertyNames();
            while (enums.hasMoreElements()) {
                String key = enums.nextElement();
                String value = props.getProperty(key);
                valueMap.put(key, value);
            }
        } catch (Throwable e) {
            throw new Exception("Failed to load properties from the config property file.", e);
        }
        return valueMap;
    }
}
```

In the sample, the key value map returned by the method **getExternalApplicationProperties()** are retrived from **com.tibco.custom.configuration.management/resources/config.properties** file.

Export the project as a plug-in by right-clicking on com.tibco.custom.configuration.management and selecting Export > Plug-in Development > Deployable plug-ins and fragments.

In the Export wizard, ensure the "com.tibco.custom.configuration.management" project is selected, and specify a location to export the plug-in. Get the JAR file from the specified location in the plugins folder and place the JAR in **TIBCO_HOME/bwce/2.5/docker/resources/addons/jars** folder of the BWCE installation.

While deploying the sample application, make sure to set the value of the property **bw.application.config.management.type** same as the value of the property **"external.config"** of OSGi service, as mentioned in the com.tibco.custom.configuration.management/OSGI-INF/customAppProps.xml file.
* While deploying the application in the studio, set the property as a VM argument.
* For docker, set the property using the following syntax : 

         **-e BW_JAVA_OPTS="-Dbw.application.config.management.type=custom"**

**Note:** Migrating from BWCE-2.4.5 to BWCE-2.5.0 will require the user to follow the new template for connecting to a custom configuration management server. The implementation for fetching the values of the desired properties and putting these values in the valueMap<String, string> should now be placed under the getPropValues() method as shown in this sample. The tmpMap in the earlier implementation now refers to the valueMap and serves the same purpose. 