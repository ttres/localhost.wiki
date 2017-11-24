# [Puppet Certified Professional 2017](https://puppet.com/support-services/certification/professional-overview)

This is the study résumé I have created to prepare myself for Puppet Certified Professional 2017 exam. The exam uses Puppet 4.5.2 and Puppet Enterprise 2016.4 as base, so all the references are to these versions.

## Language

### [Identify Style Guide recommendations](https://docs.puppet.com/guides/style_guide.html)

Indentation (two soft tabs), not using conditionals inside type declarations, always use single quotes (except where variables are alone).

### [Describe language features](https://puppet.com/docs/puppet/4.5/reference/lang_visual_index.html)

* resource types: `file`, `user`, `service`, (see next item for more examples)
* resource declaration: resources must be declared before use, like `file {'ntp.conf': ...}`
* functions: usually returns a value, useful for `templates` and file `contents`; they can have arguments, like the template or the file name
* relationship metaparameters: `before`, `after`, `subscribe`, `notify`; same as chaining arrows `->` and `<-`, `~>` and `<~`
* arrays: like `$package_list = ['ntp', 'apache2', 'vim-nox', 'wget']`
* class definition: the content of `.pp` file, inside a module, starting with `class ntp {`
* class declaration: `include ntp`, `require ntp` or `class {'ntp':}`
* defined type: makes a new resource type available, like `define apache::vhost {`
* defined resource declaration: `apache::vhost {'homepage': ...`
* resource reference: capitalized namespace segment `Apache::Vhost['homepage']`
* node definition: `node 'www1.example.com' {...`
* comments: `# comment`
* conditional statement: `if-elsif-else {}`
* choice statement: `case $::operatingsystem { '':{} default:{} }`
* selector statement: `$rootgroup = $::osfamily ? { ... => ..., default => '', }`
* resource collector (or spaceship operator): `User <| groups == 'admin' |>`; operators can be `==`, `!=`, `and` or `or`
* exported resource collector: same as resource collector, excepts it uses double angle brackets, `<<|` and `|>>`
* resource default: sets the attribute default for every instance, `File { owner => 'root' }`
* virtual resource: a resource declared with `@`, like `@user {'deploy': ...}`
* exported resource: a resource declared with `@@`, like `@@nagios_service { ...`

### [Identify the core resource types](https://puppet.com/docs/puppet/4.5/reference/type.html)

* cron
* exec
* file
* group
* package
* service
* user

### Demonstrate knowledge of [classes](https://puppet.com/docs/puppet/4.5/reference/lang_classes.html) and [defines](https://puppet.com/docs/puppet/4.5/reference/lang_defined_types.html)

