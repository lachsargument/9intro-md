<br><br><br>

<h1 align="center">
Introduction to<br>
Operating Systems Abstractions<br>
<br>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="../figures/glenda-dark.svg">
<img src="../figures/glenda.svg" alt="Glenda" height="72">
</picture><br>
<br>
Using Plan 9 from Bell Labs
</h1>

<br><br>

<p align="center">
<i>Francisco J Ballesteros</i><br>
<i>Universidad Rey Juan Carlos</i>
</p>

<br><br><br>

<p align="center"><sub>
Copyright © 2006 Francisco J Ballesteros<br>
Plan 9 is Copyright © 2002 Lucent Technologies Inc. All Rights Reserved.
</sub></p>

<br><br><br>

<p align="center"><i>To my wife</i></p>

<br><br><br>

## Contents

- [Preface](00-preface.md)
- [1. Getting started](01.md)
  - [1.1. What is an Operating System?](01.md#11-what-is-an-operating-system)
  - [1.2. Entering the system](01.md#12-entering-the-system)
  - [1.3. Leaving the system](01.md#13-leaving-the-system)
  - [1.4. Editing and running commands](01.md#14-editing-and-running-commands)
  - [1.5. Obtaining help](01.md#15-obtaining-help)
  - [1.6. Using files](01.md#16-using-files)
  - [1.7. Directories](01.md#17-directories)
  - [1.8. Files and data](01.md#18-files-and-data)
  - [1.9. Permissions](01.md#19-permissions)
  - [1.10. Writing a C program in Plan 9](01.md#110-writing-a-c-program-in-plan-9)
  - [1.11. The Operating System and your programs](01.md#111-the-operating-system-and-your-programs)
  - [1.12. Where are the files?](01.md#112-where-are-the-files)
  - [1.13. The Shell, commands, binaries, and system calls](01.md#113-the-shell-commands-binaries-and-system-calls)
  - [1.14. The Operating System and the hardware](01.md#114-the-operating-system-and-the-hardware)
- [2. Programs and Processes](02.md)
  - [2.1. Processes](02.md#21-processes)
  - [2.2. Loaded programs](02.md#22-loaded-programs)
  - [2.3. Process birth and death](02.md#23-process-birth-and-death)
  - [2.4. System call errors](02.md#24-system-call-errors)
  - [2.5. Environment](02.md#25-environment)
  - [2.6. Process names and states](02.md#26-process-names-and-states)
  - [2.7. Debugging](02.md#27-debugging)
  - [2.8. Everything is a file!](02.md#28-everything-is-a-file)
- [3. Files](03.md)
  - [3.1. Input/Output](03.md#31-inputoutput)
  - [3.2. Write games](03.md#32-write-games)
  - [3.3. Read games](03.md#33-read-games)
  - [3.4. Creating and removing files](03.md#34-creating-and-removing-files)
  - [3.5. Directory entries](03.md#35-directory-entries)
  - [3.6. Listing files in the shell](03.md#36-listing-files-in-the-shell)
  - [3.7. Buffered Input/Output](03.md#37-buffered-inputoutput)
- [4. Parent and Child](04.md)
  - [4.1. Running a new program](04.md#41-running-a-new-program)
  - [4.2. Process creation](04.md#42-process-creation)
  - [4.3. Shared or not?](04.md#43-shared-or-not)
  - [4.4. Race conditions](04.md#44-race-conditions)
  - [4.5. Executing another program](04.md#45-executing-another-program)
  - [4.6. Using both calls](04.md#46-using-both-calls)
  - [4.7. Waiting for children](04.md#47-waiting-for-children)
  - [4.8. Interpreted programs](04.md#48-interpreted-programs)
- [5. Talking Processes](05.md)
  - [5.1. Input/Output redirection](05.md#51-inputoutput-redirection)
  - [5.2. Conventions](05.md#52-conventions)
  - [5.3. Other redirections](05.md#53-other-redirections)
  - [5.4. Pipes](05.md#54-pipes)
  - [5.5. Using pipes](05.md#55-using-pipes)
  - [5.6. Notes and process groups](05.md#56-notes-and-process-groups)
  - [5.7. Reading, notes, and alarms](05.md#57-reading-notes-and-alarms)
  - [5.8. The file descriptor bulletin board](05.md#58-the-file-descriptor-bulletin-board)
  - [5.9. Delivering messages](05.md#59-delivering-messages)
- [6. Networking](06.md)
  - [6.1. Network connections](06.md#61-network-connections)
  - [6.2. Names](06.md#62-names)
  - [6.3. Making calls](06.md#63-making-calls)
  - [6.4. Providing services](06.md#64-providing-services)
  - [6.5. System services](06.md#65-system-services)
  - [6.6. Distributed computing](06.md#66-distributed-computing)
- [7. Resources and Names](07.md)
  - [7.1. Resource fork](07.md#71-resource-fork)
  - [7.2. Protecting from notes](07.md#72-protecting-from-notes)
  - [7.3. Environment in shell scripts](07.md#73-environment-in-shell-scripts)
  - [7.4. Independent children](07.md#74-independent-children)
  - [7.5. Name spaces](07.md#75-name-spaces)
  - [7.6. Local name space tricks](07.md#76-local-name-space-tricks)
  - [7.7. Device files](07.md#77-device-files)
  - [7.8. Unions](07.md#78-unions)
  - [7.9. Changing the name space](07.md#79-changing-the-name-space)
  - [7.10. Using names](07.md#710-using-names)
- [root](07.md)
- [kernel devices](07.md)
- [standard bin](07.md)
- [User mounts](07.md)
  - [7.11. Sand-boxing](07.md#711-sand-boxing)
  - [7.12. Distributed computing revisited](07.md#712-distributed-computing-revisited)
- [8. Using the Shell](08.md)
  - [8.1. Programs are tools](08.md#81-programs-are-tools)
  - [8.2. Lists](08.md#82-lists)
  - [8.3. Simple things](08.md#83-simple-things)
  - [8.4. Real programs](08.md#84-real-programs)
  - [8.5. Conditions](08.md#85-conditions)
  - [8.6. Editing text](08.md#86-editing-text)
  - [8.7. Moving files around](08.md#87-moving-files-around)
- [9. More tools](09.md)
  - [9.1. Regular expressions](09.md#91-regular-expressions)
- [root](09.md)
- [kernel devices](09.md)
  - [9.2. Sorting and searching](09.md#92-sorting-and-searching)
  - [9.3. Searching for changes](09.md#93-searching-for-changes)
  - [9.4. AWK](09.md#94-awk)
  - [9.5. Processing data](09.md#95-processing-data)
- [List of students in the random format for this semester](09.md)
- [you only know the format when you see it.](09.md)
- [List of students in the random format for this semester](09.md)
- [you only know the format when you see it.](09.md)
  - [9.6. File systems](09.md#96-file-systems)
- [10. Concurrency](10.md)
  - [10.1. Synchronization](10.md#101-synchronization)
  - [10.2. Locks](10.md#102-locks)
  - [10.3. Queueing locks](10.md#103-queueing-locks)
  - [10.4. Rendezvous](10.md#104-rendezvous)
  - [10.5. Sleep and wakeup](10.md#105-sleep-and-wakeup)
  - [10.6. Shared buffers](10.md#106-shared-buffers)
  - [10.7. Other tools](10.md#107-other-tools)
- [11. Threads and Channels](11.md)
  - [11.1. Threads](11.md#111-threads)
  - [11.2. Thread names](11.md#112-thread-names)
  - [11.3. Channels](11.md#113-channels)
  - [11.4. I/O in threaded programs](11.md#114-io-in-threaded-programs)
  - [11.5. Many to one communication](11.md#115-many-to-one-communication)
  - [11.6. Other calls](11.md#116-other-calls)
- [12. User Input/Output](12.md)
  - [12.1. Console input](12.md#121-console-input)
  - [12.2. Characters and runes](12.md#122-characters-and-runes)
  - [12.3. Mouse input](12.md#123-mouse-input)
  - [12.4. Devices for graphics](12.md#124-devices-for-graphics)
  - [12.5. Graphics](12.md#125-graphics)
  - [12.6. A graphic slider](12.md#126-a-graphic-slider)
  - [12.7. Keyboard input](12.md#127-keyboard-input)
  - [12.8. Drawing text](12.md#128-drawing-text)
  - [12.9. The window system](12.md#129-the-window-system)
- [13. Building a File Server](13.md)
  - [13.1. Disk storage](13.md#131-disk-storage)
  - [13.2. The file system protocol](13.md#132-the-file-system-protocol)
  - [13.3. Semaphores for Plan 9](13.md#133-semaphores-for-plan-9)
  - [13.4. Speaking 9P](13.md#134-speaking-9p)
  - [13.5. 9P requests](13.md#135-9p-requests)
  - [13.6. Semaphores](13.md#136-semaphores)
  - [13.7. Semaphores as files](13.md#137-semaphores-as-files)
  - [13.8. A program to make things](13.md#138-a-program-to-make-things)
  - [13.9. Debugging and testing](13.md#139-debugging-and-testing)
- [14. Security](14.md)
  - [14.1. Secure systems](14.md#141-secure-systems)
  - [14.2. The local machine](14.md#142-the-local-machine)
  - [14.3. Distributed security and authentication](14.md#143-distributed-security-and-authentication)
  - [14.4. Authentication agents](14.md#144-authentication-agents)
  - [14.5. Secure servers](14.md#145-secure-servers)
  - [14.6. Identity changes](14.md#146-identity-changes)
  - [14.7. Accounts and keys](14.md#147-accounts-and-keys)
  - [14.8. What now?](14.md#148-what-now)
- [References](15-references.md)
- [Post-Script](16-postscript.md)
