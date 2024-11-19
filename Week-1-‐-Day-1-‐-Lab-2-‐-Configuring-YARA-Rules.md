# Task 1

On the Desktop, right click HiWorld.zip and select Extract to HiWorld\.

![Task 1](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Configuring%20YARA%20Rules/Task%201.png)

# Task 2

Open Powershell, navigate to C:\Users\Administrator\Desktop\ClamAV. Then, execute .\clamscan.exe -v C:\Users\Administrator\Desktop\HiWorld\HiWorld.exe.

![Task 2](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Configuring%20YARA%20Rules/Task%202.png)

# Task 3

Use the File Explorer and navigate to C:\Users\Administrator\Desktop\HiWorld. Then, run the HiWorld.exe and read the output of the application.

![Task 3](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Configuring%20YARA%20Rules/Task%203.png)

# Task 4

On the Desktop, launch HxD, select File > Open, and navigate to C:\Users\Administrator\Desktop\HiWorld\HiWorld.exe. Click on Open.

![Task 4](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Configuring%20YARA%20Rules/Task%204.png)

# Task 5

In HxD, press Ctrl + f, type Create a YARA rule, select the Search direction > All, and click Ok. Right click the highlighted text and select Copy.

![Task 5](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Configuring%20YARA%20Rules/Task%205.png)

# Task 6

On the Desktop, Launch  Notepad++, write the text mentioned in the code snipped below, and replace the <hex> with  the text copied in the previous task. Lastly, in Notepad++, click File, Select Save As, and save the file with the name hiworld.yar in the following path c:\Users\Administrator\Desktop\ClamAV\database.
```
rule HiWorld
{
    strings:
        $text_string = "Create a YARA rule"
        $hex_string = { <hex> }
    condition:
        $text_string or $hex_string
}
```

![Task 6](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Configuring%20YARA%20Rules/Task%206.png)

# Task 7

Repeat the step from Task #2. Open Powershell, navigate to C:\Users\Administrator\Desktop\ClamAV. Then, execute .\clamscan.exe -v C:\Users\Administrator\Desktop\HiWorld\HiWorld.exe.

![Task 7](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Configuring%20YARA%20Rules/Task%207.png)

# Task 8

In Powershell, execute .\clamscan.exe -v C:\Users\Administrator\Desktop\HiWorld\HiWorld.exe --remove, to remove the infected file.

![Task 8](https://github.com/Justin-Boyd/DCI/blob/main/Images/Labs/Configuring%20YARA%20Rules/Task%208.png)