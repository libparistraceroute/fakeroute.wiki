

# Installation

1) Install needed packages
  * Debian: run as root the following commands:

```shell
apt update
apt safe-upgrade
apt install git python python-setuptools python-netfilter python-nfqueue python-dpkt
```

  * Note: if a python module is not available, no worries, `setup.py` will install it automatically (see step 3).

2) [Install `libparistraceroute`](https://github.com/libparistraceroute/libparistraceroute/wiki/Installation). We recommend you to use `git` and to install the last version of `libparistraceroute`.

3) Get the sources:

```shell
mkdir ~/git
cd ~/git
git clone https://github.com/libparistraceroute/fakeroute.git
```

4) Then run as root:

```shell
cd ~/git/fakeroute
python setup.py install
```

This will install missing python module and configure `fakeroute`.
