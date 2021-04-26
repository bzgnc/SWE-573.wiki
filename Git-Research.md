
Version control system holds the changes over the files so that their states are recorded and the changes can be reverted if necessary. It is also very useful for team projects since this way it is possible for the team members to track each other’s contributions and collaborate more effectively.

A local method of version control is to copy the instant of a file to another location and give it a timestamp. It is common and simple, however heavily affected by the user errors. Therefore early version control systems that include a database to store the file changes are developed. The schema of these systems is given in **Figure 1**.

![Fig1](https://github.com/bzgnc/SWE-573/blob/master/Figures/VCSFig1.PNG)

**Figure 1: Local
Version Control System**

One of the most popular of this type of tool is RCS (Revision Control System) that stores patch sets on the disk, enabling to come back to any state by recreating the instant of the file by incrementing all of the patches.<o:p></o:p>

A more sophisticated method of version control is used in the centralized version control systems. They are developed to enable developers to collaborate on a project. In this approach, a centralized database server is used to contain all the versioned files and to keep track of the users that check out files from there. Diagram of centralized version control is shown in **Figure 2**.

![Fig2](https://github.com/bzgnc/SWE-573/blob/master/Figures/VCSFig2.PNG)

**Figure 2:
Centralized Version Control System**

The advantage of these systems over local version control systems is mainly the control they provide over the changes by multiple parties. Some of those parties can be administrators to organize and manage others’ works.

Main disadvantage of such a system is that it heavily depends on a single server. If the server goes down then the collaborations cannot go on smoothly, versions cannot be stored. If there are problems related to hard disk, and there are no backups, the history of changes may be lost and versions cannot be recovered.

In order to overcome the single point of failure problem appears in the centralized version control systems, distributed version control systems are developed. Examples of these structures are Git, Mercurial, Bazaar, Darcs etc. They allow users to clone the current state of the files, so even if the server goes down files can be recovered from the clients and pushed into the server to restore them. Diagram of these systems is given in **Figure 3**

![Fig3](https://github.com/bzgnc/SWE-573/blob/master/Figures/VCSFig3.PNG)

**Figure 3:
Decentralized Version Control System**

**Git Command Line: Frequently Used Commands**

git pull origin master	  // To match the versions before working on the project

git checkout -b workbranch    // Create a new branch named workbranch and checkout on that branch

git status    // Control which branch we are on

git add .    // Add all files to Git	  

git stage .    // Stage all files to Git  

git commit -m "message"   // Commit changes with comment "message"

git checkout master      // Checkout on master. If git status is used it should show user is on master branch

git merge workbranch     // Merge the changes made on workbranch with the master branch

git push origin master    // Push all changes to master

