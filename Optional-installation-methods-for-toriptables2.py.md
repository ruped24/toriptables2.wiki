```diff
- Note for toriptables3: Replace toriptables2 with toriptables3.
```
---

## [Git clone installation](https://drive.google.com/file/d/1SUePaeZeQPHUHR615RG3aOpdjkWCs8pr/view?usp=sharing):
<details><summary>Expand for git clone commands</summary>
<p>

1. `sudo apt install tor`
1. `sudo systemctl enable tor`
1. `sudo systemctl start tor`
1. `git clone https://github.com/ruped24/toriptables2`
1. `cd toriptables2/`
1. `sudo mv toriptables2.py /usr/local/bin/`
1. `cd -`

</details>

:small_red_triangle_down: kali Linux one-liner installation

```bash
sudo apt-get update && sudo apt-get install -y tor && sudo systemctl enable tor && sudo systemctl start tor && git clone https://github.com/ruped24/toriptables2 && cd toriptables2 && sudo mv toriptables2.py /usr/local/bin/ && cd - && rm -rf toriptables2  && sudo toriptables2.py
```

---

## [Wget download installation](https://drive.google.com/file/d/0B79r4wTVj-CZNndrWVNlUktxeEk/view):

<details><summary>Expand for wget download commands</summary>

1. `sudo apt-get update`

1. `sudo apt-get install tor`

1. `wget` https://raw.githubusercontent.com/ruped24/toriptables2/master/toriptables2.py

</details>

---

### Executing toriptables2.py as a standalone executable:

<details><summary>Expand for Executing toriptables2.py as a standalone executable</summary>

1. `sudo cp -var toriptables2.py /usr/local/bin/`

1. `cd /usr/local/bin`

1. `sudo chown root.root toriptables2.py`

1. `sudo chmod +x toriptables2.py`

1. `cd ~ `

1. `sudo toriptables2.py -h`

```
usage: toriptables2.py [-h] [-l] [-f] [-r] [-i]

Tor Iptables script for loading and unloading iptables rules

optional arguments:
  -h, --help     show this help message and exit
  -l, --load     This option will load tor iptables rules
  -f, --flush    This option flushes the iptables rules to default
  -r, --refresh  This option will change the circuit and gives new IP
  -i, --ip       This option will output the current public IP address
```
</details>

---

### Executing toriptables2 module as a script:

<details><summary>Expand for Executing toriptables2 module as a script</summary>

1. `sudo cp -var toriptables2.py /usr/local/lib/python2.7/dist-packages/`

1. `cd /usr/local/lib/python2.7/dist-packages`

1. `sudo chown root.staff toriptables2.py`

1. `sudo chmod 644 toriptables2.py`

1. `cd ~`

1. `sudo python -m toriptables2 -h`

```
usage: toriptables2.py [-h] [-l] [-f] [-r] [-i]

Tor Iptables script for loading and unloading iptables rules

optional arguments:
  -h, --help     show this help message and exit
  -l, --load     This option will load tor iptables rules
  -f, --flush    This option flushes the iptables rules to default
  -r, --refresh  This option will change the circuit and gives new IP
  -i, --ip       This option will output the current public IP address
```
```
┌─[kali@kali]─[~]
└──╼1 (00:03:16) >> sudo python -m toriptables2 -l
 [+] Anonymizer status [ON]
 [*] Getting public IP, please wait...
 [+] Your IP is 185.38.14.171
┌─[kali@kali]─[~]
└──╼2 (00:03:39) >>
```
</details>

---

### Installing toriptables2 and toriptables3 binaries:
<details><summary>Expand for Installing toriptables2 and toriptables3 binaries</summary>
<br>

[► **toriptables2 AppImage and Binary**](https://github.com/ruped24/toriptables2/releases/tag/2-2.1)

[► **toriptables3 AppImage**](https://github.com/ruped24/toriptables3/releases/tag/v3.0)

</details>

***

### Unsupported toriptables2 third-party Debian package:
<details><summary>Expand for unsupported toriptables2 third-party Debian package</summary>
<br>

► **Debian package [toriptables2_2.1_all.deb](https://repo.vitexsoftware.cz/pool/bionic/main/t/toriptables2/toriptables2_2.1_all.deb) and [3thparty repository](https://repo.vitexsoftware.cz/pool/bionic/main/t/toriptables2/)**:warning: 

</details>

***

```diff
! toriptables2 and toriptables3 AppImages are now available.
```