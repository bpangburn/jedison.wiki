# Introduction

These instructions are based on the Building and Deploying SwingSet instructions from https://github.com/bpangburn/swingset/wiki/Building-and-Deploying-SwingSet

# Java Version

jEDISON should work with Java 1.8 and later versions.

# Maven Version

To see what version of Maven you're running type `mvn -version`. 3.6.3 is the minimum version required, but may not work well with Java versions after Java 11.

The following guide has instructions for installing/updating Maven for Debian-based Linux distributions. https://linuxize.com/post/how-to-install-apache-maven-on-debian-10/

# Plugin and Dependency Checks

Now we want to make sure that our Maven plugins and dependencies are up-to-date. Navigate to the top-level jEDISON folder and run the commands to check for newer plugins and dependencies:
```
user@domain:~$ cd git/jedison/
user@domain:~/git/jedison$ mvn versions:display-property-updates
user@domain:~/git/jedison$ mvn versions:display-plugin-updates
user@domain:~/git/jedison$ mvn versions:display-dependency-updates
```
Each command will generate a moderate amount of output, but for each POM/component you want to look for:
`All plugins with a version specified are using the latest versions.`
Or:
`No dependencies in Dependencies have newer versions.`

Note that this is not bulletproof. Occasionally it is best to check all plugins/dependencies in the pom.xml file using https://mvnrepository.com/

# Vulnerability Tests

Next we want to run the Dependency Check Maven Plugin, which will output an html report, dependency-check-report.html, in ./jedison/target/

Now from the parent jEDISON folder we can run the Dependency Check:
```
user@domain:~/git/jedison$ mvn org.owasp:dependency-check-maven:check
```
_Note that if the command line interface (CLI) is showing an older version of the OWASP Dependency-Check an easy fix is to add the version number to the command:_
`mvn org.owasp:dependency-check-maven:X.Y.Z:check`
_A last resort fix is to delete the "/.m2/repository" folder._ _**Don't delete the entire ".m2" folder or settings.xml will be lost.**_

# Encryption Keys

Make sure that the EBLA public/private keys are setup on the local machine with `user@domain:~$ gpg --list-keys`.

If not dump them to a text file (e.g. jedison.txt) and import them using `user@domain:~$ gpg --import ./tmp/jedison.txt`. _**You will need the passphrase before importing the keys.**_ **Make sure to permanently delete any temporary text files created for importing the keys.**

Make sure that settings.xml is saved in the .m2/ folder of the user's home folder. This will have sensitive info such as the passphrase for the gpg signing key and the jira/sonatype login for deploying the Maven artifacts.

# Housekeeping

Before making a release:
1. Make sure the CHANGELOG.txt and CHANGELOG-POMS.txt files are up-to-date (including the release date).
2. Review the POM to make sure that "-SNAPSHOT" has been removed from the <version> variable.
3. Check GitHub for any outstanding pull requests on the branch to be used for the release. Generally releases are done from "master" or "X.Y.Z-SNAPSHOT".
4. Make sure that your local machine is using the proper branch (in Eclipse, right-click project, Team, Switch To).
5. Fetch and pull any updates for the branch.

# Compile, Package, & Install into Local Maven Repository

1. From the home folder, move to the main jEDISON project folder: `user@domain:~$ cd git/jedison/`.
2. Perform a clean/verify with Maven, which will create the project jars and sign the files with the GPG key: `user@domain:~$ mvn clean verify -Prelease`. If you do not have the GPG key for jEDISON, then it's probably better to use `package` instead of `verify` to skip the signing. Without the GPG key you won't be able to do a full deployment to the Sonatype nexus repository manager.

# Tag Version on GitHub from Eclipse

1. Make sure that the correct branch (usually "master") is loaded into Eclipse and up-to-date.
2. Right click on "jedison" and select Team->Advanced->Create Tag.
3. For "Tag name:" enter `jedison-x.y.z` (substituting version number).
4. For "Tag message" enter `jEDISON x.y.z as released yyyy-mm-dd` (substituting version number and date).
5. Press "Create Tag and Start Push".

# Release Artifact on Sonatype

1. From the home folder, move to the main jEDISON project folder: `user@domain:~$ cd git/jedison/`.
2. Perform a clean/deploy with Maven, which will create the project jars, sign the files with the GPG key, and attempt to deploy them to the Sonatype nexus repository manager: `user@domain:~$ mvn clean deploy -Prelease`.
3. Log into the repository manager at: https://oss.sonatype.org/#welcome and log in.
4. Select "Staging Repositories" from the menu on the left.
5. Check the box for the entry with Status of "closed" and Description of "com.nqadmin.jedison:jedison:x.y.z" and press the "Release" button. When prompted you can add a description such as "jedison-1.1.0 artifact release" and then press "Confirm".
6. If you see a Repository with a description such as "Implicitly created (auto staging)." you can select it and press "Drop".

# Add Release on GitHub
1. Log in to GitHub.
2. Navigate to the Release page: https://github.com/bpangburn/jedison/releases
3. Copy the text from the prior release.
4. Right-click on the Draft a new release button and open it in a new tab.
5. Select the appropriate tag.
6. Paste in the prior release contents and update accordingly (e.g., copy latest CHANGELOG entries, update the links to point at the latest release).
7. Attach the binary files for the release:
```
git/jedison/target/:

    jedison-x.y.z-javadoc.jar
    jedison-x.y.z-sources.jar
    jedison-x.y.z.jar
```
8. Press the Publish release button.

# Clean Up

After making a release:
1. Make a new SNAPSHOT branch on GitHub.
2. Switch to the new SNAPSHOT locally.
3. Increment the version number and append "-SNAPSHOT" to the <version> variable in the POM.
4. Add a block for the next release to the top of the CHANGELOG.txt file with a release date of "TBD".
5. Delete the prior version snapshot branch on GitHub.
