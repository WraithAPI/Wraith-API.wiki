### Define Volmit repository in pom

``` xml
<repositories>
    <!-- Required for Wraith -->
    <repository>
        <id>volmit</id>
        <url>http://get.volmit.com</url>
    </repository>
</repositories>
```

### Define Dependencies in pom
``` xml
<dependencies>
    <!-- Required to depend on Wraith CORE -->
    <dependency>
        <groupId>wraith</groupId>
        <artifactId>core</artifactId>
        <version>1.0</version>
    </dependency>
    <!-- We will also need lang (core uses it) -->
    <dependency>
        <groupId>wraith</groupId>
        <artifactId>lang</artifactId>
        <version>1.0</version>
    </dependency>
    <!-- Let's also add apache commons -->
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>3.5</version>
    </dependency>
</dependencies>
```

### Add the Wraith Install Method
To start installing libraries referenced in your pom at runtime, you need to get the core library functionality from wraith core. However since you do not have wraith core at runtime, you will need an initial method to kickstart the process. 

``` java
// This needs to be invoked before using Wraith
public static void installWraith(String version) throws Exception
{
	File localRepository = new File(new File("wraith"), "repository");
	File jar = new File(localRepository, "wraith/core/" + version + "/core-" + version + ".jar");
	URL website = new URL("http://get.volmit.com/wraith/core/" + version + "/core-" + version + ".jar");
	ReadableByteChannel rbc = Channels.newChannel(website.openStream());
	FileOutputStream fos = new FileOutputStream(jar);
	fos.getChannel().transferFrom(rbc, 0, Long.MAX_VALUE);
	fos.close();
	URL u = new URL("jar:file:" + jar.toString() + "!/");
	URLClassLoader sysloader = (URLClassLoader) ClassLoader.getSystemClassLoader();
	Class<?> sysclass = URLClassLoader.class;
	Method method = sysclass.getDeclaredMethod("addURL", new Class[] {URL.class});
	method.setAccessible(true);
	method.invoke(sysloader, new Object[] {u});
}
```

### Using the Library Manager
Now that wraith is installed and running, we can use the library manager to install our other libraries referenced in our pom to use them.

``` java
// Install Wraith (ensure version matches pom dependency)
installWraith("1.0");

// Default local Repository location
File localRepository = WraithAPI.REPO_LOCAL;

// Create an installer and add repositories to it
LibraryInstaller installer = new LibraryInstaller(localRepository);

// This will add coordinates for Wraith LANG (at the core version)
installer.add(Coordinates.WRAITH_LANG.get());

// You can also manually add artifacts not included
installer.add(Coordinate.create("org.apache.commons", "commons-lang3", "3.5", "https://repo1.maven.org/maven2/"));

// Finally install the queue
// You can also use install(Runnable callback) for a non blocking
// method
installer.install();

// You could also ensure something is installed
LibraryManager.ensureInstalled(Coordinates.COMMON_IO.get());

// It is now safe to use Wraith Lang and Commons Lang
System.out.println(new GList<String>().qadd(StringUtils.capitalize("cap")).shuffleCopy().toString(", "));
```

### Good to go!
Remember a few things
* Reflection must be used to use libraries not referenced in your project
* Use the LibraryManager class to view installations
* Use LibraryManager.isInstalled(Coordinate c) to check installs