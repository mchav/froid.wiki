# Welcome to the froid wiki!

`froid` is a library for programming Android applications in the Frege programming language. The project is still nascent but usable. The plan is to have it mostly functional by May 2017 (Android is a HUGE library to define bindings to). Till then the project is under active development and contributions are welcome.

## Building a project using froid

Meant for use with Android Studio.

#### Setting up the compiler

Download jar from release and place in your project's `libs` folder. 
To get Frege working on Android studio add the following code to the bottom of your `build.gradle` file:

```groovy
project.afterEvaluate {
    extensions.compileFrege = {
        description = 'Compile Frege to Java'
        javaexec {
            configurations.compile.resolve().each {
                classpath += files(it.toString())
            }

            main = 'frege.compiler.Main'
             // list of all aar dependencies
            def rootDir = project.rootDir
            def localProperties = new File(rootDir, "local.properties")
            def androidJarPath = ""
            if (localProperties.exists()) {
                Properties properties = new Properties()
                localProperties.withInputStream { instr ->
                    properties.load(instr)
                }
                def sdkDir = properties.getProperty('sdk.dir')
                androidJarPath = sdkDir +
                        String.format("/platforms/%s/android.jar",
                                android.compileSdkVersion).replace('/' as char, File.separatorChar)
            }

            // 'mockAndroidJar' for compilation
            classpath += files(androidJarPath)
            def list = [androidJarPath]
            def applicationId = (android.defaultConfig.applicationId + ".").replace('.' as char, File.separatorChar)
            // build directory for android studio 2.2 and below
            /* def build_directory = new File(rootProject.projectDir.path +
                    "/app/build/".replace('/' as char, File.separatorChar)) */
            // build directory for android studio 2.3+
            def build_directory = new File(System.getProperty("user.home") +
                    "/.android/build-cache/".replace('/' as char, File.separatorChar))
            build_directory.eachFileRecurse (groovy.io.FileType.FILES) { file ->
                if (file.path.endsWith(".jar")) {
                    list << file.path
                    classpath += files(file.path)
                }
            }

            def appPath = "src/main/frege/".replace('/' as char, File.separatorChar) + applicationId
            def a = ['-j', '-target', '1.7', '-v', '-inline', '-O', '-d', 'src/main/java', '-make',
                     '-fp', list.join(';'),
                     '-sp', appPath, appPath ]
            println 'Frege compiler args: "' + a.join(' ') + '"'
            args (*a)
        }
    }
    try {
        compileFrege()
    } catch (Exception e) {
        // all error handling is shown on the gradle console.
        System.err << "Frege compile failed.\n"
        System.err << e.toString() + "\n"
    }
}
```

The libs folder should also contain the Frege compiler - froid is compiled against version `3.24.100.1-jdk7`.

In general Frege on android requires a version of the Frege compiler without `run8` so dex can parse the jar and to utilise InstantRun (which works with Java7 only for now). Just so you don't have to do it yourself I have a version of this jar [here](https://github.com/mchav/GeoQuiz-Frege/blob/master/app/libs/frege-3.24.100.1-jdk7.jar?raw=true). Place it in `libs` as well.

#### Increasing heap size

Compiling Frege is quite involved so you'll need to increase JVM heap space. Set the heap size in the `build.gradle` file to 4g (it's actually pretty involved).

```groovy
android {
    dexOptions {
        javaMaxHeapSize "4g"
    }
    defaultConfig {
        ...
        multiDexEnabled true
        ...
    }
    ...
}
```

and add the following to your `gradle.properties` file:

```groovy
org.gradle.jvmargs=-Xmx1536m
org.gradle.parallel=true
```

#### Syntax highlighting and more AndroidStudio-friendly use

Now we want to make Android recognise `src/main/frege` as a valid source directory. We can do this by adding telling Android, in our `build.gradle` to recognise the frege directory as containing "Java" source. Go ahead and add the following to your app's `build.gradle` file:

```groovy
android {
    sourceSets {
        main {
            java.srcDirs += 'src/main/frege/'
        }
    }
    ...
}
```

Create a 'frege' folder in you application's `src/main` directory and copy the diretory strucutre of the Java file (i.e it should look like `src/frege/com/example/application`) and create all your Frege files there.

For syntax highlighting download the Haskell plugin for Android studio (`File -> Settings -> Plugins`). To enable Haskell syntax highlighting for Frege, got to `File -> Settings -> Editor -> FileTypes` and add the extension `*.fr` to the list of extensions for Haskell files.

#### Obfuscaton and minifying

To create a minified jar add the following [proguard rules](https://gist.github.com/mchav/70b6c3f90055cf13785cc6ea749f1b3e) to your project. In essence most of what you're doing is removing warnings for Frege code.

#### Future build work

At some point I intend to make a Frege plugin for intelliJ/Android Studio. Manual configuration is tedious. Gradle/Intellij/Android Studio experts are welcome.
