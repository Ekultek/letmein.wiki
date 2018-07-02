# letmein usage

## Running without a flag will drop you straight to the help menu:
```
(letmein) TBG-a0216:letmein admin$ python letmein.py


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[12:31:06][INFO] initializing
[12:31:08][PROMPT] enter your encryption key, 3 tries left: 
[12:31:14][FATAL] no arguments passed, dropping to help page
usage: ./letmein -[S|W|R|u|s] [REGEX|INFO STRING] [-pP|iI] [PASSWORD|INFO] [--clean|no-prompt|answer] [ANSWER]

optional arguments:
  -h, --help            show this help message and exit

mandatory:
  arguments that must be passed to run the program

  -S, --show-all        display all stored passwords
  -s INFORMATION-STRING, --show INFORMATION-STRING
                        provided the information string stored alongside the
                        password to show the stored password
  -R REGEX, --regex REGEX
                        provided a string that will be searched as a regular
                        expression and pull all the passwords that match the
                        given expression
  -W, --store           store a password in the database
  -u INFO, --update INFO
                        update an existing password by looking for the
                        associated information string

information:
  arguments you can pass to provide information

  -p PASSWORD, -P PASSWORD, --password PASSWORD
                        provide a plaintext password to store
                        (*default=prompt)
  -i INFORMATION, -I INFORMATION, --info INFORMATION
                        provide information about the password to store
                        alongside (*default=prompt)

misc:
  arguments that don't fit into any other category

  --clean               erase everything in the home folder
  --no-prompt           don't prompt to display the passwords in plaintext
  --answer ANSWER       pass the prompt answer in conjunction with `--no-
                        prompt`
(letmein) TBG-a0216:letmein admin$ 
```

## Creating an encryption key

During the first run, an encryption key is created along with your master password:

```
(letmein) TBG-a0216:letmein admin$ python letmein.py


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[12:36:07][INFO] initializing
[12:36:07][PROMPT] you have not provided an encryption key, please provide one: 
[12:36:16][INFO] key has been stored successfully and securely. you will be given three attempts to successfully enter your stored key at each login, after three failed attempts all data in the programs home directory will be securely erased. you will need to re-run the application now.
(letmein) TBG-a0216:letmein admin$ 
```

## Storing passwords

To store a password, you just need to pass a flag and you will be prompted for the information

```
(letmein) TBG-a0216:letmein admin$ python letmein.py -W


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[12:37:42][INFO] initializing
[12:37:44][PROMPT] enter your encryption key, 3 tries left: 
[12:37:54][INFO] key accepted!
[12:37:54][PROMPT] enter the information string associated with this password: eku/testpass1
[12:38:04][PROMPT] enter the password to store: 
[12:38:10][INFO] password stored successfully
(letmein) TBG-a0216:letmein admin$ 
```

You can skip the prompts by providing the information flag (`-i/-I/--info`) and the password flag (`-p/-P/--password`) respectively:

```
(letmein) TBG-a0216:letmein admin$ python letmein.py -W -P password123456 -I eku/testpass2


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[12:39:21][INFO] initializing
[12:39:22][PROMPT] enter your encryption key, 3 tries left: 
[12:39:35][INFO] key accepted!
[12:39:37][INFO] password stored successfully
(letmein) TBG-a0216:letmein admin$ 
```

## Showing all passwords

Showing all passwords is simple an easy, when the function that displays the passwords is executed it will warn you that all passwords will be displayed in plaintext, if you select know the passwords will be displayed masked, if you select yes they will be shown in plain text. You can bypass this prompt with the `--no-prompt` flag (default answer is "n") and provide your own answer with the `--answer` flag:

