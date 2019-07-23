### Adding the dependency

To register module, you have to add VersatiaCore as the dependency to your *plugin.yml*:

> depends: [VersatiaCore]

Also don't forget to add VersatiaCore to your project.
You can add it as **Maven dependency**:

    <dependency>
	  <groupId>com.github.marcoral.versatia</groupId>
	  <artifactId>VersatiaCore-API</artifactId>
	  <version>2.0.0-SNAPSHOT</version>
	  <scope>provided</scope>
	</dependency>

There is no save, release version at the moment.


### Registering the module

Althought some of VersatiaCore features are just utils which can be used independently, you should register your plugin as a Versatia **module** to gain access for most of the features. You can do it two ways:

**a) Extend VersatiaPlugin class:**
It is preffered way to register Versatia module. All you have to do, is to extend *VersatiaPlugin* class. Every method in VersatiaPlugin class is just the hook, which means that you don't have to implement it, if you don't need to.

	public class YourPluginClass extends VersatiaPlugin {
		@Override  
		protected void onVersatiaEnable(VersatiaModuleInitializer versatiaModuleInitializer) {
			//Module building code goes here
		}

		@Override
		protected void afterBeingBuilded() {
			VersatiaModule module = getCorrespondingModule();
			// Now it is save to access your module's assets.
		}
		
		@Override
		protected void onVersatiaDisable() {
			//This code runs when your module gets invalidated.
		}
	}

**b) Manually register class:**
Sometimes you can not afford to extend *VersatiaPlugin* class. It is often the case, when you already extend custom class. In such case, you can register your module manually:

	public class YourPluginClass extends JavaPlugin {
		VersatiaModule correspondingModule;

		@Override  
		public void onEnable() {
	        VersatiaModules.build(this, initializer -> {
	   			//Module building code goes here
	            correspondingModule = initializer.getUnderlyingModule();
	        });
	        VersatiaModule module = correspondingModule;
			//Now it is save to access your module's assets.
		}

		@Override
		public void onDisable() {
			VersatiaModules.invalidate(this);
			//This code runs when your module gets invalidated.
		}
	}

Notice the use of `initializer.getUnderlyingModule()` method in second case.
It's likely, that you'll need to do simmilar trick. Anyway, when working with Versatia modules the default way, there will no need to use it at all.