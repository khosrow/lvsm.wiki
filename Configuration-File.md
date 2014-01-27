On startup `lvsm` looks for a configuration file. By the default the program will look for `/etc/lvsm.conf`.

The configuration file can also be specified on the command line

    $ lvsm --config=configfile

Valid configuration directives are as follows:

* **director**: the type of director used for *ipvs*. Can be  or one of `ldirectord` or `keepalived`.
* **director_config**: location of the director configuration file
* **director_cmd**: command to restart the director
* **firewall_config**: location of the iptables configuration file
* **firewall_cmd**: command restart the iptables firewall
* **ipvsadm**: location of the *ipvsadm* binary. Defaults to `ipvsadm`
* **iptables**: location of the *iptables* binary. Defaults to `iptables`
* **maintenance_dir**: directory used by *ldirectord* for disabling servers
* **nodes**: comma separated list of nodes if lvs runs in a cluster
* **version_control**: scm used for versioning configs. Can be one of `svn` or `git`.


All other directives are invalid and result in an error message. Further, lines beginning with ``#`` are considered comments and will be ignored.

example:

    # this line is a comment
    director_config = /etc/ha.d/ldirectord.cf
    firewall_config = /etc/iptables.rules
    nodes = lb1, lb2