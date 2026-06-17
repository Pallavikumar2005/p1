# p1
PROGRAM 1: INTRODUCTION TO MAVEN AND GRADLE
BUILD AUTOMATION FUNDAMENTALS

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📘 WHAT YOU NEED TO KNOW (THEORETICAL OVERVIEW)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 WHAT IS BUILD AUTOMATION?

Build automation is the process of automating the compilation, testing, and packaging of software code.

Instead of manually running commands every time, a build tool performs the tasks automatically, consistently, and reliably.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 WHY DO WE NEED BUILD TOOLS?

• Consistency → Same build process every time
• Dependency Management → Automatically downloads required libraries
• Scalability → Run tests, generate reports, and deploy artifacts automatically
• Time-Saving → Eliminates manual repetitive tasks

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 MAVEN VS GRADLE — QUICK COMPARISON

Aspect

Maven
• Configuration File → pom.xml (XML)
• Learning Curve → Beginner-friendly
• Build Speed → Standard
• Flexibility → Less (Convention-based)
• Folder Structure → Standard structure enforced

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Gradle
• Configuration File → build.gradle (Groovy DSL)
• Learning Curve → Steeper but powerful
• Build Speed → Faster (Incremental build)
• Flexibility → Highly customizable
• Folder Structure → Flexible

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⚙️ INSTALLATION & SETUP

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 PREREQUISITES

• Java JDK 8 or higher installed
• Administrator access to machine

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 1: VERIFY JAVA INSTALLATION

java -version

javac -version
go to evi
open envi..variable
system variable -new
variable name-JAVA_HOME
v.value-c:\pf\java\jdk
in same path
edit , new and paste
paste same path

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Expected Output:

Java version 8 or higher should be displayed.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 2: INSTALL MAVEN

1. Download Maven from:

https://maven.apache.org/download.cgi

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

2. Extract to folder:

C:\tools\maven

OR

/opt/maven

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

3. Add Maven bin directory to PATH environment variable.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

4. Verify Installation

mvn --version

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Expected Output:

Apache Maven X.X.X and Java version

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 3: INSTALL GRADLE

1. Download Gradle from:

https://gradle.org/releases/

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

2. Extract to folder:

C:\tools\gradle

OR

/opt/gradle

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

3. Add Gradle bin directory to PATH environment variable.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

4. Verify Installation

gradle --version

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Expected Output:

Gradle X.X.X and Java version

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 KEY DIFFERENCES EXPLAINED

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 MAVEN — CONVENTION OVER CONFIGURATION

• Uses XML (pom.xml) for configuration
• Standardized folder structure enforced
• Easy for beginners
• Uses Maven Central Repository for dependencies

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔹 GRADLE — FLEXIBILITY & POWER

• Uses Groovy DSL in build.gradle
• Highly customizable
• Faster builds using incremental compilation
• More powerful but steeper learning curve

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🧪 WHAT YOU SHOULD DEMONSTRATE IN EXAM

1. Verify Maven and Gradle installation
2. Explain purpose of build tools in DevOps
3. Compare Maven and Gradle with examples
4. Check tool versions and explain them

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 QUICK REFERENCE — COMMAND CHEAT SHEET

Maven Commands

mvn --version

mvn clean

mvn compile

mvn test

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Gradle Commands

gradle --version

gradle clean

gradle build

gradle test

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

