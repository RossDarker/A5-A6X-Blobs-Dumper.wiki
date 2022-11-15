

# Troubleshooting

###  `./prepare` :

```
iOS * does not exist for *!
```
   This either occurs if the firmware file cannot be downloaded, or the version truly doesn't exist
   

 - Check internet connection
 - You may need to update curl with Homebrew/MacPorts if you are using an older version of Mac OS X:
	 - See [Installing MacPorts](https://www.macports.org/install.php) 
	 - Install a newer version of curl: `sudo port install curl`

 ---

###  `./patchipsw` :

```
Couldn't connect to device, install OpenSSH from Cydia, or run: rm ~/.ssh/known_hosts, then try again.
```
- If the solutions in this message do not solve the issue, first try to ssh into the device normally:

`ssh root@<IP address>`
- If anywhere you see something like this:

```
Unable to negotiate with <IP> port 22: no matching host key type found. Their offer: ssh-dss
```

... you'll need to edit your ssh config file:
- On macOS run: `touch ~/.ssh/config`
  then `open ~/.ssh/` 
- Open the `config` file in TextEdit and add these lines (file may be empty) :

```
Host <IP address>
	HostkeyAlgorithms +ssh-dss
```
- replacing `<IP address>` with the one of your iOS device
- ssh should now work. For Windows, see [this page](https://github.com/RossDarker/A5-A6X-Blobs-Dumper/wiki/Windows-Support)

---
###  `./enterkdfu` :

```
IF YOUR DEVICE DID NOT TURN OFF, INSTALL "Core Utilities" AND "Core Utilities (/bin)" AND "OpenSSH" FROM CYDIA AND THEN RUN "./enterkdfu" AGAIN
```
Observation: device doesn't turn off when expected, and you have already installed these three packages
   

 - If you're on iOS 7.1.x, you'll need to update to the latest Pangu untether (v0.3) to enable tfp0 in order to enter kDFU mode:
	 - Download the deb package for this [here](http://apt.saurik.com/debs/io.pangu.axe7_0.3_iphoneos-arm.deb)
	 - Install on the device using iFile/Filza/Terminal or any other way to install deb packages
 ---

### ` ./dumpblobs`:


```
ERROR: Blob for LLB is invalid (crypto)
myblob.plist is BROKEN
```
This is common but normal and seems to happen on macOS
- Blobs have been fine despite this error: they have been used for successful restores without issue
- Appears to be due to expired certificates, see [this](https://github.com/RossDarker/A5-A6X-Blobs-Dumper/issues/1) for more info



```
Did NOT succeed. First try running ./dumpblobs again (entering kDFU again if needed - usual fix), otherwise try on a different version of macOS.
```
  The script wasn't able to dump blobs
 - Try entering kDFU and running `./dumpblobs` again first
- If the issue persists, inspect the `Downloads/blobs/odysseus-0.999.0` folder
- Enter the folder corresponding to your platform: macos/win
- If `myblob.dump` exists but is zero bytes, something has gone wrong. This happens on Windows for certain configurations:
	- Issue has been described [here](https://github.com/RossDarker/A5-A6X-Blobs-Dumper/issues/4)
	 - While running this natively in Windows would be ideal, a workaround solution [that has worked](https://www.reddit.com/r/LegacyJailbreak/comments/w1a4bt/comment/igr6erg/?utm_source=share&utm_medium=web2x&context=3) for some Windows users has been to run a macOS VM, making sure to pass through the USB correctly.
	- The macOS version has been out since April 2019 and used over and over with lots of success


	 
- If you are having problems on macOS, make sure you are following any instructions on-screen during the `./dumpblobs` process, such as unplugging and reconnecting the device - ensure the device is properly connected again
	 - The backlight should come on too when you reconnect
	- Submit a log of your entire Terminal window along with your macOS version if issues persist
---
