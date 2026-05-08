# jagastarkPS C:\WINDOWS\system32> mkdir my_folder


    Directory: C:\WINDOWS\system32


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----          5/8/2026   9:53 PM                my_folder


PS C:\WINDOWS\system32> cd my_folder
PS C:\WINDOWS\system32\my_folder> hello from my_file > my_file.txt
hello : The term 'hello' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the
path is correct and try again.
At line:1 char:1
+ hello from my_file > my_file.txt
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (hello:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\my_folder> "hello from my_file" > my_file.txt
PS C:\WINDOWS\system32\my_folder> "hello from another_file" > another_file.txt
PS C:\WINDOWS\system32\my_folder> get-content another_file.txt>> my_file.txt
Get-Content : A positional parameter cannot be found that accepts argument 'my_file.txt'.
At line:1 char:1
+ get-content another_file.txt>> my_file.txt
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidArgument: (:) [Get-Content], ParameterBindingException
    + FullyQualifiedErrorId : PositionalParameterNotFound,Microsoft.PowerShell.Commands.GetContentCommand

PS C:\WINDOWS\system32\my_folder> get-content Another_file.txt >> my_file.txt
PS C:\WINDOWS\system32\my_folder> get_content My_file.txt
get_content : The term 'get_content' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included,
verify that the path is correct and try again.
At line:1 char:1
+ get_content My_file.txt
+ ~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (get_content:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\my_folder> get-content my_file.txt
hello from my_file
hello from another_file
PS C:\WINDOWS\system32\my_folder> hello from my_file
hello : The term 'hello' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the
path is correct and try again.
At line:1 char:1
+ hello from my_file
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (hello:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\my_folder> ls


    Directory: C:\WINDOWS\system32\my_folder


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----          5/8/2026   9:55 PM             52 another_file.txt
-a----          5/8/2026   9:57 PM             92 my_file.txt


PS C:\WINDOWS\system32\my_folder> 20 foreach-object { New-item "file$_.txt" -Itemtypoe file }
At line:1 char:4
+ 20 foreach-object { New-item "file$_.txt" -Itemtypoe file }
+    ~~~~~~~~~~~~~~
Unexpected token 'foreach-object' in expression or statement.
    + CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordException
    + FullyQualifiedErrorId : UnexpectedToken

PS C:\WINDOWS\system32\my_folder> .. 20 foreach-object { New-item "file$_.txt" -Itemtypoe file }
.. : The term '..' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the path
is correct and try again.
At line:1 char:1
+ .. 20 foreach-object { New-item "file$_.txt" -Itemtypoe file }
+ ~~
    + CategoryInfo          : ObjectNotFound: (..:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\my_folder> ..5/ foreach-object { Rename-Item "file$_.txt" "file$_.yml"}
..5/ : The term '..5/' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the
path is correct and try again.
At line:1 char:1
+ ..5/ foreach-object { Rename-Item "file$_.txt" "file$_.yml"}
+ ~~~~
    + CategoryInfo          : ObjectNotFound: (..5/:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\my_folder> ls


    Directory: C:\WINDOWS\system32\my_folder


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----          5/8/2026   9:55 PM             52 another_file.txt
-a----          5/8/2026   9:57 PM             92 my_file.txt


PS C:\WINDOWS\system32\my_folder> 1..20 Foreach-object { new-Item "file$_.txt"  -Itemtype file }
At line:1 char:7
+ 1..20 Foreach-object { new-Item "file$_.txt"  -Itemtype file }
+       ~~~~~~~~~~~~~~
Unexpected token 'Foreach-object' in expression or statement.
    + CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordException
    + FullyQualifiedErrorId : UnexpectedToken

PS C:\WINDOWS\system32\my_folder> 1..20 | ForEach-Object { New-Item -Path "file$_.txt" -ItemType File }
>>


    Directory: C:\WINDOWS\system32\my_folder


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----          5/8/2026  10:11 PM              0 file1.txt
-a----          5/8/2026  10:11 PM              0 file2.txt
-a----          5/8/2026  10:11 PM              0 file3.txt
-a----          5/8/2026  10:11 PM              0 file4.txt
-a----          5/8/2026  10:11 PM              0 file5.txt
-a----          5/8/2026  10:11 PM              0 file6.txt
-a----          5/8/2026  10:11 PM              0 file7.txt
-a----          5/8/2026  10:11 PM              0 file8.txt
-a----          5/8/2026  10:11 PM              0 file9.txt
-a----          5/8/2026  10:11 PM              0 file10.txt
-a----          5/8/2026  10:11 PM              0 file11.txt
-a----          5/8/2026  10:11 PM              0 file12.txt
-a----          5/8/2026  10:11 PM              0 file13.txt
-a----          5/8/2026  10:11 PM              0 file14.txt
-a----          5/8/2026  10:11 PM              0 file15.txt
-a----          5/8/2026  10:11 PM              0 file16.txt
-a----          5/8/2026  10:11 PM              0 file17.txt
-a----          5/8/2026  10:11 PM              0 file18.txt
-a----          5/8/2026  10:11 PM              0 file19.txt
-a----          5/8/2026  10:11 PM              0 file20.txt


PS C:\WINDOWS\system32\my_folder> 1..5 | ForEach-Object { New-Item -Path "file$_.txt" -ItemType File }
>>
New-Item : The file 'C:\WINDOWS\system32\my_folder\file1.txt' already exists.
At line:1 char:25
+ 1..5 | ForEach-Object { New-Item -Path "file$_.txt" -ItemType File }
+                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : WriteError: (C:\WINDOWS\system32\my_folder\file1.txt:String) [New-Item], IOException
    + FullyQualifiedErrorId : NewItemIOError,Microsoft.PowerShell.Commands.NewItemCommand

New-Item : The file 'C:\WINDOWS\system32\my_folder\file2.txt' already exists.
At line:1 char:25
+ 1..5 | ForEach-Object { New-Item -Path "file$_.txt" -ItemType File }
+                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : WriteError: (C:\WINDOWS\system32\my_folder\file2.txt:String) [New-Item], IOException
    + FullyQualifiedErrorId : NewItemIOError,Microsoft.PowerShell.Commands.NewItemCommand

New-Item : The file 'C:\WINDOWS\system32\my_folder\file3.txt' already exists.
At line:1 char:25
+ 1..5 | ForEach-Object { New-Item -Path "file$_.txt" -ItemType File }
+                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : WriteError: (C:\WINDOWS\system32\my_folder\file3.txt:String) [New-Item], IOException
    + FullyQualifiedErrorId : NewItemIOError,Microsoft.PowerShell.Commands.NewItemCommand

New-Item : The file 'C:\WINDOWS\system32\my_folder\file4.txt' already exists.
At line:1 char:25
+ 1..5 | ForEach-Object { New-Item -Path "file$_.txt" -ItemType File }
+                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : WriteError: (C:\WINDOWS\system32\my_folder\file4.txt:String) [New-Item], IOException
    + FullyQualifiedErrorId : NewItemIOError,Microsoft.PowerShell.Commands.NewItemCommand

New-Item : The file 'C:\WINDOWS\system32\my_folder\file5.txt' already exists.
At line:1 char:25
+ 1..5 | ForEach-Object { New-Item -Path "file$_.txt" -ItemType File }
+                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : WriteError: (C:\WINDOWS\system32\my_folder\file5.txt:String) [New-Item], IOException
    + FullyQualifiedErrorId : NewItemIOError,Microsoft.PowerShell.Commands.NewItemCommand

PS C:\WINDOWS\system32\my_folder> get-childitem | sort-object


    Directory: C:\WINDOWS\system32\my_folder


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----          5/8/2026   9:55 PM             52 another_file.txt
-a----          5/8/2026  10:11 PM              0 file1.txt
-a----          5/8/2026  10:11 PM              0 file10.txt
-a----          5/8/2026  10:11 PM              0 file11.txt
-a----          5/8/2026  10:11 PM              0 file12.txt
-a----          5/8/2026  10:11 PM              0 file13.txt
-a----          5/8/2026  10:11 PM              0 file14.txt
-a----          5/8/2026  10:11 PM              0 file15.txt
-a----          5/8/2026  10:11 PM              0 file16.txt
-a----          5/8/2026  10:11 PM              0 file17.txt
-a----          5/8/2026  10:11 PM              0 file18.txt
-a----          5/8/2026  10:11 PM              0 file19.txt
-a----          5/8/2026  10:11 PM              0 file2.txt
-a----          5/8/2026  10:11 PM              0 file20.txt
-a----          5/8/2026  10:11 PM              0 file3.txt
-a----          5/8/2026  10:11 PM              0 file4.txt
-a----          5/8/2026  10:11 PM              0 file5.txt
-a----          5/8/2026  10:11 PM              0 file6.txt
-a----          5/8/2026  10:11 PM              0 file7.txt
-a----          5/8/2026  10:11 PM              0 file8.txt
-a----          5/8/2026  10:11 PM              0 file9.txt
-a----          5/8/2026   9:57 PM             92 my_file.txt


PS C:\WINDOWS\system32\my_folder> selct-object -first 5
selct-object : The term 'selct-object' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included,
verify that the path is correct and try again.
At line:1 char:1
+ selct-object -first 5
+ ~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (selct-object:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\WINDOWS\system32\my_folder> select-object -first 5
PS C:\WINDOWS\system32\my_folder>
