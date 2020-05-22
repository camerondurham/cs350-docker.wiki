## Debugging with CLion

You can use the Docker image for building and debugging while working on your favorite IDE on your local machine. This tutorial will go through setting things up with CLion, a Jetbrains IDE that you have a license to use as a student. Download it [here](https://www.jetbrains.com/clion/download/).

I'm grateful to [Jamie Smith](https://github.com/multiplemonomials) for setting up a CMake config for the xv6 assignments. You'll need to download the corresponding xv6-clion files [from Piazza](https://piazza.com/class/k54geyf9w235qb?cid=28) and place them in the `xv6-public-master` directory. Please follow his setup guide to setup CLion. Unfortunately, users after Spring 2020 won't be able to use these configs unless Jamie posts them on Github.

Next, we will setup a remote debugging configuration with the **running** Docker image. Make sure you execute `./run.sh start` for the next steps to work.

1. Create a new `GDB Remote Debug` configuration

Open `Preferences` and search or `Edit Configurations` and select the option.

2. Set configuration settings below

- `GDB`: Bundled GDB multiarch (may need to install `gdb` locally)
- 'target remote' args: `localhost:25000`
- Symbol file: `/YOUR-PATH/xv6-public-master/kernel`
- Sysroot: `/YOUR-PATH/xv6-public-master`
- Path Mappings (Remote to Local): `/xv6_docker/` to `/YOUR-PATH/xv6-public-master`

Your finished configuration should look something like this:

![debug_config](https://i.imgur.com/IzfggMx.png)

1. Setup your terminal in the IDE (optional)

Unfortunately, I don't yet have a way to seamlessly integrate the debugging environment with CLion. However, this following method is still fairly easy to setup. Open a terminal window in CLion and move to the `cs350-docker` folder. You might want to split the terminal screen on the bottom with the debugger window. You can adjust the window's position with the gear icon on the top right of a window.

![terminal](https://i.imgur.com/gn0kmsd.png)

1. (In Docker) run `make qemu-nox-gdb`

Make sure you're in a Docker shell and run the command to start a `gdb` session.

5. (In Clion) Set a breakpoint in the code (optional)

6. (In CLion) Start a remote debugging session

Make sure the configuration you made in `2` is selected and click the green bug icon:

![debug](https://i.imgur.com/Yu2CtXq.png)

It might take a while for the server to detect the port open from the Docker image, but a Debug window will eventually open in CLion and show you some very useful information about variables and registers!

![debugging](https://i.imgur.com/cy9L6Qz.png)