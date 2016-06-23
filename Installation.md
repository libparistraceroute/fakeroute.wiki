# Installation

1) Install needed packages
  * Debian: run as root the following commands:

```
aptitude update
aptitude safe-upgrade
aptitude install git python python-setuptools python-netfilter python-nfqueue python-dpkt
```

  * Note: if a python module is not available, no worries, `setup.py` will install it automatically (see step 3).

2) Get the sources:

```
mkdir ~/git
cd ~/git
git clone https://github.com/libparistraceroute/fakeroute.git
```

3) Then run as root:

```
cd ~/git/fakeroute
python setup.py install
```

This will install missing python module and configure `fakeroute`.
