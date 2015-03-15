# Page of Ideas
### General JSON Format Tree

Trying to get an idea of the format followed for our 'Rices'.
```
[RiceDex] - List Of All Software And Software Profiles
    [userName.conf] - User config, tracks installed and active software:rices
        active:
            software1:rice3
        non-active:
            software1:rice1
            software2:rice2
    [software-name] - Software INDEX
        [rice0]
            [core-files]
                [sysinfo.json]
                [config1]
                [config2]
                [config3]
            [non-core-files]
                [otherFile]
```