# Definition
> Packer is a tool for creating identical machine images for multiple platforms from a single source configuration.

# External Resources
Home Page: http://www.packer.io/

What is [[Packer]]? http://sysadvent.blogspot.com.br/2013/12/day-14-what-is-packer.html

Testing [[Packer]] Created Images With [[Serverspec]]: http://www.morethanseven.net/2014/01/01/testing-packer-created-images-with-serverspec/

[[Docker]] support into [[Packer]]: https://news.ycombinator.com/item?id=7067648

Creating [[Windows]] base images using [[Packer]] and [[Boxstarter]]: http://www.hurryupandwait.io/blog/creating-windows-base-images-for-virtualbox-and-hyper-v-using-packer-boxstarter-and-vagrant
 
## Plugins (??)
packer-provisioner-host-command: a [[packer]] provisioner that works much like the typical [[packer]] 'shell' provisioner, except that it works on the host machine (i.e. the [[packer]] build machine) instead of the guest/remote environment. The rationale for this is to have an automated step to run something like [[serverspec]] tests against a [[packer]] built machine. https://github.com/shaunduncan/packer-provisioner-host-command
