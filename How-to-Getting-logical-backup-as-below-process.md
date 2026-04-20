**To create Physical direcory in $ prompt**
<img width="651" height="102" alt="image" src="https://github.com/user-attachments/assets/6aeda9b4-1d44-4fb5-a8d5-2fd42da26ac5" />

we have to create logical directory path.
<img width="651" height="97" alt="image" src="https://github.com/user-attachments/assets/addbb8bb-64fd-48db-94a9-ac874c09e4d6" />
Its created or not we can check from views “dba_directories”
<img width="791" height="557" alt="image" src="https://github.com/user-attachments/assets/e4ede65a-dee0-4e50-bb54-d425d02335da" />
<img width="808" height="662" alt="image" src="https://github.com/user-attachments/assets/5c25053e-8ad9-476d-bd00-d98b9a442ab3" />
<img width="747" height="430" alt="image" src="https://github.com/user-attachments/assets/bc3f5b2d-771a-41be-a089-1b2260349c2c" />

So now we can assign any user to take logical backup, now giving the permission to “system” user, also that user have to give permission read and write on “exp_backup” directory.
<img width="630" height="187" alt="image" src="https://github.com/user-attachments/assets/f6d6baab-db8e-4f7f-b89d-d5817c9f77bd" />

Now will take backup by expdp for that we have to go doller prompt.

Here we will take full backup

Which user take that backup, user id and password “system/oracle”

Logical Directory path which we created viju_expbackup

Dumpfile name with .dmp extension “dumpfile=exp_full.dmp”

Logfile name with .log extension “logfile=full_log.log”

Also we can add “parallal=3 or 4” than no channel will open and backup will be faster.
<img width="1576" height="367" alt="image" src="https://github.com/user-attachments/assets/20792a40-8b56-4211-a944-a96d2edfaf4c" />
<img width="1026" height="697" alt="image" src="https://github.com/user-attachments/assets/f6db1862-cfa5-41cf-abc4-5c3a46a75eaf" />
<img width="895" height="692" alt="image" src="https://github.com/user-attachments/assets/e9d31e06-ace4-41d2-8ac8-ea00fb69bc1c" />
<img width="943" height="752" alt="image" src="https://github.com/user-attachments/assets/875d6021-6c94-4a89-857a-66405e176a46" />
<img width="897" height="737" alt="image" src="https://github.com/user-attachments/assets/771ad0a4-706e-4b82-be43-95490d17028b" />
<img width="1137" height="87" alt="image" src="https://github.com/user-attachments/assets/e8a7dcd7-f1c3-4721-8233-8e63dfaaa0f4" />












