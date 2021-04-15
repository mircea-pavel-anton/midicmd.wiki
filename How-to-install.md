## Precompiled binaries

The recommended way to install is to download one of the precompiled binaries available in the [releases page](https://github.com/mikeanth-dev/midicmd/releases).  

Once you downloaded the binary file, all is left is to copy it to `/usr/local/bin`:

``` bash
sudo mv midicmd /usr/local/bin/midicmd
sudo chmod +x /usr/local/bin/midicmd
```

## Building from source

If you're feeling adventurous, however, or if we don't provide the required arch for your system, feel free to build from source.  
To do that, simply clone this repo, install the prerequisites, and then run `make build`. You should now see an executable in that same directory.

``` bash
# Clone the repo
git clone https://github.com/mikeanth-dev/midicmd

# Install the prerequisites
sudo apt install g++ make;

# Run make in the cloned repo
cd midicmd
make install
```