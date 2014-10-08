You're gonna need JDK 7 and Domino Server and Domino Designer installed on your computer.

If you want to build ODA project from the source, go ahead and clone the repository to your computer. Add folder "domino" as project to Eclipse. This one is Maven enabled, so provided you have m2e plugin installed in your Eclipse installation, you should see Maven menu when right-click on "domino" project.
Download https://www.dropbox.com/s/j8p7y7fu5ointnm/mavenRepo.zip?dl=0 file and unzip it to your home directory/.m2/repository folder.
Now you can right-click on "domino" project, select Run As -> Maven build...
In the following dialog enter "clean compile" to Goal, go to the JRE tab and specify JDK 7 as the Alternate JRE.
And press Run. You should see maven output in the console.
