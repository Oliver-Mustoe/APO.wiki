### Parker, Oliver, Abijah

## Relevant Assigned IPs and hostnames:
ceph01-parker: 10.0.5.16 

ceph02-parker: 10.0.5.17

wks01-parker: 10.0.5.150

## Our cluster:

## Instructions
**On Ceph01-parker:** 

Run the following commands as a named sudo user, **NOT ROOT**

`sudo yum install python3-pip gcc python3-devel -y`

`pip3 install –user onionshare-cli`

`yum install epel-release -y`

`yum install tor -y`

`onionshare-cli –website –receive –public filename`
**SHOULD GIVE A ADDRESS TO BROWSE**, copy for reference

### Client configuration
**On Wks01-parker**

Browse to torproject.org and download **tor for Windows**

Follow the setup wizard, using _default_ options, then select “Finish”

In the browser pop-up, enter the URL provided in the CentOS box on the Tor browser in the Windows box.

If the URL is entered correctly, you should be able to see the files specified from the CentOS box


## Issues we had:
Needed to install dependencies (tor, pip) before installing and using OnionShare

Needed to research how to "keep" files long term (make accessible on startup, and not lose access when closing browser tab)
## Pros:
- Lightning Fast Setup
- Secured using Tor proxies
- Minimal overhead
- Easy install steps
- Cross-platform, scalable

## Con’s:
- URL for use is long and tedious
- If you have the URL you have access
- By default does not save your data for use
- Designed as a temporary storage solution

## Sources:
[https://docs.onionshare.org/2.5/en/advanced.html#cli](https://docs.onionshare.org/2.5/en/advanced.html#cli)  
 
[https://stackoverflow.com/questions/41337082/install-tor-on-a-centos-7-server](https://stackoverflow.com/questions/41337082/install-tor-on-a-centos-7-server) 
 
[https://support.torproject.org/rpm/](https://support.torproject.org/rpm/) 