```
(letmein) TBG-a0216:letmein admin$ python letmein.py -S


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[13:17:34][INFO] initializing
[13:17:36][PROMPT] enter your encryption key, 3 tries left: 
[13:17:41][INFO] key accepted!
[13:17:41][INFO] gathered 2 password(s) total
[13:17:41][INFO] decrypting stored information
[13:17:41][PROMPT] display plaintext?[y/N] y
[13:17:46][WARNING] all output is displayed in plaintext
------------------------------
INFO: eku/testpass1                     STORED PASSWORD: password123                             
INFO: eku/testpass2                     STORED PASSWORD: password123456                          
------------------------------
(letmein) TBG-a0216:letmein admin$ 
```
---
```
(letmein) TBG-a0216:letmein admin$ python letmein.py -S --no-prompt


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[13:18:42][INFO] initializing
[13:18:44][PROMPT] enter your encryption key, 3 tries left: 
[13:18:48][INFO] key accepted!
[13:18:48][INFO] gathered 2 password(s) total
[13:18:48][INFO] decrypting stored information
------------------------------
INFO: eku/testpass1                     STORED PASSWORD(hidden): *******                                 
INFO: eku/testpass2                     STORED PASSWORD(hidden): *******                                 
(letmein) TBG-a0216:letmein admin$ 
```
---
```
(letmein) TBG-a0216:letmein admin$ python letmein.py -S --no-prompt --answer y


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[13:19:06][INFO] initializing
[13:19:08][PROMPT] enter your encryption key, 3 tries left: 
[13:19:12][INFO] key accepted!
[13:19:12][INFO] gathered 2 password(s) total
[13:19:12][INFO] decrypting stored information
[13:19:12][WARNING] all output is displayed in plaintext
------------------------------
INFO: eku/testpass1                     STORED PASSWORD: password123                             
INFO: eku/testpass2                     STORED PASSWORD: password123456                          
------------------------------
(letmein) TBG-a0216:letmein admin$ 
```

## Searching for a password

You can search for certain passwords multiple ways, by searching for a specific string:

```
(letmein) TBG-a0216:letmein admin$ python letmein.py -s "'eku/testpass1'"


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[13:31:57][INFO] initializing
[13:31:59][PROMPT] enter your encryption key, 3 tries left: 
[13:32:03][INFO] key accepted!
[13:32:03][INFO] found what you are looking for
[13:32:03][PROMPT] display plaintext?[y/N] n
------------------------------
INFO: eku/testpass1                     STORED PASSWORD(hidden): *******                                 
(letmein) TBG-a0216:letmein admin$ 
```

Or by searching with a regular expression:

```
(letmein) TBG-a0216:letmein admin$ python letmein.py -R eku


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[13:33:05][INFO] initializing
[13:33:07][PROMPT] enter your encryption key, 3 tries left: 
[13:33:16][INFO] key accepted!
[13:33:16][INFO] a total of 2 item(s) matched your search
[13:33:16][PROMPT] display plaintext?[y/N] n
------------------------------
INFO: eku/testpass1                     STORED PASSWORD(hidden): *******                                 
INFO: eku/testpass2                     STORED PASSWORD(hidden): *******                                 
(letmein) TBG-a0216:letmein admin$ 
```

As you can see the most cost effective way is to search with a regular expression.

## Updating passwords

Updating a password is very simple, just pass a string and begin your search:

```
(letmein) TBG-a0216:letmein admin$ python letmein.py -u eku


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[13:35:31][INFO] initializing
[13:35:32][PROMPT] enter your encryption key, 3 tries left: 
[13:35:36][INFO] key accepted!
[13:35:36][INFO] 2 possible passwords found to edit
[0] eku/testpass1
[1] eku/testpass2
[13:35:36][PROMPT] choose an item to edit[0-1]: 1
[13:35:40][PROMPT] enter the new information for the update: eku/testpass3
[13:35:47][PROMPT] enter the new password to update: 
[13:35:53][INFO] password updated successfully
```

And then we can verify the update by searching for our new information string:
```
(letmein) TBG-a0216:letmein admin$ python letmein.py -s "'eku/testpass3'"


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[13:36:06][INFO] initializing
[13:36:08][PROMPT] enter your encryption key, 3 tries left: 
[13:36:12][INFO] key accepted!
[13:36:12][INFO] found what you are looking for
[13:36:12][PROMPT] display plaintext?[y/N] y
[13:36:14][WARNING] all output is displayed in plaintext
------------------------------
INFO: eku/testpass3                     STORED PASSWORD: another test password                   
------------------------------
(letmein) TBG-a0216:letmein admin$ 
```

## Worst case scenario

If a worst case scenario happens, there is a potential fix for this issue. You can delete everything in the projects home directory:

```
(letmein) TBG-a0216:letmein admin$ python letmein.py --clean


   __      _                _____      
  / /  ___| |_  /\/\   ___  \_   \ 
 / /  / _ \ __|/    \ / _ \  / /\/ '_ \  
/ /__|  __/ |_/ /\/\ \  __/\/ /_ | | | | 
\____/\___|\__\/    \/\___\____/ |_| |_| [][][][]
Version: v0.0.1.1


[13:37:56][INFO] initializing
[13:37:58][PROMPT] enter your encryption key, 3 tries left: 
[13:38:02][INFO] key accepted!
[13:38:02][INFO] all data has been deleted
(letmein) TBG-a0216:letmein admin$ 
```