# Installing UPM

To install UPM, follow these instructions:

> [!WARNING]
> UPM does not support x86_32 and never will.

> [!WARNING]
> Python **needs** to be installed for UPM to install and work. Grab the installer from [here](https://www.python.org/ftp/python/3.14.4/python-3.14.4-amd64.exe)

## Windows

Open your terminal of choosing as an administrator and run this command:

```
curl https://raw.githubusercontent.com/universeOS-project/upm/refs/heads/main/installer/install.py > install.py && py install.py
```

> [!NOTE]
> If the above doesn't work, try replacing py with python or python3.
> If it still doesn't work open an issue with the output.

## Linux

> [!WARNING]
> Termux and Linux for ARM are not currently supported...yet.

Open your terminal of choosing and run this command:

```
curl https://raw.githubusercontent.com/universeOS-project/upm/refs/heads/main/installer/install.py > install.py; sudo python3 install.py
```

It will ask for your password because sudo. Type it in and let the installer install the installed version of UPM so it will be installed

> [!NOTE]
> If the above doesn't work, try replacing python3 with py or python.
> If it still doesn't work open an issue with the output.

## Testing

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

Next we will learn how to use UPM to install packages.
