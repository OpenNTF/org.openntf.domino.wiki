You're gonna need JDK 7 and Domino Server and Domino Designer installed on your computer.

If you want to build ODA project from the source, go ahead and clone the repository to your computer. Add folder "domino" as project to Eclipse. This one is Maven enabled, so provided you have m2e plugin installed in your Eclipse installation, you should see Maven menu when right-click on "domino" project.
You'll also need to download an m2 repository of the Domino jars, so Maven can see it, but IBM have not yet released an "official" version of that! So you will have to speak to someone who has access to it.
Now you can right-click on "domino" project, select Run As -> Maven build...
In the following dialog enter "clean compile" to Goal, go to the JRE tab and specify JDK 7 as the Alternate JRE.
And press Run. You should see maven output in the console.
