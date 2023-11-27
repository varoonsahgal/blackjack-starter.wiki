To be prepared for the labs, you'll need the following installed on your machine:

Java 11 (or later): ensure it's the one that runs by default on your command line

git 2.36 (or later): see the [git web site](https://git-scm.com/)

A Java IDE with refactoring capability, e.g., [IntelliJ IDEA](https://www.jetbrains.com/idea/) 2022.2.4 (or later): either the Community or Ultimate Edition

Once everything is installed, you will clone the lab repository to your machine and then run the tests and open it in IntelliJ IDEA.

# Clone the repository
Clone the project repository by going to the link provided in class, which will be the GitHub repo. From there you can click on the green CODE button to get the link for cloning.

<img width="732" alt="Screen Shot 2023-11-27 at 11 19 43 AM" src="https://github.com/varoonsahgal/blackjack-starter/assets/25653204/e5c46f56-0d69-4004-9217-a682773a7469">


Once you've cloned (or downloaded) the code, use Maven (./mvnw for Mac, or mvnw for Windows) from the command line to download the project dependencies and run the tests as follows:


Change to the directory holding the project

Run the verify task in Maven by doing this from the command-line/terminal:


Maven will download a number of files, so this could take a few minutes. Once it's finished downloading the files, it will compile the code, run all the tests, and package the project into an executable JAR file. If all goes well, you should eventually see something like:

<img width="495" alt="Screen Shot 2023-11-27 at 11 20 27 AM" src="https://github.com/varoonsahgal/blackjack-starter/assets/25653204/719d808a-15dc-4042-acf5-acfd33520329">


Now that all the dependencies have been downloaded, and the project works, let's open it up in IDEA.

Launch IntelliJ IDEA

Open the pom.xml file by doing the following:

If you see the Welcome screen, choose Open (not Import)

Otherwise...

From the File menu, choose the Open... to open the pom.xml (don't use Import) in the project directory.

IDEA will then ask you how to open this file. Since we want it to be a new project, click Open as Project.


<img width="737" alt="Screen Shot 2023-11-27 at 11 21 23 AM" src="https://github.com/varoonsahgal/blackjack-starter/assets/25653204/2de8f71b-a13e-4392-8993-18c9003444c1">


The project will load and IDEA will do some indexing, which may take a few minutes.


# D. Run the Tests in IDEA


Once the indexing completes, open the Project tool window (left-side) and right-click on the src > test > java directory and select Run All Tests.

The test results will show up in a bottom window pane and should be green, i.e., all the tests passed.

# Security Error


If you see a "security" error, you may need to temporarily rename the settings.xml file found in the .m2 directory under your home directory (e.g., ~/.m2 on Mac). Rename it to settings.xml.bak, run Maven, but don't rename it back until you've loaded the project successfully into your IDE.




