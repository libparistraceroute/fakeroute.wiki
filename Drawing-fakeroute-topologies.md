1. [Install `fakeroute`](https://github.com/libparistraceroute/fakeroute/wiki/Installation) and `python-pydot` packages.
  * **Debian:** run as root the following commands

```shell
apt update
apt upgrade
apt install python-pydot
```

2. Go to the `fakeroute` directory and run the `plot` script by passing as parameter the fakeroute target IP (for instance `1.1.1.1`):

```shell
cd ~git/fakeroute/
./fakeroute/plot 1.1.1.1
```

3. You should see the following output:

```
I: Converting './targets/1.1.1.1-asymlb' into '1.1.1.1-asymlb.png'
```
