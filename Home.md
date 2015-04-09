# spring-hotconf
The project aim is provide a library for Spring allowing to change internal web app configuration through a SSH connection.

## Setup ##

### Maven configuration ###
    <dependency>
      <groupId>com.github.gmousset</groupId>
      <artifactId>spring-hotconf</artifactId>
      <version>1.0.0</version>
    </dependency>

### Spring configuration ###
The configuration is very simple. 

In your `@Configuration` file:

- Add `@EnableHotConfiguration` to activate spring-hotconf
- Create a `HotConfBootstrap` bean
	- Set a username and a password for the SSH access
	- Set a listening port for SSH server


That's all.

Example:

	@Configuration
	@ComponentScan(basePackages = "com.github.gm.hotconf.test.web.service")
	@EnableHotConfiguration
	public class AppConfig {

		@Bean
		public HotConfBootstrap getCrashShell() {
			final HotConfBootstrap swb = new HotConfBootstrap();
			swb.setUsername("admin");
			swb.setPassword("password");
			swb.setSshPort("2200");
			return swb;
		}	
	}

### Usage ###


#### Configurable Properties ####

You can make a property configurable by adding `@HotConfigurableProperty` annotation.

Example:

	@Service
	public class MyService implement Service {
		
		@HotConfigurableProperty("prop.email")
		private String email;
		
		/*
		 * ...
		 */
	}

The parameter is optional, it allows to specify a name for the property.
If it is not set, the name will be *springBeanName.propertyName* (eg: *myService.email*).

If the property is initialized with an `@Value` annotation, the name will be the same without the __${}__.

Example:

	@Service
	public class MyService implement Service {
		
		@HotConfigurableProperty
		@Value("${prop.email}")
		private String email;
		
		/*
		 * ...
		 */
	}

#### Hooks ####

##### Before/After hooks #####

A hook method can be called before or after a property value modification.
Any method without parameter can be a hook if you annotate it with `@HotConfigurationHookBefore` or `@HotConfigurationHookAfter`.

Example:

	@HotConfigurationHookBefore(value = "prop.email")
	public void hookBeforeForPropEmail() {
		makeSomeTreatementsBeforeUpdate();
	}
	
	@HotConfigurationHookAfter(value = "prop.email")
	public void hookBeforeForPropEmail() {
		makeSomeTreatementsAfterUpdate();
	}

##### Priority #####

Many hooks methods can be executed on the same property update.
To control the execution order, you can set a priority.
The highest priorized hook is executed firstly.

	@HotConfigurationHookAfter(value = "prop.email", priority = 3)
	public void hookBeforeForPropEmailProp3() {
		// ...
	}

	@HotConfigurationHookAfter(value = "prop.email", priority = 2)
	public void hookBeforeForPropEmailProp2() {
		// ...
	}

	@HotConfigurationHookAfter(value = "prop.email", priority = 1)
	public void hookBeforeForPropEmailProp1() {
		// ...
	}
	

#### Hot configuration ####