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

🧪 WHAT YOU MUST DEMONSTRATE IN EXAM

1. Create Maven project using archetype command

2. Explain pom.xml and its key sections

3. Add dependency to pom.xml

4. Run mvn compile, test, and package successfully

5. Verify JAR file creation in target folder

6. Understand Maven standard directory structure

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
