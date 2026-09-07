# 1.1 - Installing UPM

To install UPM, follow these instructions:

> [!CAUTION]
> UPM does not support x86_32 and never will.

> [!CAUTION]
> Python **needs** to be installed for UPM to install and work. Grab the installer from [here](https://www.python.org/ftp/python/3.14.4/python-3.14.4-amd64.exe)

> [!CAUTION]
> Versions of Python older than 3.6 will **NOT** work.

## 1.1.1 - Windows

> [!CAUTION]
> At minimum, to use this guide (for Windows), you need to have at least Windows 10. You can manually install UPM, but **some software might not run on Windows 7.** The minimum potential support is Windows Vista, but it **has not been tested.** If you encounter any issues with Windows Vista or Windows 7 open an issue and we'll take a look into it.

Open your terminal of choosing as an administrator and run this command:

```
curl https://raw.githubusercontent.com/universeOS-project/upm/refs/heads/main/installer/install.py > install.py && py install.py
```

> [!NOTE]
> If the above doesn't work, try replacing py with python or python3.
> If it still doesn't work open an issue with the output.

## 1.1.2 - Linux or Linux for ARM

> [!WARNING]
> Termux is not currently supported...yet.

Open your terminal of choosing and run this command:

```
curl https://raw.githubusercontent.com/universeOS-project/upm/refs/heads/main/installer/install.py > install.py; sudo python3 install.py
```

It will ask for your password because sudo. Type it in and let the installer install the installed version of UPM so it will be installed

Next, run ```sudo chown -R $USER:$USER /opt/upm```. If the installer didn't take 5 eons it won't ask you for your user password. If it does just enter it again.

> [!NOTE]
> If the above doesn't work, try replacing python3 with py or python.
> If it still doesn't work open an issue with the output.

## 1.1.3 - Testing

After the installer exits, reopen your terminal and run ```upm cheesecake```

> [!NOTE]
> Running this will not give you cheesecake.

If it says this:

```
Development info:
UniBIN: /opt/upm/usr/bin
UniCACHE: /opt/upm/var/cache
UniROOT: /opt/upm
```

or:

```
Development info:
UniBIN: C:\Windows\System32\drivers\opt\upm\usr\bin
UniCACHE: C:\Windows\System32\drivers\opt\upm\var\cache
UniROOT: C:\Windows\System32\drivers\opt\upm
```

...then it worked!

> [!NOTE]
> Another test you can run is ```upm install testpkg```. It doesn't install anything - just tests if UPM is properly parsing package info.

Next we will learn how to use UPM to install packages.

# 1.2 - Installing Packages

> [!WARNING]
> On fresh installs of UPM, nothing is cached, including package listings. Run ```upm update``` to refresh package listings.

To install packages, run this command:

```upm install package```

Some linux packages we have are:
```
supertux
```

And for linux on ARM:
```
muvm-bin
fex-bin
```

And for Windows:
```
bootice
```

Do note that this list might be missing packages.

# 1.3 - Searching for packages

To search for packages, use ```upm search```. It's the same as ```upm install``` but with search instead of install. (e.g. ```upm search bootice```)

> [!WARNING]
> Search is incredibly half-baked. It isn't helpful at all.

# 1.4 - Adding repositories

To add repositories, for instance, the universeOS Community Package Repositories, follow these instructions:

## 1.4.1 - Windows

Open the run box, then type in this command:

```
notepad C:\Windows\System32\drivers\opt\upm\etc\repos.json
```
Then do NOT just press enter. HOLD CTRL+SHIFT FIRST, THEN you can press enter. A UAC popup will appear for notepad. Click yes. Without this you would NOT be able to edit the configuration. Probably.

It will look something like this:

```
{
    "donottouch": "lemon",
    "repos": {
        "tzor": "https://universeOS-project.github.io/packages/tzor"
    }
}
```

> [!CAUTION]
> DO NOT TOUCH THE LEMON. UPM WILL NOT WORK WITHOUT IT.

To add uCRP, add a comma to the end of the last entry in repos, then type this under it:

```
"uCRP": "https://universeOS-project.github.io/uCRP"
```

It should look like this afterwards:

```
{
    "donottouch": "lemon",
    "repos": {
        "tzor": "https://universeOS-project.github.io/packages/tzor",
        "uCRP": "https://universeOS-project.github.io/uCRP"
    }
}
```

Then save and exit Notepad, run ```upm update```, and you're done!

## 1.4.2 - Linux or Linux on ARM

Open a terminal (such as Konsole) and run this command:

```
nano /opt/upm/etc/upm/repos.json
```

It will look something like this:

```
{
    "donottouch": "lemon",
    "repos": {
        "tzor": "https://universeOS-project.github.io/packages/tzor"
    }
}
```

> [!CAUTION]
> DO NOT TOUCH THE LEMON. UPM WILL NOT WORK WITHOUT IT.

To add uCRP, add a comma to the end of the last entry in repos, then type this under it:

```
"uCRP": "https://universeOS-project.github.io/uCRP"
```

It should look like this afterwards:

```
{
    "donottouch": "lemon",
    "repos": {
        "tzor": "https://universeOS-project.github.io/packages/tzor",
        "uCRP": "https://universeOS-project.github.io/uCRP"
    }
}
```

Then press Ctrl+O, press enter, then press Ctrl+X.

Now that you're back in your terminal, run ```upm update``` and you're done!
