Puppet Certified Professional 2014
==================================

This is the study résumé I have created to prepare myself for Puppet Certified Professional 2014 exam.

#Installation and configuration
## Describe installation and configuration of PE, Master and Agent

[Installation Requirements](http://docs.puppetlabs.com/pe/3.1/install_system_requirements.html)

Before:
* supported OS
* enough resources on Master
* network, firewall and name resolutions configured
* order
    * Master (2 CPU, 2GB)
    * PuppetDB (2 CPU, 2GB RAM, 30GB HD)
    * console
    * cloud provider
    *         * agents

Configuration: timekeeping (NTP), name resolution (DNS), firewall (8140 - Master, 61613 - MCollective, 443 - console)

Install Basic: _sudo ./puppet-enterprise-installer_

*  -s answer_file: save answer **without** installing;
*  -a answer_file: read from file and **fail** if missing;
*  -A answer_file: read from file and **prompt** if missing.

#### Roles
* agent: every node, run daemon, apply config;
* master: compile catalogs, route orchestration msgs;
* puppetdb: data service, caches data;
* console: web UI, edit resources, group and assign classes, view reports, graphs and inventory info;
* cloud provisioner (optional): create VMs, install PE.

#### Customizing your installation
* master: certname, valid DNS names, location of console server
* puppetdb: install postgresql
* console: port, user e-mail and password, SMTP server, databases
* agent: certname, master hostname

#### Vagrant tips
* setup CentOS 6.5 boxes as servers

#### VM how-to
* boot VM
* [set](https://www.centos.org/forums/viewtopic.php?t=7684) [IP](http://blog.williamjamieson.me/2012/09/21/fix-eth0-network-interface-when-cloning-redhat-centos-or-scientific-virtual-machines-using-oracle-virtualbox-or-vmware/):
          _ifconfig eth0 192.168.2.? netmask 255.255.255.0_  
          _vim /etc/sysconfig/network-scripts/ifcfg-eth0_  
          DEVICE="eth0"  
          TYPE="Ethernet"  
          NM_CONTROLLED="no" 
          ONBOOT="yes"  
          BOOTPROTO="static"  
          IPADDR=192.168.2.?  
          NETMASK=255.255.255.0  
          BROADCAST=192.168.2.255  
          NETWORK=192.168.2.0  
          GATEWAY=192.168.2.1  

* set DNS: _vim /etc/resolv.conf_  
           nameserver 8.8.8.8  
           nameserver 8.8.4.4  
* set timezone: _rm /etc/localtime_  
                _ln -s /usr/share/zoneinfo/Brazil/East /etc/localtime_

* sync time: _ntpdate pool.ntp.br_
* set name resolution: _vim /etc/hosts_  
  192.168.2.2 master.taciano.com master puppet  
  192.168.2.3 puppetdb.taciano.com puppetdb  
  192.168.2.4 console.taciano.com console  
* [set hostname](http://extr3metech.wordpress.com/2012/12/12/changing-hostname-in-centos-red-hat-
linux/): _hostname ???.taciano.com_  
                _vim /etc/sysconfig/network_
* uncompress PE: _tar zxf /downloads/puppet-enterprise-3.2.3-el-6-x86_64.tar.gz_

----
# Puppet components
## Identify how to recognize Puppet environments

### Services
* pe-puppet: agent daemon; (all)
* pe-httpd: Apache HTTPd; (master and console)
* pe-mcollective: orchestration daemon; (all)
* pe-puppet-dashboard-workers: console's background processes supervisor; (console)
* pe-activemq: ActiveMQ message server; (master)
* pe-puppetdb; (puppetdb)
* pe-postgresql; (puppetdb)

### User accounts
* peadmin: can invoke orchestration actions; (master)
* pe-puppet: runs the puppet master and agent;
* pe-apache: runs Apache HTTPd;
* pe-activemq: runs ActiveMQ;
* puppet-dashboard: runs the console;
* pe-puppetdb: PuppetDB user;
* pe-auth: console auth user;
* pe-memcached: PE memcached daemon user;

## Describe a Puppet Agent run
* agent: sends node name and facts to master
* master: with the facts and the modules, compiles a catalog and sends it back
* agent: query own status, apply the received catalog, sending back a report
* master: saves the feedback report in PuppetDB

## Compilation and catalogs
* modules should be on master
* catalog means a stated configuration read from _site.pp_ and compiled to a specific node

## Identify the concepts of certificate management
* all communication is SSL
* unsigned agents won't get a catalog
* master should sign certificate request before agent first run
* this method avoid suspicious clients from connection on master

----
# Resources
## Demonstrate knowledge of Puppet resource types
### Resources types
* user
    * name
    * uid
    * gid
    * home
    * shell
* group
    * name
    * gid
    * members
* package
* service
    * enable
    * restart
    * start
    * status
    * stop
    * pattern
* exec
    * refreshonly
    * command
* host
* file
    * path
    * owner
    * group
    * mode
    * content | source | target

### Metaparameters (work with any resource)
* alias
* audit
* noop
* loglevel
* schedule
* tag
* namevar
* ensure
* require and before
* subscribe and notify

## Describe a node, class and defined type
* Class: collection of resources that are managed together as a single unit; singletons;
* Node: represents a machine, a VM, a Puppet installation;
* Defined type: collection of resources that are managed together, but can be repeated; _$title_ should be used in inner resources names.

----
# Puppet language
## Describe how to use a function
* functions
    * executed in master
    * types
        * statements: take actions without returning a value (tag, include, realize, require, fail)
        * rvalue: return a value (defined, file, generate, regsubst, sha1, template)

## Describe idempotence in the context of infrastructure administration
The property of certain operations in mathmatics or computer science in that they can be applied multiple times without further changing the result beyond the initial application.

Configs can be applied multiple times, with the same result. Puppet resources describe a final state, not a series of steps to follow.

## Describe variables and variable scope
Rules

* names: prefixed with '$'; $var_name
* uses: resource titles, attribute values;
* interpolation: "${var_name}";
* reassignments: fobidden (constants);

Scopes
* types
    * top scope: site.pp, outside node definitions
    * node scope: within current node
    * class scope: within definition of the class
* rules
    * local overrides from parent
    * top scope name is an empty string
    * facts are top scope, global variables (${::hostname})

## Describe knowledge of logic constructs
* conditional expressions
    * return a value
        * selectors: '?' after a variable
    * alter logic flow
        * case
        * if/else/elsif
        * unless

## Identify the purpose of inheritance
Extend an existing class

1. the base class is declared first
1. base class becomes the parent scope
1. derived class can override any resource attribute

## Describe how resource relationships work
Puppet assumes will manage the resources in whatever order is more efficient
Relationship can be declared:
* metaparameters
    * before: resource applied before the target
    * require: resource applied after the target
    * notify: resource applied before the target, target will refresh when resource change
    * subscribe: resource applied after the target, resource will refresh when target change
* chaining arrows
    * ->: resource on the left applied before the resource on the right
    * ~>: resource on the left applied before the resource on the right, right will refresh when left change
* _require_ function

----
# Modules
## Describe a Puppet module
Set of directories that contain your configuration (manifests), functions (lib), static files (files), templates and unit tests.

## Describe how to manage a module using module tool
* _puppet module_
    * _list_
    * _search_
    * _install_
    * _upgrade_
    * _uninstall_

----
# Classification
## Identify what classifies a node
* External Node Classifier: tells Puppet which classes a node should have
* site.pp

## [Describe how to create and manage nodes in PE Console](http://docs.puppetlabs.com/pe/3.1/console_classes_groups.html)
* classes
    * must be added to console before use
    * can be viewed and edited
* nodes
    * are created when a new Puppet agent connects to master
    * can be viewed and edited
        * classes
        * class parameters
        * groups
        * variables
* groups
    * special ones
    * can be created, viewed and edited
        * nodes
        * classes
        * class parameters
        * variables
        * groups

----
# Puppet data library
## [Identify facter functionality](http://docs.puppetlabs.com/guides/inventory_service.html)
Puppet's system inventory tool.
Inventory is update every time Puppet agent requests a catalog
PuppetDB is the recomended backend, with a new public API
*inventory_active_record* is the older option

## [Describe reporting concepts](http://docs.puppetlabs.com/guides/reporting.html)
* Puppet clients can send reports at configuration run end
    * all log messages
    * metrics
        * time
            * total
            * config retrieval
        * resources
            * total
            * skipped
            * scheduled
            * out of sync
            * applied
            * failed
            * restarted
            * failed restarts
        * changes
            * total
* there are six report processors [available](http://docs.puppetlabs.com/references/latest/report.html):
    * http
    * log
    * rrdgraph
    * store (_default_)
    * tagmail
    * PuppetDB (**recommended**)

## Identify the role of PuppetDB
PuppetDB is the new inventory service backend
It stores
* the most recent facts from every node
* the most recent catalog from every node
* optionally, 14 days of event reports for every node

## Describe the function of Hiera
Puppet's data abstraction layer.
* External data lookup tool
* _key:value_ data storage
* Automatic Data Binding (new feature of Puppet 3.x)

----
# Console
## Describe how to use Live Management (web interface to MCollective)
* inspect resources
    * classes must be explicitly added to the console
* view variations

## Describe how to create and manage nodes in the console
* cloud engines
    * VMWare: *puppet node_vmware ...*
    * Amazon AWS: *puppet node_aws ...*
    * Google GCE: *puppet node_gce ...*
* classify nodes: _puppet node classify ..._
* install puppet: _puppet node install ..._

## [Describe how to use the Event Inspector] (http://docs.puppetlabs.com/pe/3.1/console_event-inspector.html)
* objective: investigating the current state of your infrastructure
* tasks
    * monitoring activity summary
    * analyzing important changes details
* events kinds
    * change
    * failure
    * noop
    * skip
* perpectives
    * classes: show what was changed
    * nodes: where an event takes place
    * resources: how the event happened

----
# Maintenance and troubleshooting
## Demonstrate knowledge of how to mantain Puppet
Uninstall: _sudo ./puppet-enterprise-uninstaller_
* -p: purge configs, modules, manifests, certificates, users;
* -d: remove databases;
* -n: noop

### [Maintain Console and PuppetDB](http://docs.puppetlabs.com/pe/3.1/maintain_console-db.html)
* restarting the background tasks: _sudo /etc/init.d/pe-puppet-dashboard-workers restart_;
* optimize the database
    * PostgreSQL _autovacuum=on_
    * _cd /opt/puppet/share/puppet-dashboard_
    * _/opt/puppet/bin/rake db:raw:optimize[reindex+vacuum]_
* cleaning old reports: prune oldest reports;
* database backups: using standard _pg dump_ tool;
* changing the console's database user/password
    * stop the servicce
    * use _psql_ tool to change password
    * update password on configuration files
        * console: _/etc/puppetlabs/puppet-dashboard/database.yml_
        * console_auth: _/opt/puppet/share/consolet-auth/db/database.yml_ and _/opt/puppet/share/rubycas-server/config.yml_
        * puppetdb: _/etc/puppetlabs/puppetdb/conf.d/database.ini_
    * start the service
* changing PuppetDB's parameters: use the console to edit parameters of the _pe-puppetdb_ class

## Demonstrate knowledge of how to troubleshoot Puppet
### Installer
* DNS: agent must reach master, master must resolve itself, different roles must reach each other;
* ports: 8140, 61613 and 443 must be open to inbound connections;
* upgrade OS: demands backup, PE uninstall, upgrade OS, PE install, backup restore.

### Connections between components
* master reachable? telnet master.domain.name 8140
* master reach console? _Error 400 on SERVER: Could not find node 'node.example.com'_
* agents have signed certificates? _warning: peer certificate won't be verified in this SSL session_
* agents trust master certificate?
    * agents must contact master at a valid DNS name
    * time must be in sync
* agents reach filebucket server? verify if _filebucket_ declaration on _/etc/puppetlabs/puppet/manifests/site.pp_ contains the right _server_ attribute.

### Console and Database
* PostgreSQL is taking up too much space? PostgreSQL should have _autovacuum=on_ setting;
* PostgreSQL buffer memory causes PE install do fail? _shmmax_ and _shmall_ should be set;
* Console has too many pending tasks? restart worker processes (tune number of worker precesses);
* old 'pending tasks' never expire? run command to remove pending tasks;
* Console account confirmation e-mails have incorrect links? check *cas_host* on */etc/puppetlabs/console-auth/cas_client_config.yml* and *console_hostname* on */etc/puppetlabs/console-auth/config.yml*;
* broken URLs in the Console? remove groups with periods in the names.

### Orchestration
* agents not appeating in the Live Management?
    * time must be in sync
    * if you alter an agent's name in _puppet.conf_, reissue the certificate
* AIX agents not registering? kill the process;

### Cloud Provisioner
* node options don't work? command options were changed;
* ENC can't communicate with nodes? SSL is required;
* *node_vmware* and *node_aws* aren't working? provide _~/.fog_ file;
* missing _.fog_ file or credentials? provide file with appropriate credentials;
* certificate signing issues
    * accessing master endpoint: cloud provisioner needs to access master's REST endpoint;
    * generating per-user certificates: a new certificate should be generated.

----
# Extras
## Roles and profiles
* components (modules) should be named after what they manage (apache, ssh, postgresql);
* profiles (class) should be named after the technology stack they implement (database, bastion, proxy, mailserver);
* roles (class) should be named by business function (load_balancer, web_cluster, application).

## Creating a new certificate
Manually creating a new certificate for a service that should access Puppet Master: 
http://docs.puppetlabs.com/guides/inventory_service.html#configuring-certificates

----
####Resources

Puppet Professional Certification: http://puppetlabs.com/services/certification/puppet-professional

Puppet Fundamentals for System Administrators

Guia de estudo para certificação Puppet (pt_BR): http://puppet-br.org/2012/10/guia-de-estudo-para-certificacao-puppet/