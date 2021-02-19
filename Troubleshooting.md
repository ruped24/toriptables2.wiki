:warning:  **[Tor's IP Endpoint](https://www.isitdownrightnow.com/check.torproject.org.html) is down right now**. :angry:
---

Try one of these solutions until https://check.torproject.org/api/ip is back online.

One of the below solutions should solve the current  Getting public IP, please wait... loop problem. 

:100:  [[~~Fixed~~](https://github.com/ruped24/toriptables2/commit/ec6b2def78b9607141abc5d09890beaa36903feb)] Download the latest updated version of [toriptables2](https://github.com/ruped24/toriptables2) or [toriptables3](https://github.com/ruped24/toriptables3).


:100: [Hack]  A quick _workaround_ is to change the **retries** from [**12**](https://github.com/ruped24/toriptables2/blob/d48aefaa2c86789faa583b60271961f9608279fb/toriptables2.py#L103) to 1 or 2.   

:100: 
[Fixed] You can download _this_ **[toriptables2-x86_64.AppImage](https://www.dropbox.com/s/l4krec3xrb3ankn/toriptables2-x86_64.AppImage?dl=0)** - [AppImage](https://appimage.org/) with the new IP [Endpoint](https://api.ipify.org/?format=json). 

***

### Getting Public IP:
<details><summary>Expand for Public IP issues</summary>

* Still waiting for IP address... fail after [12](https://github.com/ruped24/toriptables2/blob/d48aefaa2c86789faa583b60271961f9608279fb/toriptables2.py#L103) retries.

* Still waiting for IP address... get IP after [12](https://github.com/ruped24/toriptables2/blob/d48aefaa2c86789faa583b60271961f9608279fb/toriptables2.py#L103) retries.

```
Still waiting for IP address...
Still waiting for IP address...
[!] Can't get public ip address!
```


**The Fix:**

Possible endpoint issue. Test the active IP endpoint status.
<details><summary>Expand for command to test the active IP endpoint status</summary>
<br>

:green_circle: `time curl -s https://api.ipify.org/?format=json | python2 -c "import sys,json; sys.stdout.write(json.load(sys.stdin)['ip'])"`


:red_circle: `time curl -s https://check.torproject.org/api/ip | python2 -c "import sys,json; sys.stdout.write(json.load(sys.stdin)['IP'])"`
 
</details>

<details><summary>Expand for status display of IP endpoint and failover in use</summary>
<br>

| Status | Active | IP API Endpoint | Failover | Method | 
| :---: | :---: | --- |:---: | --- |
| :green_circle: | [Yes](https://github.com/ruped24/toriptables2/blob/ec6b2def78b9607141abc5d09890beaa36903feb/toriptables2.py#L106) | https://api.ipify.org/?format=json |:x: | <ul><li>- [ ] cURL</li><li> - [x] JSON</li><li>- [ ] WGET</li></ul> |
| :red_circle: | [No](https://github.com/ruped24/toriptables2/blob/445243868ec73c3186529241ea1312fc856f62d0/toriptables2.py#L106) | https://check.torproject.org/api/ip |:x: | <ul><li>- [ ] cURL</li><li> - [x] JSON</li><li>- [ ] WGET</li></ul> |
| :green_circle: | [Yes](https://github.com/ruped24/toriptables2/blob/445243868ec73c3186529241ea1312fc856f62d0/toriptables2.py#L114) |  https://ifconfig.me |:heavy_check_mark: |  <ul><li>- [ ] cURL</li><li> - [ ] JSON</li><li>- [x] WGET</li></ul> |

</details>

<details><summary>Expand for possible fix and solutions to getting public IP issue</summary>

1.  Download the latest version of [toriptables2](https://github.com/ruped24/toriptables2).

2.  Test "Getting public IP" [JSON](https://en.wikipedia.org/wiki/JSON) public endpoint IP [API](https://en.wikipedia.org/wiki/Application_programming_interface). 

<details><summary>Expand for toriptables2 command to test the IP endpoint in use</summary>
<br>

```bash
toriptables2.py --ip
```
</details>

3. Try unloading [AppArmor](https://help.ubuntu.com/community/AppArmor) profiles. Apparmor is preventing _tor_ from starting. 

[► **sudo aa-teardown**](https://manpages.debian.org/testing/apparmor/aa-teardown.8.en.html)

4. Dnsmasq address is conflicting with Tor's local DNS address. 

[► **sudo service dnsmasq stop**](https://wiki.debian.org/dnsmasq#Local_Caching)
<details><summary>Expand for the fix or solution</summary>

* See [Distro Specific Fix](https://github.com/ruped24/toriptables2/wiki/Troubleshooting#distro-specific-fix): [DNSPort](https://github.com/ruped24/toriptables2/pull/5/commits/c0a686ef8ee0c7dfa5c1c4afa7830c5a8e44911a)

* Change _dnsmasq_ listening address: `listen-address=127.0.0.1` to  `listen-address=127.0.1.1`

</details> 

5. Try purging and re-installing _tor_. toriptables2 needs the stock [/etc/tor/torrc](https://github.com/torproject/tor/blob/2e54c80aec5ed4684950f5ef1ba208fcc0b8339c/src/config/torrc.sample.in#L1) to work properly.

6. Try hosting your own simple [Public IP API service](https://github.com/rdegges/ipify-api) using [ipify API](https://www.ipify.org/).

</details>

</details>

***
### Distro Specific Fix:

<details><summary>Expand for Distro Specific Fix</summary>
<br>

| Distro | [Tor User ID](https://github.com/ruped24/toriptables2/blob/0fcd99eae4571783cec572e0a91b38533c1e5330/toriptables2.py#L31) |[DNSPort](https://github.com/ruped24/toriptables2/blob/0fcd99eae4571783cec572e0a91b38533c1e5330/toriptables2.py#L26)|
| --- | :---: | --- |
| [Arch](https://wiki.archlinux.org/index.php/tor#Torsocks)  | tor | [5300](https://github.com/ruped24/toriptables2/pull/5/commits/c0a686ef8ee0c7dfa5c1c4afa7830c5a8e44911a) |
| Fedora | toranon  |

```bash
sed -i 's/debian-tor/tor/' toriptables2.py
```
On Fedora create a SELinux rule

<details><summary>Expand for Selinux commands</summary>
<p>

`grep tor /var/log/audit/audit.log | audit2allow -M mytor`

`sudo semodule -i mytor.pp`

</details>
</details>

***
### Iptables Failed to initialize nft:

<details><summary>Expand for iptables failed to initialize nft</summary>
<br>

 Debian Buster uses the new [nftables](https://wiki.debian.org/nftables#Current_status) framework by default.

Moving from **[nftables](https://wiki.debian.org/nftables#Reverting_to_legacy_xtables)**  back to legacy **[iptables](https://wiki.nftables.org/wiki-nftables/index.php/Legacy_xtables_tools)**:

* `sudo update-alternatives --list iptables`
```
/usr/sbin/iptables-legacy
/usr/sbin/iptables-nft
```
* `sudo update-alternatives --config iptables`
```
There are 2 choices for the alternative iptables (providing /usr/sbin/iptables).

  Selection    Path                       Priority   Status
------------------------------------------------------------
* 0            /usr/sbin/iptables-nft      20        auto mode
  1            /usr/sbin/iptables-legacy   10        manual mode
  2            /usr/sbin/iptables-nft      20        manual mode
```
`Press <enter> to keep the current choice[*], or type selection number:1`

**update-alternatives: using /usr/sbin/iptables-legacy to provide /usr/sbin/iptables (iptables) in manual mode**

* `sudo update-alternatives --config iptables`

```
There are 2 choices for the alternative iptables (providing /usr/sbin/iptables).

  Selection    Path                       Priority   Status
------------------------------------------------------------
  0            /usr/sbin/iptables-nft      20        auto mode
* 1            /usr/sbin/iptables-legacy   10        manual mode
  2            /usr/sbin/iptables-nft      20        manual mode
```
`Press <enter> to keep the current choice[*], or type selection number:` <kbd>Enter</kbd>  

</details>

***
### Frequently Asked Questions:

<details><summary>Expand for Frequently Asked Questions</summary>

### FAQ:

> How long will you support Python 2.7?? It's pass [EOL](https://pythonclock.org/) dude!

Until the Kali Gods nuke [Python 2.7](https://www.kali.org/news/python-2-end-of-life/) support from their distribution.

> What about security going forward? I'm in the process of [nuking](https://wiki.debian.org/Python/2Removal) Python 2.7 and all remnant from my machines.

Personally, I compile my legacy Python 2.7 standalone scripts to a Linux [ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format) 64-bit LSB executable using [Nuitka](https://nuitka.net/doc/user-manual.html). 

The created binary executes independent of a Python installation. 

A [**precompiled x86_64 toriptables2** Binary](https://github.com/ruped24/toriptables2/releases/tag/2-2.1) can be found under releases.

> > Ok smart arse, you didn't answer my question -- would there be a version for Python 3.x?

Yes. There _is_ a [toriptables3](https://github.com/ruped24/toriptables3) for Python 3.8. Tested on [Kali 2020.2](https://drive.google.com/file/d/1uhBPftxaqbW2W6IC3CzpT1mqDQ8KQDCE/view) Python 3.8.2.

Also an **one file** [**precompiled x86_64 toriptables3**](https://github.com/ruped24/toriptables3/releases/tag/v3.0)  [AppImage](https://appimage.org/) executable is available under toriptables3's releases.

> Will the binary installation over write, collide and/or conflict with my standard toriptable2.py or toriptables3.py install?

No. In fact, they are easy to install and uninstall. They will happily coexist with any standard _.py_ installed. 

The binaries are executed w/o the _.py_ extension, E.g. `sudo toriptables2` or `sudo toriptables3`. 

> Which one you use, prefer and/or recommend, and why?

I prefer the toriptables2 binary, it's a little faster and robust -- in my seat-of-the-pants testing. And best of all, no Python 3.x H3LL. :grinning:

Use the one you’re most comfortable with and what would be appropriate for your environment.

> Why toriptables2 doesn't have tons of features like some other anonymizers?

It was written using the [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy). Do One Thing and Do It Well ([DOTADIW](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well)).  

> I was looking for something that's easy to install that will give anonymity and work on Windows.

 Installing the [Tor Browser](https://www.torproject.org/projects/torbrowser.html.en) probably would be the path of least resistance.

> I see it's written in Python.  Will it work on Windows?

 Not at this time.  Iptables is not native to Windows.
   At the rate Microsoft is making [Windows more Linux like](https://msdn.microsoft.com/en-us/commandline/wsl/faq), maybe in the [near future](https://devblogs.microsoft.com/commandline/shipping-a-linux-kernel-with-windows/)...

> Does it work on the raspberrypi3?

[Yes](https://drive.google.com/open?id=1TSVscTjRWtcV_wP8Tsn4YEB9F8SOi35p). Tested on raspberrypi3 4.9.35-v7+ #1014 SMP armv7l GNU/Linux

> **Why do I get an IPv6 Address?**  [Whatismyipaddress](https://whatismyipaddress.com/) shows [my real location](https://www.internetsociety.org/resources/deploy360/2014/privacy-extensions-for-ipv6-slaac/)?

 [► **Disable IPv6 at the OS level**](https://wiki.archlinux.org/index.php/IPv6#Disable_functionality)

<details><summary>Expand for disabling the OS IPv6 commands</summary>
<br>

Copy/paste below in a terminal.

```bash
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```
</details>

[► **Enable IPv6 Privacy Extension in Linux**](https://wiki.archlinux.org/index.php/IPv6#Privacy_extensions)

<details><summary>Expand for Enable IPv6 Privacy Extension GUI</summary>
<br>

[► IPv6 Privacy Extension in Linux](https://drive.google.com/file/d/1SjgE289bGr9Eo6d0EwZ_6qiNbywtaxkq/view?usp=sharing) 

</details>

> Why toriptables2 script doesn't support [IPv6 only](https://2019.www.torproject.org/docs/faq.html.en#IPv6)  host/computer?

As of 2018 there aren't many IPv6 users, or IPv6 guards, so Tor over IPv6 is less anonymous than Tor over IPv4.

> Is there another way to set Tor's IP address changing interval without using [tor_ip_switcher](https://github.com/ruped24/tor_ip_switcher#tor_ip_switcher)?

 Yes. See Advance tweaks below.  Note: "Looks like it's got a [10-second minimum](https://trac.torproject.org/projects/tor/ticket/5259#comment:1)".

>  Can we change the time of the loop [?] Still waiting for IP address...

 Yes. Change the [sleep](https://github.com/ruped24/toriptables2/blob/932e9410d1b98410fcb361c43a529a78f3ba785c/toriptables2.py#L108) time. The default is 5 seconds.

> Is Tor Really Anonymous?

 Well, It depends on who you [ask](https://www.ask.com/web?o=0&l=dir&qo=serpSearchTopBox&q=Is+Tor+Really+Anonymous%3F).

> I was looking for a "free" VPN not Tor per se.  Do you know of any?

You can give this [VPN Gate](https://github.com/ruped24/autovpn2) client script a try. Your mileage may vary.

</details>

***
### Advance Tweaks:

<details>
<summary>Expand for Advance Tweaks</summary>
<br>

To configure Tor's [circuitry](https://cdn-media-1.freecodecamp.org/images/1*MfOaLBtqjvchvWlqk6Z6Hw.jpeg) to automatically change your IP address every 60 seconds.

**[Edit](https://drive.google.com/open?id=1mad0IpHFQkND05Up8TJJEIwAQC9gTBxq): `/etc/tor/torrc`.** Copy/paste and save.



```
## If 0, CircuitBuildTimeout adaptive learning is disabled. (Default: 1)
LearnCircuitBuildTimeout 0

## Circuit that was first used at most NUM seconds ago
MaxCircuitDirtiness 60

## Every NUM seconds consider whether to build a new circuit
NewCircuitPeriod 60
```
Run `sudo toriptables2.py --refresh` to reload the configuration.

</details>

***
### Firefox Privacy Add-ons and Hardening:
<details><summary>Expand for Firefox Add-ons and Troubleshooting</summary>

<br>

[► **Excellent Firefox Privacy Add-ons**](https://www.privacytools.io/browsers/#addons)

[► **Firefox configuration hardening**](https://github.com/pyllyukko/user.js#userjs)

<details><summary>Expand for Firefox .onion domain error and fix</summary>
<br>

:warning: **[Firefox Release  45.0 March 8, 2016](https://www.mozilla.org/en-US/firefox/45.0/releasenotes/):**

Introduced a new preference (_network.dns.blockDotOnion_) to allow blocking .onion at the DNS level.

The new "feature" is _enabled_ by default to block .onion addresses.

**Browser Error:**

"Hmm. We're having trouble finding that site." 

"We can't connect to server at abcdevwxyz.onion"

**The Browser Fix:**

`about:config`

Search: blockDotOnion

**Change from: true**

`network.dns.blockDotOnion user set   boolean  true`

**[Change to: false](https://drive.google.com/open?id=0B79r4wTVj-CZSkZieEVCWUtKRVE)**

`network.dns.blockDotOnion user set  boolean false`

</details>

</details>

***
```diff
- Note: Tor over IPv6 is less anonymous than Tor over IPv4. See FAQ.
```