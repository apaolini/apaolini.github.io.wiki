# OLD AIX

## Add-on GNU software
 1.  Install the [RPM Package Manager](http://www-03.ibm.com/systems/power/software/aix/linux/toolbox/altlic.html) for AIX (if needed)
 2.  Download the add-on tools from the [ AIX Toolbox for Linux Applications](http://www-03.ibm.com/systems/power/software/aix/linux/toolbox/alpha.html) IBM page
 3.  Install them using rpm

## HACMP

Manage HACMP clusters via `smitty` (for example to trigger a graceful failover) using:

    smit hacmp

## Managing daemons

AKA subsystems / services


*  Start a daemon with `startsrc -s service`
*  Stop a daemon with `stopsrc -s service`
*  Reload a configuration with `refresh -s service`
*  List all services with: `lssrc -a`
*  Enable a network service editing `/etc/rc.tcpip`

## Error Logs

See the errors with `errpt -a`

## Hardware info

### Processor type

    /usr/sbin/prtconf | grep -i "Processor Type"

### Free/user memory


*  Installed RAM: `prtconf -m`

*  Used/free (in 256MB segments): `svmon -G`

See [here](http://aix4admins.blogspot.it/2011/09/vmm-concepts-virtual-memory-segments.html) for an explanation

## SO Infos

### Top-like

*  topas
*  nmon
