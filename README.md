# linux-basic-assignment-Reshma
SECTION 1 – Write the purpose and an example usage for each command.

1.  pwd --> shows all the present working directory
2.  ls/ll  --> it lists all the files inside the directory
3.  cd     --> change the directory,and open a new one
4.  mkdir   --> create a directory
5.  rm -rf  --> to delete a file\
6.  ps -ef --> to know whhat processes are running inn
7.  top   --> real-time system processes and CPU/memory usage.
8.  df -h  --> to check the disc space 
9.  history --> history of commmands
10. uptime --> how long the system has been running

SECTION 2 – Write the Linux command for the following tasks.

1.  Create a directory called project-files
    =>  mkdir project-files

2.  Navigate into the project-files directory
    => cd project-files

3.  Create a file called notes.txt using vi
    =>  vi notes.txt

4.  Display the contents of notes.txt
    =>  cat notes.txt

5.  Copy notes.txt to backup.txt
    =>  cp notes.txt to backup.txt

6.  Show the first 100 lines of a file called logs.txt
    =>  head -n 100 logs.txt

7.  Show the last 100 lines of logs.txt
    =>  tail -n 100 logs.txt

8.  Check the disk storage usage of the server
    => df -h

9.  Check the running processes in the system
    =>ps -ef

10. Delete a file called temp.txt
    =>rm -rf temp.txt


SECTION 3 – Concept Questions

1.  What is the difference between > and >> in Linux?
    => The ">" is overide.
    => > overwrites the existing file content.

    => The ">>" is append.
    => >> appends data to the end of the file without deleting existing content.

2.  What is the purpose of the kill -9 command?
     
     => The kill -9 command forcefully terminates a process.
     => this is used when other kill commands.

3.  What is the difference between rm and rmdir?

    =>  rm	Removes files and directories
    =>  rmdir	Removes only empty directories

4.  What information does the netstat -tulpn command provide?
    
    =>network statistics
    =>enna enna packages run aaguthu nu theriyum with the ports
      
5.  What is the purpose of the ping command?
    
    =>test network connectivity between two systems.

SECTION 4 – Scenario based Questions

1.  You want to check the current working directory. Which command will you use?

    => pwd
2.  You want to create a directory called devops inside the home directory. Write the command.
  
    =>mkdir devops

3.  You want to check which process is using high CPU in the system. Which command will help?
    
    => top
    
4.  You want to check whether your server can connect to google.com. Which command will you use?

    =>ping google.com
5.  You want to view the last 50 lines of a log file called application.log. Write the command.

    => tail -n 50 application.log