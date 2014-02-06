Commands are broken down into different levels, similar to shells like 
[crmsh](http://savannah.nongnu.org/projects/crmsh/), and each new level will present different commands.

### Table of Contents
* [Common Commands](#wiki-common-commands)
* [Live Level](#wiki-live-level)
  * [Configure Level](#wiki-configure-level)
  * [Virtual Level](#wiki-virtual-level)
  * [Real Level](#wiki-real-level)
  * [Firewall Level](#wiki-firewall-level)

# Common Commands

Commands below will work at all levels.

### set
Change or show display settings inside lvsm. 

### help
Print a relevant help messge depending on the level.

### end
Return to the previous level.

### exit
Exit the lvsm shell.

### quit 
Exit the lvsm shell.

# Live Level

Available commands are

### restart 
Restarts a given module. For this command to work the configuration items ``director_cmd`` and/or ``firewall_cmd`` need to be set up in the ``lvsm.conf`` file.

Usage:  
```  restart <module>```

Where `<module>` is one of:

| Option     | Result                        |
|:-----------|:------------------------------|
|`director`  |restart the lvs director       |
|`firewall`  | restart the iptables firewall |



# Configure Level

Enters configuration mode. In this mode, the configuration files can be viewed and synced if under version
control and/or cluster mode. Configure mode provides access to the director configuration as well as firewall rules. 

Available commands are

### show 
Will display the configuration for the specified module. 

Usage:   
```show <module>```
    
Where `<module>` is one of:

| Option           | Result                              |
|:-----------------|:------------------------------------|
|`director`        | show the director configuration     |
|`firewall`        | show the iptables configuration     |


Example:   
```lvsm(configure)# show director```


### show
Opens the configuration file for the module using an editor. *note:* the editor is currently set to **vi**.

Usage:   
```show <module>```

Where ``<module>`` is one of:

| Option        | Result                              |
|:--------------|:------------------------------------|
|`director`     | edit the director configuration     |
|`firewall`     | edit the iptables configuration     |

Example:
```lvsm(configure)# edit director```
                                                                                                    
* **sync**: sync all configuration files across the cluster by first commiting to a `revision control system`_. Currently only `subversion`_ is supported.

Example:   
```lvsm(configure)# sync```

# Virtual level

In this level the status of the live setup can be viewed.

* **show**: show the running status of the given module. 

Usage:
```show <module>```
    
``<module>`` can be one of the following

+------------------------------------+-------------------------------------+
| Option                             | Result                              |
+====================================+=====================================+
|``director``                        | show the running ipvs status        |
+------------------------------------+-------------------------------------+
|``firewall``                        | show the iptables status            |
+------------------------------------+-------------------------------------+
|``nat``                             | show the iptables NAT tables        |
+------------------------------------+-------------------------------------+
|``real <server> <port>``            | show the status of a real server    |
+------------------------------------+-------------------------------------+
|``virtual tcp|udp|fwm <vip> <port>``| show the status of virtual server   |
+------------------------------------+-------------------------------------+

examples:

::

    lvsm(status)# show firewall

::

    lvsm(status)# show virtual mysite http

::
    
    lvs(status)# show real fe-01 http

* **enable**: enable a real server. 
This option is dependent on the director type. Currently only **ldirectord** is supported.

Usage:

::

    enable real <server> <port>

* **disable**: disable a real server in *ipvs*. 
This option is dependent on the director type. Currently only **ldirectord** is supported.

Usage:

::

    disable real <server> <port>