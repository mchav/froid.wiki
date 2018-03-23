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

            android.dexOptions.setJavaMaxHeapSize("4g")
            android.defaultConfig.setMultiDexEnabled(true)

            android.sourceSets {
                main {
                    java.srcDirs += 'src/main/frege/'
                }
            }

            def libs = project.rootDir.path +  "/app/libs".replace('/' as char, File.separatorChar)

            def froid = new File(libs + "/froid.jar")
            def froid_support = new File(libs + "/froid-support.jar")
            def frege = new File(libs + "/frege-3.24.100.1-jdk7.jar")

            def frege_src = new File(project.rootDir.path +  "/app/src/main/frege")
            frege_src.mkdirs()

            if (!frege.exists()) {
                def proc = ("wget -O " + frege.path + " https://github.com/mchav/GeoQuiz-Frege/blob/master/app/libs/frege-3.24.100.1-jdk7.jar?raw=true").execute()
                proc.consumeProcessOutput(System.out, System.err)
                proc.waitFor()
            }

            if (!froid.exists()) {
                println("Downloading froid...")
                def proc = ("wget -O " + froid.path + " https://github.com/mchav/froid/releases/download/v0.0.2/froid_0.0.2.jar").execute()
                proc.consumeProcessOutput(System.out, System.err)
                proc.waitFor()
            }

            if (!froid_support.exists()) {
                def proc = ("wget -O " + froid_support.path + " https://github.com/mchav/froid-support/releases/download/v0.0.1/froid-support_0.0.1.jar").execute()
                proc.consumeProcessOutput(System.out, System.err)
                proc.waitFor()
            }

            main = 'frege.compiler.Main'
            // list of all aar dependencies
            def androidJarPath = android.bootClasspath[0].path
            def list = [androidJarPath]
            classpath += files(androidJarPath)

            // Add libs
            def lib_directory = new File(project.rootDir.path +
                    "/app/libs".replace('/' as char, File.separatorChar))

            lib_directory.eachFileRecurse (groovy.io.FileType.FILES) { file ->
                if (file.path.endsWith(".jar")) {
                    list << file.path
                    classpath += files(file.path)
                }
            }

            // build directory for android studio 2.3+
            def build_directory = new File(System.getProperty("user.home") +
                    "/.android/build-cache/".replace('/' as char, File.separatorChar))
            build_directory.eachFileRecurse (groovy.io.FileType.FILES) { file ->
                if (file.path.endsWith(".jar")) {
                    list << file.path
                    classpath += files(file.path)
                }
            }

            def appPath = "src/main/frege/".replace('/' as char, File.separatorChar)
            def a = ['-j', '-target', '1.7', '-v', '-inline', '-O', '-d', 'src/main/java', '-make',
                     '-fp', list.join(File.pathSeparator),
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

#### Syntax highlighting and more AndroidStudio-friendly use

For syntax highlighting download the Haskell plugin for Android studio (`File -> Settings -> Plugins`). To enable Haskell syntax highlighting for Frege, got to `File -> Settings -> Editor -> FileTypes` and add the extension `*.fr` to the list of extensions for Haskell files.

#### Obfuscaton and minifying

To create a minified jar add the following [proguard rules](https://gist.github.com/mchav/70b6c3f90055cf13785cc6ea749f1b3e) to your project. In essence most of what you're doing is removing warnings for Frege code.

#### Future build work

At some point I intend to make a Frege plugin for intelliJ/Android Studio. Manual configuration is tedious. Gradle/Intellij/Android Studio experts are welcome.
