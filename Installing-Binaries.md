## Debian/Ubuntu
You can use Irontec repositories for some of Debian and Ubuntu releases. 
Binaries are built only for amd64 and i386 architectures right now.

Add **one** of the following to yout _/etc/apt/sources.list_

```
deb http://packages.irontec.com/debian squeeze main
deb http://packages.irontec.com/debian wheezy main
deb http://packages.irontec.com/debian jessie main
deb http://packages.irontec.com/ubuntu precise main
deb http://packages.irontec.com/ubuntu trusty main
```

Install Repository key

    # wget http://packages.irontec.com/public.key -q -O - | apt-key add -

Install the package

    # apt-get update
    # apt-get install sngrep

    
## CentOS/Fedora
In Progress

