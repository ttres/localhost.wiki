# Definition
> Docker is an open-source project to easily create lightweight, portable, self-sufficient containers from any application. The same container that a developer builds and tests on a laptop can run at scale, in production, on VMs, bare metal, OpenStack clusters, public clouds and more.

# External Resourses
Home Page: http://www.docker.io/

[[JBoss]] page: http://www.jboss.org/docker/

## Images repository
[[Docker]] Hub: https://hub.docker.com/account/signup/

[[Docker]] Index: https://index.docker.io/

Dock: is a shell script to help you easily bootstrap databases and other tools that you need for development purposes. https://github.com/bripkens/dock

## Tools
[Boot2Docker](https://github.com/steeve/boot2docker) [[Vagrant]] box: If you work solely with [[Docker]], this box lets you keep your [[Vagrant]] workflow and work in the most minimal [[Docker]] environment possible. https://github.com/mitchellh/boot2docker-vagrant-box

[[Docker]] [[Puppet]] Module: http://forge.puppetlabs.com/garethr/docker

Shipyard: a web-UI for [[Docker]]. [Main page](http://shipyard-project.com/), [GitHub project](https://github.com/shipyard/shipyard)

[[Maven]] plugin for [[Docker]]: https://github.com/bibryam/docker-maven-plugin

[[MCollective]] [[Docker]] agent: https://github.com/aschmidt75/mcollective-docker-agent

[[Docker]]-[[Vagrant]]-images: all the necessary ingredients to build a [[Docker]] image for use with [[Vagrant]]. https://github.com/BashtonLtd/docker-vagrant-images

## Articles and posts
Can Containers and Configuration Management Co-exist? http://puppetlabs.com/blog/can-containers-and-configuration-management-co-exist

Building [[Puppet]]-based applications inside [[Docker]]: http://www.kartar.net/2013/12/building-puppet-apps-inside-docker/

[[Continuous Delivery]] with [[Docker]] and [[Jenkins]]: [part 1](http://blog.howareyou.com/post/62157486858/continuous-delivery-with-docker-and-jenkins-part-i)

[[Continuous Integration]] Using [[Docker]]: http://www.activestate.com/blog/2014/01/using-docker-run-ruby-rspec-ci-jenkins

[[Docker]] support into [[Packer]]: https://news.ycombinator.com/item?id=7067648

Building [[Puppet]]-Based Applications Inside [[Docker]]: http://puppetlabs.com/blog/building-puppet-based-applications-inside-docker

[[Docker]] Log Management Using Fluentd: http://jasonwilder.com/blog/2014/03/17/docker-log-management-using-fluentd/

[[Docker]] ecosystem mapped out: http://allthingsplatforms.com/platforms/docker-ecosystem-mapped-out/

Integration testing with [[Maven]] and [[Docker]]: http://www.javacodegeeks.com/2014/03/integration-testing-with-maven-and-docker.html

[[Docker]] Misconceptions: https://devopsu.com/blog/docker-misconceptions/

[[Docker]] & [[Puppet]] for Application Management — and Sanity: http://puppetlabs.com/blog/docker-and-puppet-for-application-management

How to Set Up TravisCI-like [[Continuous Integration]] with [[Docker]] and [[Jenkins]]: "(...) we wanted our tests to run whenever a pull request is opened and whenever a new commit is added to an open pull request." https://zapier.com/engineering/continuous-integration-jenkins-docker-github/

Squashing [[Docker]] Images: A common problem when building docker images is that they can get big quickly. A base image can be a tens to hundreds of MB in size. Installing a few packages and running a build can easily create a image that is a 1GB or larger. If you build an application in your container, build artifacts can stick around and end up getting deployed. http://jasonwilder.com/blog/2014/08/19/squashing-docker-images/

Understanding the key differences between [[LXC]] and [[Docker]]: http://www.flockport.com/lxc-vs-docker/

Why I love [[Docker]]... and why you'll love it too: http://blog.docker.com/2015/03/why-i-love-docker-and-why-youll-love-it-too/

Eight [[Docker]] Development Patterns: http://hokstad.com/docker/patterns

Create cognitive plugins for [[Minecraft]] with [[Bluemix]], [[Docker]], and [[Watson]]: learn how to use Docker, Eclipse, and Bluemix to develop, extend, and host your own Minecraft servers. [Part 1](http://www.ibm.com/developerworks/cloud/library/cl-bluemix-minecraft-docker-trs-1/index.html), [part 2](http://www.ibm.com/developerworks/cloud/library/cl-bluemix-minecraft-plugins-trs-2/index.html), [part 3](http://www.ibm.com/developerworks/cloud/library/cl-bluemix-minecraft-spigot-trs-3/index.html) and [part 4](http://www.ibm.com/developerworks/cloud/library/cl-bluemix-minecraft-watson-trs-4/index.html).

Securing [[Docker]] with TLS certificates: create SSL certificates to connect [[docker]] engine and his API. http://tech.paulcz.net/2016/01/secure-docker-with-tls/

An Orchestrated [[Puppet]] Infrastructure with [[Docker]] and [[Rancher]]: Puppet infrastructure on top of Docker, with the help of the Rancher orchestrator. http://www.camptocamp.com/en/actualite/an-orchestrated-puppet-infrastucture-with-docker-and-rancher/

9 Critical Decisions for Running [[Docker]] in Production: Transitioning to a Docker production environment isn't quite as easy as it sounds. There's more to it than just shipping your locally built container image into a production environment. http://blog.cloud66.com/9-crtitical-decisions-needed-to-run-docker-in-production/