# Definition
Red Hat is a GNU/[[Linux]] [distribution](http://en.wikipedia.org/wiki/List_of_Linux_distributions).

# External References
Yum and repository tools by example: http://sysadvent.blogspot.com.br/2013/12/day-4-yum-and-repository-tools-by.html

## Packages
yum-utils: set of utilities to deal with RPM packages. http://yum.baseurl.org/wiki/YumUtils (tip taken from https://sysadmincasts.com/episodes/44-patching-the-ghost-glibc-gethostbyname-cve-2015-0235-bug)

# Tips
## RPM commands
> rpm -qa --queryformat "%{NAME} %{INSTALLTIME:date}\n" | grep "Nov 2011"

In RPM, determine which packages where installed in Nov 2011.