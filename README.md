# p2
PROGRAM 2: WORKING WITH MAVEN
DEEP DIVE INTO MAVEN PROJECTS

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📘 WHAT YOU NEED TO KNOW

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 MAVEN FUNDAMENTALS

Maven is based on the principle of:

Convention over Configuration

This means Maven expects projects to follow a standard structure, reducing the amount of configuration needed.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 THE POM FILE (pom.xml)

The POM (Project Object Model) file is the heart of a Maven project.

It contains:

• Project metadata
• Dependencies
• Build plugins
• Build configuration

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📁 STANDARD MAVEN DIRECTORY STRUCTURE

my-app/

├── pom.xml

├── src/

│   ├── main/

│   │   ├── java/              → Java source code

│   │   └── resources/         → Config files and resources

│   └── test/

│       ├── java/              → Test code

│       └── resources/         → Test resources

└── target/                    → Output folder

```
├── classes/               → Compiled classes

└── my-app.jar             → Final JAR file
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Understanding this structure is important for the exam.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⚙️ PRACTICAL PROCEDURE: CREATING MAVEN PROJECT

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 1: CREATE MAVEN PROJECT USING ARCHETYPE

Run:

mvn archetype:generate -DgroupId=com.example -DartifactId=hello-maven -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This creates a Maven project with standard directory structure.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 2: NAVIGATE TO PROJECT

cd hello-maven

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Check:

pom.xml

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 UNDERSTANDING pom.xml
(FYI ONLY — NO NEED TO WRITE IN EXAM)

<?xml version="1.0" encoding="UTF-8"?>

<project>

<modelVersion>4.0.0</modelVersion>

<groupId>com.example</groupId>

<artifactId>my-first-app</artifactId>

<version>1.0-SNAPSHOT</version>

<packaging>jar</packaging>

<name>My First App</name>

<description>My first Maven application</description>

  <dependencies>

```
<dependency>

  <groupId>junit</groupId>

  <artifactId>junit</artifactId>

  <version>4.13.2</version>

  <scope>test</scope>

</dependency>
```

  </dependencies>

  <build>

```
<plugins>

  <plugin>

    <groupId>org.apache.maven.plugins</groupId>

    <artifactId>maven-surefire-plugin</artifactId>

    <version>2.22.2</version>

  </plugin>

</plugins>
```

  </build>

</project>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 KEY POINT

Dependencies are automatically downloaded from Maven Central Repository.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📦 DEPENDENCY MANAGEMENT

ADDING DEPENDENCY TO pom.xml

Add inside:

<dependencies>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

<dependency>

<groupId>commons-cli</groupId>

<artifactId>commons-cli</artifactId>

<version>1.5.0</version>

</dependency>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Then run:

mvn compile

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Maven downloads the library automatically into:

~/.m2/repository/

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔄 MAVEN BUILD LIFECYCLE & PLUGINS

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 MAVEN LIFECYCLE PHASES

• validate → Check project correctness

• compile → Compile source code

• test → Run unit tests

• package → Create JAR/WAR file

• verify → Run integration tests

• install → Install to local repository

• deploy → Deploy to remote repository

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 ESSENTIAL MAVEN COMMANDS

mvn clean
→ Delete target folder

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

mvn validate
→ Validate project

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

mvn compile
→ Compile source code

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

mvn test
→ Run tests

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

mvn package
→ Create JAR file

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

mvn install
→ Install to local repository

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

mvn clean package
→ Clean + Package

(Most important command)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🧪 PRACTICAL DEMO: BUILD YOUR FIRST PROJECT

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 1: COMPILE PROJECT

mvn compile

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Expected Output:

BUILD SUCCESS

Compiled classes stored in:

target/classes/

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 2: RUN TESTS

mvn test

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Expected Output:

Tests passed successfully.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 3: PACKAGE INTO JAR

mvn package

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Expected Output:

JAR file created at:

target/my-first-app-1.0-SNAPSHOT.jar

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 4: RUN THE JAR

java -cp target/hello-maven-1.0-SNAPSHOT.jar com.example.App

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Expected Output:

Hello World!

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```bash
mvn compile
mvn test
mvn package
java -cp target/classes com.example.App
```

If your JAR name is required for execution, use:

```bash
java -cp target/hello-maven-1.0-SNAPSHOT.jar com.example.App
```

For most Maven lab exams, after `mvn package`, the first command block is sufficient.


🧪 WHAT YOU MUST DEMONSTRATE IN EXAM

1. Create Maven project using archetype command

2. Explain pom.xml and its key sections

3. Add dependency to pom.xml

4. Run mvn compile, test, and package successfully

5. Verify JAR file creation in target folder

6. Understand Maven standard directory structure

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
or
# Program 2: Maven Quickstart (Windows)

## Step 1: Create Folder

Open Command Prompt:

```bash
mkdir program2
cd program2
```

---

## Step 2: Create Maven Project

```bash
mvn org.apache.maven.plugins:maven-archetype-plugin:3.2.1:generate "-DgroupId=com.example" "-DartifactId=myapp" "-DarchetypeArtifactId=maven-archetype-quickstart" "-DinteractiveMode=false"
```

This creates:

```text
program2/
└── myapp/
```

---

## Step 3: Go Inside Project

```bash
cd myapp
```

---

## Step 4: Edit `pom.xml`

Open file:

```bash
notepad pom.xml
```

> **Important**
> - Delete everything inside `pom.xml`
> - Paste the full code below

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://www.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>myapp</artifactId>
    <version>1.0-SNAPSHOT</version>

    <dependencies>
        <!-- JUnit Dependency -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.13.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- Maven Surefire Plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.22.2</version>
                <configuration>
                    <redirectTestOutputToFile>false</redirectTestOutputToFile>
                    <useSystemOut>true</useSystemOut>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>
```

Save and close.

---

## Step 5: Edit Main Java File

Open file:

```bash
notepad src\main\java\com\example\App.java
```

> **Important**
> - Delete everything inside `App.java`
> - Paste:

```java
package com.example;

public class App {

    public int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        App app = new App();
        int result = app.add(2, 3);
        System.out.println("2 + 3 = " + result);
        System.out.println("Application executed successfully!");
    }
}
```

Save and close.

---

## Step 6: Edit AppTest File

Open file:

```bash
notepad src\test\java\com\example\AppTest.java
```

> **Important**
> - Delete everything inside `AppTest.java`
> - Paste:

```java
package com.example;

import org.junit.Assert;
import org.junit.Test;

public class AppTest {

    @Test
    public void testAdd() {
        App app = new App();
        int result = app.add(2, 3);
        System.out.println("Running test: 2 + 3 = " + result);
        Assert.assertEquals(5, result);
    }
}
```

Save and close.

---

## Step 7: Compile

```bash
mvn compile
```

---

## Step 8: Run Test

```bash
mvn test
```

Expected output:

```text
Tests run: 1, Failures: 0
```

---

## Step 9: Package

```bash
mvn package
```

Expected output:

```text
BUILD SUCCESS
```

---

## Step 10: Run Application

```bash
java -cp target/myapp-1.0-SNAPSHOT.jar com.example.App
```

Final output:

```text
2 + 3 = 5
Application executed successfully!
```
