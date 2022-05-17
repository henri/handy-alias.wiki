# Apple Script Example to switch to Airport Network Priority

The code below may be used to build an Apple Script application to switch the network order priority to airport.

>set command to "bash¬<br>
>source ~/.alias<br>
>network_service_order_priority_airport"<br>
>do shell script command<br>

# Running macOS 10.8 or later

Apples operating systems starting with macOS 10.8 (eg. Mountain Lion macOS 10.8, Monterey macOS 12.x) features stricter security than previous versions of macOS. As such, it will prompt you every time for a user name and password. If entering a password every time is a problem for you then you may wish to use 'sudo' (superuser do) in order to enter your password less (or not enter a password - could be dangerous).

Basically, if you want to take such an approach you will need to add sudo to the alias commands. An example is listed below : 

`alias network_service_order_priority_airport="echo sudo networksetup -ordernetworkservices Wi-Fi ...`

Above is a snippet showing where to place the sudo command into the alias command.

Should you are want to edit the sudoers file or create sub-sudo files (/etc/sudoers.d), then the following links should be helpful. Take extreme care when editing this file and always use the visudo command to edit the file.

* [Prevent password popup everytime for changing network configuration in os x](http://superuser.com/questions/454560/how-to-prevent-password-popup-everytime-for-changing-network-configuration-in-os)
* [How to add a standard user to the /etc/sudoers file in Mac OS X](http://humandecisionrequired.com/?p=76)
* [Using visudo -f /etc/sudoers.d/username - user specific sudoers files](https://apple.stackexchange.com/questions/257813/enable-sudo-without-a-password-on-macos) 

_Note : You may use the /etc/sudoers.d/ directory to create any kind of sub-sudo file which will be loaded - setting up files specific one or more user is just an example._

The above links will provide some tips on editing the sudoers file. Settings will depend upon what you are trying to achieve and what balance of security you are happy with on your system.

Example of modifications to sudoers file to allow a user <username> to run network setup without a password (always use visudo) :

```
# networksetup changes (no password)
username            ALL = (ALL) NOPASSWD: /usr/sbin/networksetup
```
