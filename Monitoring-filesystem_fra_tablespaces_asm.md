# Daily activity as an oracle DBA
1) Monitor the filesystem.

2) Monitor the Tablespaces.

3) Monitor the FRA.

4) Monitor the ASM

## Monitor the filesystem:
For checking all the files physically from OS level have to type the command ‘df -h’ we get all the list of files and where its mounted, like below.
<img width="857" height="292" alt="image" src="https://github.com/user-attachments/assets/df475521-a92a-4a0f-9f50-8618bee04c78" />
Mainly we have to check where our database mounted, as I am using ASM here its installed root mount point, somewhere its in /u01. Any of files like root mount point or /u01 or maybe /u02 not able to reach use percentage 80% or more than that.

Here my mount point (/) reach 62% have to check that proactively, if anything can delete we have to do that.

Now we have to go inside through the path like /u01/app…… where mainly space occupied and which file we can delete.

Inside the grid home location and oracle home location we can’t delete anything for that database or asm got crashed it will be a very big problem.

Only we can delete unnecessary file like trc and trm files.

Right now will go inside the oracle directories and check which one how much space occupied.

<img width="841" height="747" alt="image" src="https://github.com/user-attachments/assets/8bbd5ff3-9c9b-42bd-ba89-b97477be4868" />
<img width="740" height="802" alt="image" src="https://github.com/user-attachments/assets/767e8904-8697-4fac-87c5-60ccf755ef47" />
<img width="687" height="607" alt="image" src="https://github.com/user-attachments/assets/480d274c-50fc-4bfa-a7ef-70038e8a6bca" />

Here inside the oracle directories i reached up to oracle home we can't delete anywhere no un necessary files found, also we can't delete anything from oracle home else database will crash.








