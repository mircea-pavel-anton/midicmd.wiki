The program has 4 main commands:

- `midicmd [OPTION]`: Handles functionality when it comes to running the service
- `midicmd device [OPTION]`: Handles midi devices
- `midicmd command [OPTION]`: Handles macros
- `midicmd feedback [OPTION]`: Handles the midi feedback

> Note: All commands support `help` as an `[OPTION]`. Run that for a quick summary on what are all the available options.

<br>

## `midicmd [OPTION]`

Running this command provides you with a way to manage the `midicmd` service itself.

The available options are:

- *`start`: will start the service in the background
- *`stop`: will stop the service, if it is running
- *`enable`: will enable the service to run on startup, so it's always running when you log in
- *`disable`: will disable the service to run on startup, so you have to manually run `start` whenever you want to use it.
- `status`: tells you whether or not the service is currently running
- `run`: will start the service in the foreground
- *`init`: will run the initialization wizard

> Note: the `start` and `stop` commands are merely wrappers for `systemctl start/stop midicmd.service`  

> Note: the `enable` and `disable` commands are wrappers for `systemctl enable/disable midicmd.service`

<br>

## `midicmd device [OPTION]`

This command provides you with the means to handle all the connected MiDi devices.

The available options are:

- `list`: will show you a list of all the MiDi devices that are connected to the computer
- *`set`: will show you a list of all the MiDi devices, just like `list`, and then will prompt you to select one for this program to bind to
- *`set [OPTION]`: allows you to directly set the device, if you know the id  
    For example, if you just ran `midicmd device list`, you can run `midicmd device set 2` to bind to the second device, instead of `midicmd device set` to not get all the devices printed again.
- `status`: will print out the device this program is currently bound to

<br>

## `midicmd command [OPTION]`

This command provides you with a way to handle macros, such as adding and removing them from the config file.

Available options:

- *`add`: Will run you through the wizard to add a new macro to the config file
- `list`: Will print out all the macros you configured so far
- *`remove`: Will run you through the wizard to remove an already assigned macro

<br>

## `midicmd feedback [OPTION]`

This command turns on/off the midi feedback in the config file.

Available options:

- *`enable`: enables midi feedback
- *`disable`: disables midi feedback
- `status`: Shows the current status of midi feedback

<br>

### What is MiDi feedback?

Some devices, such as the Novation Launchpad, can respond to incoming MiDi events by lighting up the LEDs under each key/button. In that case, it may be useful to enable midi feedback so that all the keys that have macros assigned to them light up.

--- 

> Note: All commands support the UNIX style options too, so `list` can be replaced by `ls`, `remove` by `rm` and `status` by `ps`.

> Note: All the options marked with '*' require elevated privileges to be ran.
