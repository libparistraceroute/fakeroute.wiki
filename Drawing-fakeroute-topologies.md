1) [Install fakeroute](https://github.com/libparistraceroute/fakeroute/wiki/Installation) and `python-pydot` package.
  * Debian: run as root the following commands

```
aptitude update
aptitude safe-upgrade
aptitude install python-pydot
```

2) Go to the `fakeroute` directory and run plot by passing as parameter the fakeroute target IP (for instance `1.1.1.1`):

```
cd ~git/fakeroute/
./fakeroute/plot 1.1.1.1
```

3) You should see the following output:

```
I: Converting './targets/1.1.1.1-asymlb' into '1.1.1.1-asymlb.png'
```
