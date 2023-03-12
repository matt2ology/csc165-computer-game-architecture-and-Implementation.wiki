# Setup/Installation (assumes Java 11 JDK and JOGL 2.4)

Reboot your machine when all setup!

## Operating System and Java

1. Need Windows 10
2. Need Java SDK 11 (or JDK/SE) - Oracle

    ![Java Version 11](https://github.com/matt2ology/csc165-computer-game-architecture-and-Implementation/blob/main/_course_readme_assets/java_version_11.png)


3. Need a graphics card that supports OpenGL 4.3
   1. [OpenGL Extensions Viewer](https://download.cnet.com/OpenGL-Extensions-Viewer/3000-18487_4-34442.html) - helps
   2. Macs only go up to 4.1, so they are not capable with this course

### 3rd Party Library Dependency That TAGE Relies on

Having these libraries downloaded is not sufficient and will require additional
steps. We will need to add both the `CLASSPATH` and environmental `Paths` variable
and can be found in the TAGE document: [tage_build.zip](00-tage-game-engine/tage_build.zip)

In the document follow the instructions and add items to the `CLASSPATH`
and `Path` System variables.

**Place the following libraries into your c-drive**:
>C:\\javagaming

**Can get from RVR-5029 - root of c-drive - copy those 5 folders**:

- Jbullet - Physics library
- JOGL - Java wrapper for OpenGL
  - tricky to find on your own; for, the class uses a beta version
  - Includes the JOLE library (Audio)
- JOML - A math library specifically used for JOGL
- Jinput - A library for input devices like gamepads
- vecmath - Math library for animation code

### System Variable Set-up

#### `CLASSPATH` Environment Variable Set-up

If `CLASSPATH` System variable does not exist do the following:

1. Click "New..."
2. Simply add a dot: `.`
   1. As in current directory
3. Enter and then add the rest according to the document specified in: [introGuide.pdf](00-tage-game-engine/tage_build/introGuide.pdf)

>C:\javagaming\jogl\jogl-all.jar
>
>C:\javagaming\jogl\gluegen-rt.jar
>
>C:\javagaming\jogl\joal.jar
>
>C:\javagaming\joml\joml-1.10.0.jar
>
>C:\javagaming\jinput\jinput.jar
>
>C:\javagaming\jbullet\jbullet.jar
>
>C:\javagaming\vecmath\vecmath.jar

![CLASSPATH ENVIRONMENT VARIABLES](https://github.com/matt2ology/csc165-computer-game-architecture-and-Implementation/blob/main/_course_readme_assets/classpath_environment_variables.png)

#### [VS Code Reference Libraries setup paths](https://code.visualstudio.com/docs/java/java-project)

```text
"C:\javagaming\jogl\jogl-all.jar" "C:\javagaming\jogl\gluegen-rt.jar" "C:\javagaming\jogl\joal.jar" "C:\javagaming\joml\joml-1.10.0.jar" "C:\javagaming\jinput\jinput.jar" "C:\javagaming\jbullet\jbullet.jar" "C:\javagaming\vecmath\vecmath.jar"
```

![Add Reference Libraries for TAGE dependencies](https://github.com/matt2ology/csc165-computer-game-architecture-and-Implementation/blob/main/_course_readme_assets/vs_code_reference_libraries_setup_paths.png)

#### `PATH` Environment Variable Set-up

Add `..\jinput\lib` to the `PATH` environment variable

- Jinput - include path lib into the `PATH` value:
  > C:\\javagaming\\jinput\lib

![PATH ENVIRONEMENT VARIABLE](https://github.com/matt2ology/csc165-computer-game-architecture-and-Implementation/blob/main/_course_readme_assets/path_environment_variable.png)

## Compile TAGE

Run the compileTAGE.bat located in the
[tage_build.zip](00-tage-game-engine/tage_build.zip)

The file simply compiles the following java code:

>compile.bat
>>javac tage\*.java
>>
>>javac tage\input\*.java
>>
>>javac tage\input\action\*.java
>>
>>javac tage\networking\*.java
>>
>>javac tage\networking\client\*.java
>>
>>javac tage\networking\server\*.java
>>
>>javac tage\nodeControllers\*.java
>>
>>javac tage\shapes\*.java
>>
>>javac tage\objectRenderers\*.java
>>
>>javac tage\physics\*.java
>>
>>javac tage\physics\JBullet\*.java
>>
>>javac tage\ai\behaviortrees\*.java
>>
>>javac tage\audio\*.java
>>
>>javac tage\audio\joal\*.java
