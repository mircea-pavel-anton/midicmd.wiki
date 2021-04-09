Once the binary is accessible on your system, i.e. once you can type `midicmd` from your terminal and it runs the program, the first step should be to run through the setup wizard. You can do that via

``` bash
sudo midicmd init
```

This command will create the `systemd` service files, will prompt you to select an input device and create a config file under `/etc/midicmd.conf`.

Once the process has been completed, you can now freely use the program as you see fit.

For more detials, see the `Available Functionality` page