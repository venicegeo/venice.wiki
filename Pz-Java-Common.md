## Pz-JobCommon

The Job Common (or Java Common) project is a Java library that contains various useful utility classes and serializable models that are used commonly throughout the Java applications in the Piazza Core.

### Maven Artifact

For instructions on how to include this library in your Java project, through Maven, please see the [Repo Documentation](https://github.com/venicegeo/pz-jobcommon/). This contains all information needed to connect to the Piazza S3 Maven repository and include the Common library as a dependency in your `pom.xml` file.

### Spring Beans

The `pz-jobcommon` project contains a variety of Spring Beans that are used to wrap core Piazza services, such as the Logger or UUIDGen, in order to provide a handy Java API for interactions that conform to Spring standards.

*IMPORTANT*: `PiazzaLogger` and `UUIDFactory` are created with `@Component` annotations, and can thus be `@Autowired` into your classes as normal. However, since these Beans are defined in an external project (`pz-jobcommon`) then one slight change to your project annotation must be made to your Application file:

```
@SpringBootApplication
@ComponentScan({ "MY_NAMESPACE, util" })
public class Application extends SpringBootServletInitializer {
```

In the above syntax, the `@ComponentScan()` annotation was added. This is required in order to tell Spring to search for `@Components` in additional namespaces to your own. In this case, we are telling Spring to look in the `MY_NAMESPACE` package, which is a placeholder for your projects own namespace (such as `gateway` or `jobmanager`) -- this will ensure your own project Components get picked up. Additionally, we tell Spring to look for Components in the `util` namespace which is defined in the `pz-jobcommon` project and contains the `PiazzaLogger` and `UUIDFactory` classes. 

The above lines are required because, if not specified, Spring would only look for Components in the default project namespaces (represented by the placeholder `MY_NAMESPACE`) and would not find the components located in the `util` package, and thus you would receive errors when attempting to Autowire something like the `PiazzaLogger`.

#### PiazzaLogger


#### UUID Gen

### Other Utilities/Factories

#### Kafka Producers and Consumers

#### Kafka Message Creation

### Models