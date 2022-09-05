
# Pre-instructions for Windows Users

_NOTE: Windows support is experimental, and some iOS device configurations seem to just not be supported during the very last `./dumpblobs` stage. There is no harm in attempting, but using this on Windows is not recommended._

1. 
   Make sure to install these prerequisites first:
     - Install  [iTunes 12.6.5](https://secure-appldnld.apple.com/itunes12/091-87819-20180912-69177170-B085-11E8-B6AB-C1D03409AD2A6/iTunes64Setup.exe).
	 Make sure to not install the Microsoft Store version of iTunes.
     - Install  [MSYS2](https://www.msys2.org/#installation), follow steps 1 to 4 only. In step 4, untick "Run MSYS2 64-bit now" before clicking Finish.
     >(Thanks to LukeZGD for this instruction)
2. Run `startshell.cmd` from the file explorer to start a shell
3. Install 'OpenSSH' and 'unzip' if haven't already, in the msys shell run:
	 - `pacman -Sy openssh`
	 - `pacman -Sy unzip`
4. SSH may fail to connect, and so add these two lines to the file `C:\msys64\etc\ssh\ssh_config` if they are not in there already (edit with Notepad) :
	```
	    PubkeyAcceptedAlgorithms +ssh-rsa
	    HostkeyAlgorithms +ssh-rsa
	```
5. All should be setup now - follow the remaining steps from the [Wiki](https://github.com/RossDarker/A5-A6X-Blobs-Dumper/wiki) within the msys shell
