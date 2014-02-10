*lvsm* provides a command shell to manage a [Linux Virtual Server (LVS)](http://linuxvirtualserver.org) 
as a unified system and aims to simplify the management of such systems.
The program assumes a Linux server running IPVS with [iptables](http://netfilter.org/projects/iptables)
rules as firewall.

The program can be run as a shell by simply running `lvsm` or invoked as a command by passing all the arguments in the command line like `lvsm configure show director`

# Software Requirements

One or more of the following software is required for correct functionality of *lvsm*:

* [iptables](http://www.netfilter.org/projects/iptables)
* [ipvsadm](http://www.linuxvirtualserver.org/)
* [svn](http://subversion.tigris.org)
* [git](http://git-scm.com)
* [dsh](http://www.netfort.gr.jp/~dancer/software/dsh.html.en)
* [vi](http://en.wikipedia.org/wiki/Vi)
* [pyparsing](http://pyparsing.wikispaces.com/)
* [snimpy](https://pypi.python.org/pypi/snimpy/)

# Further Documentation

The documentation has been broken up into three parts:  
* [Command line options](Command-Line-Options): Describes options available for invoking the program.
* [Configuration file](Configuration-File): Describes all the options available in the **lvsm** configuration file.
* [Commands](Commands): Describes all the commands available inside the shell.