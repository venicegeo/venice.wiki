## Profiles

For those creating core Piazza components as Java Spring applications, this wiki describes the recommended approach for handling with different application settings for production vs. local development. Spring provides a very useful way for managing application profiles which lends itself perfectly to our needs. 

Browse over the following two Spring documentation pages which set up our scenario quite easily for us:

* [Spring Profiles](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-profiles.html)
* [Externalized Configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html)

## The Setup

Your application should define the `src/main/java/resources` folder. Inside this folder should contain at least two files: 
   * `application.properties`: This defines your default application properties. This is useful for property values that will be unchanged throughout each environment. In this default properties file, you can also use this for your local development settings and insert in host names such as `localhost` for resources. 
   * `application-{profile name}.properties` such as `application-cf.properties`. This should define actual production instance host names and other production settings (such as setting flags to disable debugging). This file needs only to override properties defined in the default `application.properties` file that need to change. Properties that should not change do not need to be re-defined here.

For example, your `application.properties` might look like this:

```
kafka.host=localhost
kafka.port=9092
```

In this default profile, you can define the `kafka.host` property as `localhost` to develop using your local version of Kafka.

Next, the `application-cf.properties` would look like this:

```
# Just an example host. Don't actually try this.
kafka.host=kafka.cf.piazzageo.io
```

Note how we override the `kafka.host` property as defined in the default properties file. Also, note how we do *not* override the `kafka.port` property. In this case, the value from the default `application.properties` would then be read - let's assume this is correct for the `cf` profile, too, so there's no need to override.

## Further Local Development

In the above examples, we defined a `default` profile in the `application.properties` file which is used for standard properties and for some local development properties. We also defined a `cf` profile in the `application-cf.properties` file, which will contain properties that are relevant to Cloud Foundry deployments. 

Now, for example, let's say there's a parameter for `kafka.host` that we want to set on our own machines, that is even more specific to our local development - and we don't want to put it in even the `default` configuration file. In this case, you can just set the command line arguments, or environment variable flags in your local system in order to set these values. Using command line arguments or environment variable flags will override *any* configuration setting defined in *either* properties file. In this way, you can for example, reference your own local Vagrant box that no one else has access to. 

```
mvn spring-boot:run --kafka.host=my.local.vagrant.box
```

## Connecting to Cloud Foundry

Now that you have your profiles set up, you'll need to tell Cloud Foundry to load the appropriate profile. This is as simple as setting up an environment variable on the Cloud Foundry machine. You'll simply set the `spring.profiles.active` variable to `cf`. This will ensure that the `cf` properties file is loaded. *Important* that you set this environment variable before you start your application. 

If you're using the Cloud Foundry `manifest.yml` then this is easily set as:

```
  env:
  	spring.profiles.active: cf
```