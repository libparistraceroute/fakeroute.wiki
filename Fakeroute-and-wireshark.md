To observe packet handled and returned by `fakeroute`:

1) Install wireshark
* Debian: run as root:

```
aptitude update
aptitude safe-upgrade
aptitude install wireshark
```

2) Run `wireshark` with sufficient grants. This can be achieved via `gksudo` or `kdesudo`:

`̀`̀̀
kdesudo wireshark &
`̀`̀̀

3) Sniff `lo` interface. You can add some filters (for instance related to the target IP).