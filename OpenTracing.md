# Using a custom OpenTracing compliant tracer

BW 6.5.0 and BWCE 2.4.0 have added support for the OpenTracing standard. They currently ship with the Jaeger Client library. It is possible to use any supported tracer with the Engine.

Clone the Plugin Project from https://github.com/TIBCOSoftware/bw-samples/tree/master/Open%20API/Open%20Tracing

The Project contains two Java Source files:
* Activator.java
* CustomTracingService.java

It also contains a lib folder to place the additional jar files required for your tracer. Here is an example how the lib folder looks for the Jaeger Client libraries

[[Jaeger.png]]

## Adding Files to the Classpath
Copy any jar files you have to the lib folder and add them to the classpath by double clicking the MANIFEST.MF file and choosing the Runtime tab in the Editor. Next Click on add and select the *individual* files under the lib folder.

[[AddJars.png]]

You may also import the dependencies directly from the BW Runtime Platform if they exist. For example the slf4j jars are already present and imported via MANIFEST entries instead of adding the jar in the lib folder.

[[Manifest.png]]

## Writing Java Code
Edit the CustomTracingService.java file to implement the method 
```java 
public Tracer getTracer(String applicationName) {
    // TODO Auto-generated method stub
    return null;
}
```
> Note that you MUST return a unique tracer for every application

For example here is how the JaegerTracer might be implemented:

```java
public class JaegerTracingService implements OpenTracingService {
	
	static private ConcurrentHashMap<String,Tracer> tracerMap = new ConcurrentHashMap<String,Tracer>();
	private static final Logger        logger      = LoggerFactory.getLogger(JaegerTracingService.class);

	@Override
	public Tracer getTracer(String applicationName) {
		Tracer tracer = tracerMap.get(applicationName);
		if(tracer == null){
		    tracer = initializeTracer(applicationName);
			tracerMap.put(applicationName, tracer);
		}
		return tracer;
	}

	private Tracer initializeTracer(String applicationName) {
		if(logger.isInfoEnabled()){
			StringBuilder loggerString = new StringBuilder();
			loggerString.append("Configuration for Open Tracing : \n"
					+"JAEGER_AGENT_HOST :  "+ReporterConfiguration.fromEnv().getSenderConfiguration().getAgentHost()+"   \n"
					+"JAEGER_AGENT_PORT :  "+ReporterConfiguration.fromEnv().getSenderConfiguration().getAgentPort()+"   \n"
					+"JAEGER_AUTH_TOKEN :  "+ReporterConfiguration.fromEnv().getSenderConfiguration().getAuthToken()+"   \n"
					+"JAEGER_USER :  "+ReporterConfiguration.fromEnv().getSenderConfiguration().getAuthUsername()+"   \n"
					+"JAEGER_REPORTER_FLUSH_INTERVAL :  "+ReporterConfiguration.fromEnv().getFlushIntervalMs()+"   \n"
					+"JAEGER_REPORTER_MAX_QUEUE_SIZE :  "+ReporterConfiguration.fromEnv().getMaxQueueSize()+"   \n"
					+"JAEGER_REPORTER_LOG_SPANS :  "+ReporterConfiguration.fromEnv().getLogSpans()+"   \n"
					+"JAEGER_ENDPOINT :  "+ReporterConfiguration.fromEnv().getSenderConfiguration().getEndpoint()+"   \n"
					+"JAEGER_SAMPLER_PARAM :  "+SamplerConfiguration.fromEnv().getParam()+"   \n"
					+"JAEGER_SAMPLER_TYPE :  "+SamplerConfiguration.fromEnv().getType()+"   \n"
			        +"JAEGER_SAMPLER_MANAGER_HOST_PORT :  "+SamplerConfiguration.fromEnv().getManagerHostPort());
			logger.info(loggerString.toString());
		}
		return new Configuration(applicationName)
				.withReporter(ReporterConfiguration.fromEnv())
				.withSampler(SamplerConfiguration.fromEnv())
				.withCodec(CodecConfiguration.fromEnv()).getTracer();
	}
```
## Building the OSGI Plugin
Once the code is complete you can export the jar using the Export Wizard and selecting Deployable Plug-ins and Fragments
[[Export.png]]

Place the Exported Jar in the BW_HOME/bw/6.5/system/shared folder. Also delete the com.tibco.bw.tpcl.jaeger_1.x folder which will delete the Jaeger implementation. Only a single implementation of the tracer can exist in an AppNode or BWCE Container.
For BWCE you can add this jar as any other jar in the addons folder. You may alter the buildpack or docker setup.sh script to delete the Jaeger folder or unzip the bwce-runtime.zip and delete the jaeger folder.
