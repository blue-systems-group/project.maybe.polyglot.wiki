## Import project

After build `polyglot` and `maybe` in command line. You're able to edit and build maybe extension in IntelliJ IDEA.

1. Open IntelliJ IDEA, click Import Project

2. Choose the path of `project.maybe.polyglot/maybe`, click OK

3. Select "Create project from existing sources", click Next

4. Click Next again

5. Unselect the path `project.maybe.polyglot/maybe/tests`, click Next

6. Now it should be Libraries part, you should see all jar files inside `project.maybe.polyglot/maybe/lib`. There're at least `gson`, `retrofit`, `converter-gson`. Click Next

7. Modules part, click Next

8. SDK part, you should make sure you have Java SDK 1.7 and select it. Then click Next

9. Click Finish

Now your IntelliJ IDEA should open this project. And you can use `Project` window from TopLeft to view/edit source codes.

Next step is how to build and run from IntelliJ IDEA

## Recognize Ant Tasks

1. open View - Tool Window - Ant Build

2. add `maybe/build.xml` file

Now you should be able to see different ant targets from Ant Build window.

## Run and Debug in IntelliJ IDEA

1. Click menu: Run - Edit Configurations...

2. Click `+` symbol at TopLeft from popup "Run/Debug Configurations" windosw

3. Choose "Application"

4. In Main class: input `edu.buffalo.cse.blue.maybe.Main`

5. In Program arguments: input `-d build -noserial tests/Hello.java -package edu.buffalo.cse.maybe.test`

6. In Before Lauch section: first remove `Make`, then add "Run Ant Target", select `jar`

Now you can build the maybe extension and run it by click the "Run" button.

If the output is `Process finished with exit code 0`, you can find whatever package name you set in Program arguments after `-package` show up on https://maybe.xcv58.me/