* classes
  * names must match `\A[a-z][a-z0-9_]*\Z` (single namespace segment) or `\A([a-z][a-z0-9_]*)?(::[a-z][a-z0-9_]*)*\Z` (multiple namespaces) [regex](http://www.rubular.com/)
  * must be defined before declaration
  * can have parameters, with defaults in the code or read from external source (Hiera)
  * can be declared with:
    * `include`: simple declare; multiple declarations are OK, relies on external data for parameters, can use a single name, an array, or a comma-separated list
    * `require`: every resource in the required class is applied before; multiple declarations are OK, relies on external data for parameters, can use a single name, an array, or a comma-separated list
    * `contain`: the resources in the contained class are applied together when `before` or `require` relationships are used; multiple declarations are OK, relies on external data for parameters, can use a single name, an array, or a comma-separated list
    * `hiera_include`: function that requests a list of classes and then declares all of them; multiple declarations are OK, relies on external data for parameters, always an array
    * resources-like declarations (less recommended): multiple declarations prohibited, relies on external data for parameters but they can be override at compile time, can use a single name or a comma-separated list
* defined types
  * names must match `[a-z][a-z0-9_]*` [regex](http://www.rubular.com/)
  * must be defined before declaration of instances
  * can have parameters, with defaults in the code or read from external source (Hiera)
  * should be declared like resources
  * parameters without default must be specified
  * `$title` and `$name` are always parameters; the former one is preferred
  * every resource in the definition will be different in every instance

## Modules

### [Describe how to use modules from the Forge](https://puppet.com/docs/puppet/4.5/reference/modules_installing.html)

Commands:

* installing a module from the Forge: `puppet module install <user_name>-<module_name> [--version x.y.z] [--environment name] [--modulepath path] [--ignore-dependencies]`
* listing installed modules: `puppet module list [--tree]`
* searching modules from Forge: `puppet module search <search_argument>`
* uninstalling a module: `puppet module uninstall <user_name>-<module_name> [--force]`
* upgrading: `puppet module upgrade <user_name>-<module_name> --version x.y.z`

### [Demonstrate knowledge of module structure](https://puppet.com/docs/puppet/4.5/reference/modules_fundamentals.html#module-layout)

* `module_name/`: name should adhere to `\A[a-z][a-z0-9_]*\Z` [regex](http://www.rubular.com/)
  * `manifests/`: contains all the module manifests
    * `init.pp`: contains the `module_name` class definition
    * `other_class.pp`: contains the `module_name::other_class` definition
  * `files/`: contains static files, which managed nodes can download
    * `service.conf`: `source => puppet:///modules/module_name/service.conf` or `content => file('module_name/service.conf')`
  * `templates/`: contains templates, which module's manifests can use like `content => template('module_name/ruby_template_name.erb')` or like `content => epp('module_name/puppet_template_name.epp')`
  * `lib/`: contains plugins, like custom facts and custom resource types
  * `facts.d/`: contains external facts
  * `examples/`: contains examples showing how to declare the module's classes and defined types
  * `spec/`: contains spec tests for classes or any plugins in `lib` directory

### [Identify module authoring best practices](https://puppet.com/docs/puppet/4.5/reference/modules_documentation.html)

* To create a new module: `puppet module generate <user_name>-<module_name>`.
* A `metadata.json` file is obligatory.
* Always use [Semantic Versioning](semver.org).
* Follow the [README template](https://puppet.com/docs/puppet/4.5/reference/READMEtemplate.txt)

## Using Puppet

### [Describe environments in Puppet](https://puppet.com/docs/puppet/4.5/reference/environments.html)

* isolated groups of agent nodes
* Puppet Master Server can use different main manifests and module paths
* name must match `\A[a-z0-9_]+\Z` [regex](http://www.rubular.com/), except for `main`, `master`, `agent` and `user`, which are forbidden.
* an environment skeleton
  * `<environment_name>`
    * `modules`: directory with environment exclusive modules; have precedence
    * `manifests`: directory with the default manifests
    * `environment.conf`: configuration file to override default settings
* setting up an environment
  * directory environments: `environmentpath` variable must be set (`$codedir/environments` is the default); multiple directories can be used as `$codedir/temporary:$codedir/environments`
  * `basemodulepath` contains modules accessible by all the environments, usually `$codedir/modules:/opt/puppetlabs/puppet/modules`
  * `environment_timeout` should be `0` (no cache at all) or `unlimited` (cache doesn't change)
* assigning nodes to environments
  * in the agent config file
  * external node classifier (ENC); have precedence
* the `$environment` variable exposes the correct value
* suggestions of use
    * permanent test environment: stable group of test nodes belongs to a permanent test environment
    * temporary test environment: temporary, short-lived environments are created for specific purpose, deleted as soon as the test ends
    * divided infrastructure: different teams manage parts of infrastructure without coordination, each part is an environment

### Describe the lifecycle of a Puppet run

1. agent asks server for updated external facts scripts, if pluginsync is enabled
1. agent asks facter for node facts
1. agent sends to server:
* the node name
* the node certificate
* the node facts
* the requested environment
1. server saves facts and compile the node catalog; catalog contains the desired state for each resource that should be managed; compilation uses:
* agent-provided data (listed above)
* external data
  * data from an ENC (classes, top-scoped variables and an environment)
  * data from other sources (exported resources from PuppetDB, results of functions)
* puppet manifests (and templates and file sources)
  * main manifest
  * modules (downloaded and internally written)
1. server sends catalog back to node
1. agent applies catalog
1. agent submits a report to its server

### [Describe Puppet ecosystem component usage](https://puppet.com/docs/pe/2016.4/install_basic.html#about-puppet-enterprise-components) ([architecture](https://puppet.com/docs/pe/2016.4/pe_architecture_overview.html))

* agent: installed in every node
  * run the daemon, which receives and applies configurations from the server
  * listen for orchestration messages and invoke orchestrations actions
  * send data to the server for use by PuppetDB
* server: at least one node
  * compile and serve configuration catalogs to agents
  * route orchestration messages
  * issue valid orchestration commands
* PuppetDB: the data warehouse for PE
  * stores the most recent facts from every node
  * stores the most recent catalogs for every node
  * store event reports for every node
* Console
  * serve the console web interface
  * collect reports from and serve node information to master/server
* PostgreSQL
  * pe-activity: activity data from orchestrator
  * pe-classifier: classification data
  * pe-puppetdb: exported resources, catalogs, facts and reports
  * pe-rbac: users, permissions
  * pe-orchestrator: job runs, users, nodes

### [Describe how to configure a Puppet master/server](https://puppet.com/docs/pe/2016.4/config_intro.html)

* [server](https://puppet.com/docs/pe/2016.4/config_puppetserver.html)
  * JRuby max instances: `puppet_enterprise::master::puppetserver::jruby_max_active_instances: <number of instances>`
  * max threads: `puppet_enterprise::master::puppetserver::tk_jetty_max_threads: <number of max threads>`
  * ulimit for `pe-puppet` user: on `/etc/security/limits.conf` write `pe-puppet hard    nofile    65535`
* [PuppetDB](https://puppet.com/docs/pe/2016.4/config_puppetdb.html)
  * JVM arguments
  * increasing the `ulimit` for pe-puppetdb
  * command processing threads
  * broker memory
  * report processors
* [console](https://puppet.com/docs/pe/2016.4/console_config.html)
  * session duration
  * JVM arguments
  * increasing the `ulimit` for pe-console-services
  * classifier synchronization period
  * SSL port
  * nginx listen address
  * disable update checking
  * pruning the node classifier database
  * changing the unresponsive node timeframe
  * PostgreSQL buffer pool size
* [Orchestration](https://puppet.com/docs/pe/2016.4/config_orchestration.html)
  * concurrent compile requests
  * broker run timeout
  * ActiveMQ heap usage
  * increasing ulimit for pe-orchestration-services
  * ARP table overflow
* [JVM](https://puppet.com/docs/pe/2016.4/config_java_args.html)

## Puppet Internals

### Describe the purpose of [types](https://docs.puppet.com/references/glossary.html#type) and [providers](https://docs.puppet.com/references/glossary.html#provider)

* types (interface): manageable resource; it has a set of attributes to be used
  * defined: a.k.a. defined resource type or define; group of other resources
  * native: written in Ruby; have lower-level access to the target system
* providers (implementation): implement resource types on a specific system; usually simple Ruby wrappers around shell commands

### [Describe Puppet’s use of SSL certificates](https://puppet.com/docs/puppet/4.5/reference/config_ssl_external_ca.html)

* all communication is secure
* every node must have a cert for itself
* four possible scenarios for CA
  * an internal CA for all certificates (default, the easiest)
    * master/server emits new certs for every node
  * an external CA for all certificates
    * master/server do nothing; all nodes must have external credentials configured, generated by root CA
  * sigle intermediate CA
    * master/server do nothing; all nodes must have external credentials configured, generated by intermediate CA
  * two intermediate CAs, one for master, another for nodes
    * master/server do nothing; all nodes must have external credentials configured, generated by two different intermediate CA, one for master/server nodes, and one for agent nodes

## [Classification](https://puppet.com/docs/pe/2016.4/console_classes_groups_getting_started.html)

### Describe classification

* classification is the configuration of nodes by assigning classes, parameters and variables to them
* main steps to dynamically classify nodes:
  1. create node groups
  1. create rules to dynamically add/remove nodes from node groups
  1. assign classes to node groups
* nodes can match the rules of many node groups
* logical approach: start with high-level node groups that reflects the business requirements

## Console

### [Describe Node Manager](https://puppet.com/docs/pe/2016.4/console_classes_groups.html)

* PE console allows to classify nodes within groups
* the _All Nodes_ group includes all nodes
* classes should be added to groups to be applied
* nodes should be included in groups (dynamically or statically) to inherit configuration

### [Describe RBAC](https://puppet.com/docs/pe/2016.4/rbac_intro.html)

* allows to manage user permissions in PE
* permissions are managed through _user roles_; users should be assigned to one or more user roles
* there is a [list of permissions](https://puppet.com/docs/pe/2016.4/rbac_permissions.html)
* PE can connect to external LDAP (OpenLDAP or Active Directory) directories, to import users and groups

### [Describe reporting capabilities in PE Console](https://puppet.com/docs/pe/2016.4/CM_overview.html)

* node states
  * unresponsive: the node hasn't reported recently; the cutoff default to one hour and [can be configured](https://puppet.com/docs/pe/2016.4/console_config.html#changing-the-unresponsive-node-timeframe)
  * failed: last run has failed
  * no-op: last run was with `--noop`
  * changed: last run was successful and changes were made
  * unchanged: last run was successful and it was full compliant
  * unreported: the node never reported
* console handles reporting using background tasks
* there are two types of reports:
  * [graphs](https://puppet.com/docs/pe/2016.4/CM_graph.html)
  * reports: shows metrics, logs and events
* inventory data: show nodes facts
* reports can be exported as CSV files

## Ecosystem

### [Describe the purpose of PuppetDB](https://puppet.com/docs/puppetdb/4.1/)

* collects data generated by [[Puppet]]
  * most recent facts of every node
  * most recent catalog of every node
  * event reports (14 days, configurable) for every node
* enables exported resources

### [Demonstrate knowledge of Hiera](https://docs.puppet.com/hiera/3.2/)

* key/value lookup tool
* data is keep in a hierarchy

### [Describe the usage of MCollective](https://docs.puppet.com/mcollective/)

* framework for server orchestration
* parallel job execution

### [Demonstrate knowledge of Facter](https://docs.puppet.com/facter/3.1/)

* cross-plataform system profiling library
* discovers and reports per-node facts

### [Describe the pourpose of Code Manager](https://puppet.com/docs/pe/2016.4/cmgmt_managing_code.html)

* installs new modules
* create and mantain environments
* deploy new code to servers

----

#### Resources

[PuppetLabs documentation](https://puppet.com/docs/pe/2016.4/)

[Puppet Glossary](https://docs.puppet.com/references/glossary.html)

----

#### Result

Approved, with 77% hit score, on November 24th, 2017.
