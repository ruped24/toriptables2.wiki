:warning:  Check **[Tor's](https://check.torproject.org/api/ip) IP Endpoint - it may be down**. :angry:
---

:100: [Hack]  A quick _workaround_ is to change the **retries** from [**12**](https://github.com/ruped24/toriptables2/blob/d48aefaa2c86789faa583b60271961f9608279fb/toriptables2.py#L103) to 1 or 2.   

***

### Getting Public IP:
<details><summary>Expand for Public IP issues</summary>

* Still waiting for IP address... fail after 12 retries.

* Still waiting for IP address... get IP after [12](https://github.com/ruped24/toriptables2/blob/d48aefaa2c86789faa583b60271961f9608279fb/toriptables2.py#L103) retries.

```
Still waiting for IP address...
Still waiting for IP address...
[!] Can't get public ip address!
```

* Long delays on refreshing ip address or getting ip address.

**The Fix:**

Possible endpoint issue. Test the active IP endpoint status.
<details><summary>Expand for command to test the active IP endpoint status</summary>
<br>

:red_circle: `time curl -s https://api.ipify.org/?format=json | python2 -c "import sys,json; sys.stdout.write(json.load(sys.stdin)['ip'])"`


:green_circle: `time curl -s https://check.torproject.org/api/ip | python2 -c "import sys,json; sys.stdout.write(json.load(sys.stdin)['IP'])"`
 
</details>

<details><summary>Expand for status display of IP endpoint and failover in use</summary>
<br>

| Status | Active | IP API Endpoint | Failover | Method | 
| :---: | :---: | --- |:---: | --- |
| :red_circle: | [No](https://github.com/ruped24/toriptables2/blob/ec6b2def78b9607141abc5d09890beaa36903feb/toriptables2.py#L106) | https://api.ipify.org/?format=json |:x: | <ul><li>- [ ] cURL</li><li> - [x] JSON</li><li>- [ ] WGET</li></ul> |
| :green_circle: | [Yes](https://github.com/ruped24/toriptables2/blob/445243868ec73c3186529241ea1312fc856f62d0/toriptables2.py#L106) | https://check.torproject.org/api/ip |:x: | <ul><li>- [ ] cURL</li><li> - [x] JSON</li><li>- [ ] WGET</li></ul> |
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

Until the Kali Gods nuke [Python 2.7](https://www.kali.org/blog/python-2-end-of-life/) support from their distribution.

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

To configure Tor's [circuitry](https://i.pinimg.com/originals/31/0e/ac/310eacb14f900ab2cbacdc115bbe58ea.png) to automatically change your IP address every 60 seconds.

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
### Set Tor ExitNodes:
<details><summary>Expand for Set Tor ExitNodes</summary>
<br>

> <div class="entry-content"><p>Tor has the ability to let you choose which exit nodes you’d like to use – either by name, fingerprint, or country code. If you have a trusted list of nodes you’d like to use as a whitelist, you can use that, or if you have a list of nodes on a blacklist, it supports that configuration. But for those of us that are attempting to be someone else, specifically someone from a different country, we can use Tor to not only hide our identity, but make it appear to be from a specific geographic location.</p>

<p>Our example here may be an identity where you want to appear like a Ukrainian dissident — when in reality you’re a soccer Mom from Chicago, IL. By setting up a dedicated machine, with a specific Tor configuration, you can make sure that all of your traffic is routed out of an Ukrainian Exit Node.</p>

<h3>Torrc</h3>

<p>The configuration is simple, modify your <i><strong>torrc</strong></i> file to add the follwoing line to ensure Tor will only use Ukraine based exit nodes:</p>

<figure class="code"><div class="highlight"><table><tbody><tr><td class="gutter"><pre class="line-numbers"><span class="line-number">1</span>
<span class="line-number">2</span>
</pre></td><td class="code"><pre><code class=""><span class="line">ExitNodes {ua}
</span><span class="line">StrictNodes 1</span></code></pre></td></tr></tbody></table></div></figure>


<p><strong>Please note that in all of these examples, we must enable StrictNodes.</strong>  

This example will use either Ukraine, Uganda, South Korea, or Ireland as an exit:</p>

<figure class="code"><div class="highlight"><table><tbody><tr><td class="gutter"><pre class="line-numbers"><span class="line-number">1</span>
</pre></td><td class="code"><pre><code class=""><span class="line">ExitNodes {ua},{ug},{kp},{ie}</span></code></pre></td></tr></tbody></table></div></figure>


<h3>Blacklisting</h3>

<p>You can also use this as a defensive measure as well. If you’ve believe there is some kind of geo-centric threat in Uganda, you can configure Tor to never use these exit nodes.</p>

<figure class="code"><div class="highlight"><table><tbody><tr><td class="gutter"><pre class="line-numbers"><span class="line-number">1</span>
</pre></td><td class="code"><pre><code class=""><span class="line">ExcludeExitNodes {ua}</span></code></pre></td></tr></tbody></table></div></figure>


<p>You can exclude all node types for a specific country as well – exits, relays, entry, and bridge nodes.</p>

<figure class="code"><div class="highlight"><table><tbody><tr><td class="gutter"><pre class="line-numbers"><span class="line-number">1</span>
</pre></td><td class="code"><pre><code class=""><span class="line">ExcludeNodes {us}</span></code></pre></td></tr></tbody></table></div></figure>


<p>You have the ability to whitelist all node types which is to say you can make sure that your entire Tor circuit only uses a certain country. This is NOT recommended of course. An ideal circuit will cross countries and legal jurisdictions.</p>

<h3>The “??” Country</h3>

<p>Tor uses Maxmind’s Geo-ip lookup system for this functionality. Some of the versions of their database contain a “??” country code. This is reserved for IPs they either don’t know, or aren’t willing to share. (Tor is making some changes to compensate for this in the future.)</p>

<p>Knowing this can be useful in one of two ways. First, you may think that if you don’t know what country you’re going to be using as a node, then you don’t want to use it. This is probably a legitimate thought without having more information on what causes an IP to have “??”. Second, and more interestingly, some (poorly configured) firewalls will automatically drop connections from certain countries. Admins will say “Screw it, block China. Hacking problem solved!” and ask for a raise. Maxmind is a very popular Geo-ip lookup database and you can imagine that all of the security services built into those fancy enterprise firewalls will most likely be using it if it’s doing geographic lookups. While many of these admins will have policies for how to handle “us”, “cn”, and “de”, I’ve found many have issues with a country code that is “??”. In one case, I’ve found a system that blocks all exit nodes, except those coming from a “??” country. I have not identitied why this mis-configuration occurs, but hopefully someone can leverage this to their advantage.</p>

<h3>List of country codes for Tor:</h3>

<details><summary>Expand for List of country codes for Tor</summary>
<br>

<table>
<thead>
<tr>
<th></th>
<th align="left"><strong>Country</strong>    </th>
<th><strong>Abbrev</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td align="left"> ASCENSION ISLAND  </td>
<td> {ac}</td>
</tr>
<tr>
<td></td>
<td align="left">AFGHANISTAN    </td>
<td>{af}</td>
</tr>
<tr>
<td></td>
<td align="left">ALAND  </td>
<td>{ax}</td>
</tr>
<tr>
<td></td>
<td align="left">ALBANIA    </td>
<td>{al}</td>
</tr>
<tr>
<td></td>
<td align="left">ALGERIA    </td>
<td>{dz}</td>
</tr>
<tr>
<td></td>
<td align="left">ANDORRA    </td>
<td>{ad}</td>
</tr>
<tr>
<td></td>
<td align="left">ANGOLA </td>
<td>{ao}</td>
</tr>
<tr>
<td></td>
<td align="left">ANGUILLA   </td>
<td>{ai}</td>
</tr>
<tr>
<td></td>
<td align="left">ANTARCTICA </td>
<td>{aq}</td>
</tr>
<tr>
<td></td>
<td align="left">ANTIGUA AND BARBUDA    </td>
<td>{ag}</td>
</tr>
<tr>
<td></td>
<td align="left">ARGENTINA REPUBLIC </td>
<td>{ar}</td>
</tr>
<tr>
<td></td>
<td align="left">ARMENIA    </td>
<td>{am}</td>
</tr>
<tr>
<td></td>
<td align="left">ARUBA  </td>
<td>{aw}</td>
</tr>
<tr>
<td></td>
<td align="left">AUSTRALIA  </td>
<td>{au}</td>
</tr>
<tr>
<td></td>
<td align="left">AUSTRIA    </td>
<td>{at}</td>
</tr>
<tr>
<td></td>
<td align="left">AZERBAIJAN </td>
<td>{az}</td>
</tr>
<tr>
<td></td>
<td align="left">BAHAMAS    </td>
<td>{bs}</td>
</tr>
<tr>
<td></td>
<td align="left">BAHRAIN    </td>
<td>{bh}</td>
</tr>
<tr>
<td></td>
<td align="left">BANGLADESH </td>
<td>{bd}</td>
</tr>
<tr>
<td></td>
<td align="left">BARBADOS   </td>
<td>{bb}</td>
</tr>
<tr>
<td></td>
<td align="left">BELARUS    </td>
<td>{by}</td>
</tr>
<tr>
<td></td>
<td align="left">BELGIUM    </td>
<td>{be}</td>
</tr>
<tr>
<td></td>
<td align="left">BELIZE </td>
<td>{bz}</td>
</tr>
<tr>
<td></td>
<td align="left">BENIN  </td>
<td>{bj}</td>
</tr>
<tr>
<td></td>
<td align="left">BERMUDA    </td>
<td>{bm}</td>
</tr>
<tr>
<td></td>
<td align="left">BHUTAN </td>
<td>{bt}</td>
</tr>
<tr>
<td></td>
<td align="left">BOLIVIA    </td>
<td>{bo}</td>
</tr>
<tr>
<td></td>
<td align="left">BOSNIA AND HERZEGOVINA </td>
<td>{ba}</td>
</tr>
<tr>
<td></td>
<td align="left">BOTSWANA   </td>
<td>{bw}</td>
</tr>
<tr>
<td></td>
<td align="left">BOUVET ISLAND  </td>
<td>{bv}</td>
</tr>
<tr>
<td></td>
<td align="left">BRAZIL </td>
<td>{br}</td>
</tr>
<tr>
<td></td>
<td align="left">BRITISH INDIAN OCEAN TERR  </td>
<td>{io}</td>
</tr>
<tr>
<td></td>
<td align="left">BRITISH VIRGIN ISLANDS </td>
<td>{vg}</td>
</tr>
<tr>
<td></td>
<td align="left">BRUNEI DARUSSALAM  </td>
<td>{bn}</td>
</tr>
<tr>
<td></td>
<td align="left">BULGARIA   </td>
<td>{bg}</td>
</tr>
<tr>
<td></td>
<td align="left">BURKINA FASO   </td>
<td>{bf}</td>
</tr>
<tr>
<td></td>
<td align="left">BURUNDI    </td>
<td>{bi}</td>
</tr>
<tr>
<td></td>
<td align="left">CAMBODIA   </td>
<td>{kh}</td>
</tr>
<tr>
<td></td>
<td align="left">CAMEROON   </td>
<td>{cm}</td>
</tr>
<tr>
<td></td>
<td align="left">CANADA </td>
<td>{ca}</td>
</tr>
<tr>
<td></td>
<td align="left">CAPE VERDE </td>
<td>{cv}</td>
</tr>
<tr>
<td></td>
<td align="left">CAYMAN ISLANDS </td>
<td>{ky}</td>
</tr>
<tr>
<td></td>
<td align="left">CENTRAL AFRICAN REPUBLIC   </td>
<td>{cf}</td>
</tr>
<tr>
<td></td>
<td align="left">CHAD   </td>
<td>{td}</td>
</tr>
<tr>
<td></td>
<td align="left">CHILE  </td>
<td>{cl}</td>
</tr>
<tr>
<td></td>
<td align="left">PEOPLE’S REPUBLIC OF CHINA   </td>
<td>{cn}</td>
</tr>
<tr>
<td></td>
<td align="left">CHRISTMAS ISLANDS  </td>
<td>{cx}</td>
</tr>
<tr>
<td></td>
<td align="left">COCOS ISLANDS  </td>
<td>{cc}</td>
</tr>
<tr>
<td></td>
<td align="left">COLOMBIA   </td>
<td>{co}</td>
</tr>
<tr>
<td></td>
<td align="left">COMORAS    </td>
<td>{km}</td>
</tr>
<tr>
<td></td>
<td align="left">CONGO  </td>
<td>{cg}</td>
</tr>
<tr>
<td></td>
<td align="left">CONGO (DEMOCRATIC REPUBLIC)    </td>
<td>{cd}</td>
</tr>
<tr>
<td></td>
<td align="left">COOK ISLANDS   </td>
<td>{ck}</td>
</tr>
<tr>
<td></td>
<td align="left">COSTA RICA </td>
<td>{cr}</td>
</tr>
<tr>
<td></td>
<td align="left">COTE D IVOIRE  </td>
<td>{ci}</td>
</tr>
<tr>
<td></td>
<td align="left">CROATIA    </td>
<td>{hr}</td>
</tr>
<tr>
<td></td>
<td align="left">CUBA   </td>
<td>{cu}</td>
</tr>
<tr>
<td></td>
<td align="left">CYPRUS </td>
<td>{cy}</td>
</tr>
<tr>
<td></td>
<td align="left">CZECH REPUBLIC </td>
<td>{cz}</td>
</tr>
<tr>
<td></td>
<td align="left">DENMARK    </td>
<td>{dk}</td>
</tr>
<tr>
<td></td>
<td align="left">DJIBOUTI   </td>
<td>{dj}</td>
</tr>
<tr>
<td></td>
<td align="left">DOMINICA   </td>
<td>{dm}</td>
</tr>
<tr>
<td></td>
<td align="left">DOMINICAN REPUBLIC </td>
<td>{do}</td>
</tr>
<tr>
<td></td>
<td align="left">EAST TIMOR </td>
<td>{tp}</td>
</tr>
<tr>
<td></td>
<td align="left">ECUADOR    </td>
<td>{ec}</td>
</tr>
<tr>
<td></td>
<td align="left">EGYPT  </td>
<td>{eg}</td>
</tr>
<tr>
<td></td>
<td align="left">EL SALVADOR    </td>
<td>{sv}</td>
</tr>
<tr>
<td></td>
<td align="left">EQUATORIAL GUINEA  </td>
<td>{gq}</td>
</tr>
<tr>
<td></td>
<td align="left">ESTONIA    </td>
<td>{ee}</td>
</tr>
<tr>
<td></td>
<td align="left">ETHIOPIA   </td>
<td>{et}</td>
</tr>
<tr>
<td></td>
<td align="left">FALKLAND ISLANDS   </td>
<td>{fk}</td>
</tr>
<tr>
<td></td>
<td align="left">FAROE ISLANDS  </td>
<td>{fo}</td>
</tr>
<tr>
<td></td>
<td align="left">FIJI   </td>
<td>{fj}</td>
</tr>
<tr>
<td></td>
<td align="left">FINLAND    </td>
<td>{fi}</td>
</tr>
<tr>
<td></td>
<td align="left">FRANCE </td>
<td>{fr}</td>
</tr>
<tr>
<td></td>
<td align="left">FRANCE METROPOLITAN    </td>
<td>{fx}</td>
</tr>
<tr>
<td></td>
<td align="left">FRENCH GUIANA  </td>
<td>{gf}</td>
</tr>
<tr>
<td></td>
<td align="left">FRENCH POLYNESIA   </td>
<td>{pf}</td>
</tr>
<tr>
<td></td>
<td align="left">FRENCH SOUTHERN TERRITORIES    </td>
<td>{tf}</td>
</tr>
<tr>
<td></td>
<td align="left">GABON  </td>
<td>{ga}</td>
</tr>
<tr>
<td></td>
<td align="left">GAMBIA </td>
<td>{gm}</td>
</tr>
<tr>
<td></td>
<td align="left">GEORGIA    </td>
<td>{ge}</td>
</tr>
<tr>
<td></td>
<td align="left">GERMANY    </td>
<td>{de}</td>
</tr>
<tr>
<td></td>
<td align="left">GHANA  </td>
<td>{gh}</td>
</tr>
<tr>
<td></td>
<td align="left">GIBRALTER  </td>
<td>{gi}</td>
</tr>
<tr>
<td></td>
<td align="left">GREECE </td>
<td>{gr}</td>
</tr>
<tr>
<td></td>
<td align="left">GREENLAND  </td>
<td>{gl}</td>
</tr>
<tr>
<td></td>
<td align="left">GRENADA    </td>
<td>{gd}</td>
</tr>
<tr>
<td></td>
<td align="left">GUADELOUPE </td>
<td>{gp}</td>
</tr>
<tr>
<td></td>
<td align="left">GUAM   </td>
<td>{gu}</td>
</tr>
<tr>
<td></td>
<td align="left">GUATEMALA  </td>
<td>{gt}</td>
</tr>
<tr>
<td></td>
<td align="left">GUINEA </td>
<td>{gn}</td>
</tr>
<tr>
<td></td>
<td align="left">GUINEA-BISSAU  </td>
<td>{gw}</td>
</tr>
<tr>
<td></td>
<td align="left">GUYANA </td>
<td>{gy}</td>
</tr>
<tr>
<td></td>
<td align="left">HAITI  </td>
<td>{ht}</td>
</tr>
<tr>
<td></td>
<td align="left">HEARD &amp; MCDONALD ISLAND    </td>
<td>{hm}</td>
</tr>
<tr>
<td></td>
<td align="left">HONDURAS   </td>
<td>{hn}</td>
</tr>
<tr>
<td></td>
<td align="left">HONG KONG  </td>
<td>{hk}</td>
</tr>
<tr>
<td></td>
<td align="left">HUNGARY    </td>
<td>{hu}</td>
</tr>
<tr>
<td></td>
<td align="left">ICELAND    </td>
<td>{is}</td>
</tr>
<tr>
<td></td>
<td align="left">INDIA  </td>
<td>{in}</td>
</tr>
<tr>
<td></td>
<td align="left">INDONESIA  </td>
<td>{id}</td>
</tr>
<tr>
<td></td>
<td align="left">IRAN, ISLAMIC REPUBLIC OF  </td>
<td>{ir}</td>
</tr>
<tr>
<td></td>
<td align="left">IRAQ   </td>
<td>{iq}</td>
</tr>
<tr>
<td></td>
<td align="left">IRELAND    </td>
<td>{ie}</td>
</tr>
<tr>
<td></td>
<td align="left">ISLE OF MAN    </td>
<td>{im}</td>
</tr>
<tr>
<td></td>
<td align="left">ISRAEL </td>
<td>{il}</td>
</tr>
<tr>
<td></td>
<td align="left">ITALY  </td>
<td>{it}</td>
</tr>
<tr>
<td></td>
<td align="left">JAMAICA    </td>
<td>{jm}</td>
</tr>
<tr>
<td></td>
<td align="left">JAPAN  </td>
<td>{jp}</td>
</tr>
<tr>
<td></td>
<td align="left">JORDAN </td>
<td>{jo}</td>
</tr>
<tr>
<td></td>
<td align="left">KAZAKHSTAN </td>
<td>{kz}</td>
</tr>
<tr>
<td></td>
<td align="left">KENYA  </td>
<td>{ke}</td>
</tr>
<tr>
<td></td>
<td align="left">KIRIBATI   </td>
<td>{ki}</td>
</tr>
<tr>
<td></td>
<td align="left">KOREA, DEM. PEOPLES REP OF </td>
<td>{kp}</td>
</tr>
<tr>
<td></td>
<td align="left">KOREA, REPUBLIC OF </td>
<td>{kr}</td>
</tr>
<tr>
<td></td>
<td align="left">KUWAIT </td>
<td>{kw}</td>
</tr>
<tr>
<td></td>
<td align="left">KYRGYZSTAN </td>
<td>{kg}</td>
</tr>
<tr>
<td></td>
<td align="left">LAO PEOPLE’S DEM. REPUBLIC   </td>
<td>{la}</td>
</tr>
<tr>
<td></td>
<td align="left">LATVIA </td>
<td>{lv}</td>
</tr>
<tr>
<td></td>
<td align="left">LEBANON    </td>
<td>{lb}</td>
</tr>
<tr>
<td></td>
<td align="left">LESOTHO    </td>
<td>{ls}</td>
</tr>
<tr>
<td></td>
<td align="left">LIBERIA    </td>
<td>{lr}</td>
</tr>
<tr>
<td></td>
<td align="left">LIBYAN ARAB JAMAHIRIYA </td>
<td>{ly}</td>
</tr>
<tr>
<td></td>
<td align="left">LIECHTENSTEIN  </td>
<td>{li}</td>
</tr>
<tr>
<td></td>
<td align="left">LITHUANIA  </td>
<td>{lt}</td>
</tr>
<tr>
<td></td>
<td align="left">LUXEMBOURG </td>
<td>{lu}</td>
</tr>
<tr>
<td></td>
<td align="left">MACAO  </td>
<td>{mo}</td>
</tr>
<tr>
<td></td>
<td align="left">MACEDONIA  </td>
<td>{mk}</td>
</tr>
<tr>
<td></td>
<td align="left">MADAGASCAR </td>
<td>{mg}</td>
</tr>
<tr>
<td></td>
<td align="left">MALAWI </td>
<td>{mw}</td>
</tr>
<tr>
<td></td>
<td align="left">MALAYSIA   </td>
<td>{my}</td>
</tr>
<tr>
<td></td>
<td align="left">MALDIVES   </td>
<td>{mv}</td>
</tr>
<tr>
<td></td>
<td align="left">MALI   </td>
<td>{ml}</td>
</tr>
<tr>
<td></td>
<td align="left">MALTA  </td>
<td>{mt}</td>
</tr>
<tr>
<td></td>
<td align="left">MARSHALL ISLANDS   </td>
<td>{mh}</td>
</tr>
<tr>
<td></td>
<td align="left">MARTINIQUE </td>
<td>{mq}</td>
</tr>
<tr>
<td></td>
<td align="left">MAURITANIA </td>
<td>{mr}</td>
</tr>
<tr>
<td></td>
<td align="left">MAURITIUS  </td>
<td>{mu}</td>
</tr>
<tr>
<td></td>
<td align="left">MAYOTTE    </td>
<td>{yt}</td>
</tr>
<tr>
<td></td>
<td align="left">MEXICO </td>
<td>{mx}</td>
</tr>
<tr>
<td></td>
<td align="left">MICRONESIA </td>
<td>{fm}</td>
</tr>
<tr>
<td></td>
<td align="left">MOLDAVA REPUBLIC OF    </td>
<td>{md}</td>
</tr>
<tr>
<td></td>
<td align="left">MONACO </td>
<td>{mc}</td>
</tr>
<tr>
<td></td>
<td align="left">MONGOLIA   </td>
<td>{mn}</td>
</tr>
<tr>
<td></td>
<td align="left">MONTENEGRO </td>
<td>{me}</td>
</tr>
<tr>
<td></td>
<td align="left">MONTSERRAT </td>
<td>{ms}</td>
</tr>
<tr>
<td></td>
<td align="left">MOROCCO    </td>
<td>{ma}</td>
</tr>
<tr>
<td></td>
<td align="left">MOZAMBIQUE </td>
<td>{mz}</td>
</tr>
<tr>
<td></td>
<td align="left">MYANMAR    </td>
<td>{mm}</td>
</tr>
<tr>
<td></td>
<td align="left">NAMIBIA    </td>
<td>{na}</td>
</tr>
<tr>
<td></td>
<td align="left">NAURU  </td>
<td>{nr}</td>
</tr>
<tr>
<td></td>
<td align="left">NEPAL  </td>
<td>{np}</td>
</tr>
<tr>
<td></td>
<td align="left">NETHERLANDS ANTILLES   </td>
<td>{an}</td>
</tr>
<tr>
<td></td>
<td align="left">NETHERLANDS, THE   </td>
<td>{nl}</td>
</tr>
<tr>
<td></td>
<td align="left">NEW CALEDONIA  </td>
<td>{nc}</td>
</tr>
<tr>
<td></td>
<td align="left">NEW ZEALAND    </td>
<td>{nz}</td>
</tr>
<tr>
<td></td>
<td align="left">NICARAGUA  </td>
<td>{ni}</td>
</tr>
<tr>
<td></td>
<td align="left">NIGER  </td>
<td>{ne}</td>
</tr>
<tr>
<td></td>
<td align="left">NIGERIA    </td>
<td>{ng}</td>
</tr>
<tr>
<td></td>
<td align="left">NIUE   </td>
<td>{nu}</td>
</tr>
<tr>
<td></td>
<td align="left">NORFOLK ISLAND </td>
<td>{nf}</td>
</tr>
<tr>
<td></td>
<td align="left">NORTHERN MARIANA ISLANDS   </td>
<td>{mp}</td>
</tr>
<tr>
<td></td>
<td align="left">NORWAY </td>
<td>{no}</td>
</tr>
<tr>
<td></td>
<td align="left">OMAN   </td>
<td>{om}</td>
</tr>
<tr>
<td></td>
<td align="left">PAKISTAN   </td>
<td>{pk}</td>
</tr>
<tr>
<td></td>
<td align="left">PALAU  </td>
<td>{pw}</td>
</tr>
<tr>
<td></td>
<td align="left">PALESTINE  </td>
<td>{ps}</td>
</tr>
<tr>
<td></td>
<td align="left">PANAMA </td>
<td>{pa}</td>
</tr>
<tr>
<td></td>
<td align="left">PAPUA NEW GUINEA   </td>
<td>{pg}</td>
</tr>
<tr>
<td></td>
<td align="left">PARAGUAY   </td>
<td>{py}</td>
</tr>
<tr>
<td></td>
<td align="left">PERU   </td>
<td>{pe}</td>
</tr>
<tr>
<td></td>
<td align="left">PHILIPPINES (REPUBLIC OF THE)  </td>
<td>{ph}</td>
</tr>
<tr>
<td></td>
<td align="left">PITCAIRN   </td>
<td>{pn}</td>
</tr>
<tr>
<td></td>
<td align="left">POLAND </td>
<td>{pl}</td>
</tr>
<tr>
<td></td>
<td align="left">PORTUGAL   </td>
<td>{pt}</td>
</tr>
<tr>
<td></td>
<td align="left">PUERTO RICO    </td>
<td>{pr}</td>
</tr>
<tr>
<td></td>
<td align="left">QATAR  </td>
<td>{qa}</td>
</tr>
<tr>
<td></td>
<td align="left">REUNION    </td>
<td>{re}</td>
</tr>
<tr>
<td></td>
<td align="left">ROMANIA    </td>
<td>{ro}</td>
</tr>
<tr>
<td></td>
<td align="left">RUSSIAN FEDERATION </td>
<td>{ru}</td>
</tr>
<tr>
<td></td>
<td align="left">RWANDA </td>
<td>{rw}</td>
</tr>
<tr>
<td></td>
<td align="left">SAMOA  </td>
<td>{ws}</td>
</tr>
<tr>
<td></td>
<td align="left">SAN MARINO </td>
<td>{sm}</td>
</tr>
<tr>
<td></td>
<td align="left">SAO TOME/PRINCIPE  </td>
<td>{st}</td>
</tr>
<tr>
<td></td>
<td align="left">SAUDI ARABIA   </td>
<td>{sa}</td>
</tr>
<tr>
<td></td>
<td align="left">SCOTLAND   </td>
<td>{uk}</td>
</tr>
<tr>
<td></td>
<td align="left">SENEGAL    </td>
<td>{sn}</td>
</tr>
<tr>
<td></td>
<td align="left">SERBIA </td>
<td>{rs}</td>
</tr>
<tr>
<td></td>
<td align="left">SEYCHELLES </td>
<td>{sc}</td>
</tr>
<tr>
<td></td>
<td align="left">SIERRA LEONE   </td>
<td>{sl}</td>
</tr>
<tr>
<td></td>
<td align="left">SINGAPORE  </td>
<td>{sg}</td>
</tr>
<tr>
<td></td>
<td align="left">SLOVAKIA   </td>
<td>{sk}</td>
</tr>
<tr>
<td></td>
<td align="left">SLOVENIA   </td>
<td>{si}</td>
</tr>
<tr>
<td></td>
<td align="left">SOLOMON ISLANDS    </td>
<td>{sb}</td>
</tr>
<tr>
<td></td>
<td align="left">SOMALIA    </td>
<td>{so}</td>
</tr>
<tr>
<td></td>
<td align="left">SOMOA,GILBERT,ELLICE ISLANDS   </td>
<td>{as}</td>
</tr>
<tr>
<td></td>
<td align="left">SOUTH AFRICA   </td>
<td>{za}</td>
</tr>
<tr>
<td></td>
<td align="left">SOUTH GEORGIA, SOUTH SANDWICH ISLANDS  </td>
<td>{gs}</td>
</tr>
<tr>
<td></td>
<td align="left">SOVIET UNION   </td>
<td>{su}</td>
</tr>
<tr>
<td></td>
<td align="left">SPAIN  </td>
<td>{es}</td>
</tr>
<tr>
<td></td>
<td align="left">SRI LANKA  </td>
<td>{lk}</td>
</tr>
<tr>
<td></td>
<td align="left">ST. HELENA </td>
<td>{sh}</td>
</tr>
<tr>
<td></td>
<td align="left">ST. KITTS AND NEVIS    </td>
<td>{kn}</td>
</tr>
<tr>
<td></td>
<td align="left">ST. LUCIA  </td>
<td>{lc}</td>
</tr>
<tr>
<td></td>
<td align="left">ST. PIERRE AND MIQUELON    </td>
<td>{pm}</td>
</tr>
<tr>
<td></td>
<td align="left">ST. VINCENT &amp; THE GRENADINES   </td>
<td>{vc}</td>
</tr>
<tr>
<td></td>
<td align="left">SUDAN  </td>
<td>{sd}</td>
</tr>
<tr>
<td></td>
<td align="left">SURINAME   </td>
<td>{sr}</td>
</tr>
<tr>
<td></td>
<td align="left">SVALBARD AND JAN MAYEN </td>
<td>{sj}</td>
</tr>
<tr>
<td></td>
<td align="left">SWAZILAND  </td>
<td>{sz}</td>
</tr>
<tr>
<td></td>
<td align="left">SWEDEN </td>
<td>{se}</td>
</tr>
<tr>
<td></td>
<td align="left">SWITZERLAND    </td>
<td>{ch}</td>
</tr>
<tr>
<td></td>
<td align="left">SYRIAN ARAB REPUBLIC   </td>
<td>{sy}</td>
</tr>
<tr>
<td></td>
<td align="left">TAIWAN </td>
<td>{tw}</td>
</tr>
<tr>
<td></td>
<td align="left">TAJIKISTAN </td>
<td>{tj}</td>
</tr>
<tr>
<td></td>
<td align="left">TANZANIA, UNITED REPUBLIC OF   </td>
<td>{tz}</td>
</tr>
<tr>
<td></td>
<td align="left">THAILAND   </td>
<td>{th}</td>
</tr>
<tr>
<td></td>
<td align="left">TOGO   </td>
<td>{tg}</td>
</tr>
<tr>
<td></td>
<td align="left">TOKELAU    </td>
<td>{tk}</td>
</tr>
<tr>
<td></td>
<td align="left">TONGA  </td>
<td>{to}</td>
</tr>
<tr>
<td></td>
<td align="left">TRINIDAD AND TOBAGO    </td>
<td>{tt}</td>
</tr>
<tr>
<td></td>
<td align="left">TUNISIA    </td>
<td>{tn}</td>
</tr>
<tr>
<td></td>
<td align="left">TURKEY </td>
<td>{tr}</td>
</tr>
<tr>
<td></td>
<td align="left">TURKMENISTAN   </td>
<td>{tm}</td>
</tr>
<tr>
<td></td>
<td align="left">TURKS AND CALCOS ISLANDS   </td>
<td>{tc}</td>
</tr>
<tr>
<td></td>
<td align="left">TUVALU </td>
<td>{tv}</td>
</tr>
<tr>
<td></td>
<td align="left">UGANDA </td>
<td>{ug}</td>
</tr>
<tr>
<td></td>
<td align="left">UKRAINE    </td>
<td>{ua}</td>
</tr>
<tr>
<td></td>
<td align="left">UNITED ARAB EMIRATES   </td>
<td>{ae}</td>
</tr>
<tr>
<td></td>
<td align="left">UNITED KINGDOM (no new registrations)  </td>
<td>{gb}</td>
</tr>
<tr>
<td></td>
<td align="left">UNITED KINGDOM </td>
<td>{uk}</td>
</tr>
<tr>
<td></td>
<td align="left">UNITED STATES  </td>
<td>{us}</td>
</tr>
<tr>
<td></td>
<td align="left">UNITED STATES MINOR OUTL.IS.   </td>
<td>{um}</td>
</tr>
<tr>
<td></td>
<td align="left">URUGUAY    </td>
<td>{uy}</td>
</tr>
<tr>
<td></td>
<td align="left">UZBEKISTAN </td>
<td>{uz}</td>
</tr>
<tr>
<td></td>
<td align="left">VANUATU    </td>
<td>{vu}</td>
</tr>
<tr>
<td></td>
<td align="left">VATICAN CITY STATE </td>
<td>{va}</td>
</tr>
<tr>
<td></td>
<td align="left">VENEZUELA  </td>
<td>{ve}</td>
</tr>
<tr>
<td></td>
<td align="left">VIET NAM   </td>
<td>{vn}</td>
</tr>
<tr>
<td></td>
<td align="left">VIRGIN ISLANDS (USA)   </td>
<td>{vi}</td>
</tr>
<tr>
<td></td>
<td align="left">WALLIS AND FUTUNA ISLANDS  </td>
<td>{wf}</td>
</tr>
<tr>
<td></td>
<td align="left">WESTERN SAHARA </td>
<td>{eh}</td>
</tr>
<tr>
<td></td>
<td align="left">YEMEN  </td>
<td>{ye}</td>
</tr>
<tr>
<td></td>
<td align="left">ZAMBIA </td>
<td>{zm}</td>
</tr>
<tr>
<td></td>
<td align="left">ZIMBABWE   </td>
<td>{zw}</td>
</tr>
</tbody>
</table>

</div>

</details>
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