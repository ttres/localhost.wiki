Puppet Certified Professional 2015
==================================

This is the study résumé I have created to prepare myself for Puppet Certified Professional 2015 exam.

# Language

##[Identify Style Guide recommendations](https://docs.puppetlabs.com/guides/style_guide.html)
Indentation, not using conditionals inside type declarations, always use quotes (except where variables are alone).

##Describe language features
##Identify the core resource types
##Demonstrate knowledge of classes and defines

# Modules
## [Describe how to use modules from the Forge](http://docs.puppetlabs.com/puppet/3.7/reference/modules_installing.html)
Commands:
* installing a module from the Forge: `puppet module install module_name [--version x.y.z] [--environment name] [--modulepath path]`
* listing installed modules: `puppet module list [--tree]`
* searching modules from Forge: `puppet module search`
* uninstalling a module: `puppet module uninstall module_name [--force]`
* upgrading: `puppet module upgrade module_name --version x.y.z`

## [Demonstrate knowledge of module structure](http://docs.puppetlabs.com/puppet/3.7/reference/modules_fundamentals.html#module-layout)
* `module_name/`: name should adhere to `[a-z][a-z0-9_]*` regex
    * `manifests/`: contains all the module manifests
        * `init.pp`: contains the `module_name` class definition
        * `other_class.pp`: contains the `module_name::other_class` definition
    * `files/`: contains static files, which managed nodes can download
        * `service.conf`: `source => puppet:///modules/module_name/service.conf` or `content => file('module_name/service.conf')`
    * `templates/`: contains templates, which module's manifests can use like `template => template('module_name/template_name.erb')`
    * `lib/`: contains plugins, like custom facts and custom resource types
    * `facts.d/`: contains external facts
    * `tests/`: contains examples showing how to declare the module's classes and defined types
    * `spec/`: contains spec tests for any plugins in `lib` directory

## [Identify module authoring best practices](http://docs.puppetlabs.com/puppet/3.7/reference/modules_documentation.html)
* To create a new module: `puppet module generate <USERNAME>-<MODULE NAME>`.
* A `metadata.json` file is obligatory.
* Always use [Semantic Versioning](semver.org).
* Follow the [README template](http://docs.puppetlabs.com/puppet/3.7/reference/READMEtemplate.txt)

# Using Puppet

## Describe environments in Puppet
## Describe the lifecycle of a Puppet run
## Describe Puppet ecosystem component usage
## Describe how to configure a Puppet master

#Puppet Internals

## Describe the purpose of types and providers
## Describe Puppet’s use of SSL certificates

#Classification

## Describe classification

#Console

## Describe Node Manager
## Describe RBAC
## Demonstrate knowledge of how to troubleshoot PE Console
## Describe reporting capabilities in PE Console

#Ecosystem

## Describe the purpose of PuppetDB
## Demonstrate knowledge of Hiera
## Describe the usage of MCollective
## Demonstrate knowledge of Facter
