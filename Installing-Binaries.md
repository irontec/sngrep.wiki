## Debian / Ubuntu

 **If you're using a recent version of Debian/Ubuntu, you can find sngrep in the official Debian/Ubuntu repositories. (thanks to @linuxmaniac)**

Otheriwse, you can use Irontec repositories for some of Debian and Ubuntu releases. <br/>

Binaries are built only for amd64 and i386 architectures right now with all supported features enabled.

###### Debian
Add Irontec repositories entry in your _/etc/apt/sources.list_ <br/>
Use your distrubution source line

<pre>deb http://packages.irontec.com/debian squeeze main
deb http://packages.irontec.com/debian wheezy main
deb http://packages.irontec.com/debian jessie main</pre>

###### Ubuntu
Add Irontec repositories entry in your _/etc/apt/sources.list_ <br/>
Use your distrubution source line

<pre>deb http://packages.irontec.com/ubuntu trusty main
deb http://packages.irontec.com/ubuntu precise main
deb http://packages.irontec.com/ubuntu vivid main</pre>

Install Repository key

    wget http://packages.irontec.com/public.key -q -O - | apt-key add -

Install the package

    apt-get update
    apt-get install sngrep

    
## CentOS / Fedora / RHEL
You can use Irontec repositories for some of CentOS (5,6,7), Fedora (20,21) and Red Hat versions (5,6,7). <br/>
Binaries are built only for amd64 and i386 architectures without SSL support.

Add Irontec repo information to _/etc/yum.repos.d/irontec.repo_ <br/>
Replace _dist_ with **centos**, **fedora** or **rhel**.

<pre>[irontec]
name=Irontec RPMs repository
baseurl=http://packages.irontec.com/<i>dist</i>/$releasever/$basearch/</pre>

Add Irontec repositories public key:

    rpm --import http://packages.irontec.com/public.key

And install the package

    yum install sngrep

## Alpine Linux
You can find sngrep in testing repositories. (Thx Francesco Colista!)

Decomment testing repository from /etc/apk/repositories or [add it](http://wiki.alpinelinux.org/wiki/Alpine_Linux_package_management#Packages_and_Repositories)
 
Update your package list

    apk update

Install sngrep

    apk add sngrep

## Gentoo
You can find an unofficial ebuilds for sngrep at [[Gentoo Bugtracker System|https://bugs.gentoo.org/show_bug.cgi?id=534780]] (Thanks to spacedream)

Feel free to vote if you would like to see sngrep be part of Gentoo portage tree.

## Arch
You can find an unofficial PKGBUILD for Arch at [ArchLinux User Repositories](https://aur.archlinux.org/packages/sngrep/) (thanks to w1ngnutt)

Feel free to vote if you would like to see sngrep at official Arch repositories.

## OSX
OSX users can install sngrep using [homebrew](https://github.com/Homebrew/homebrew)

    brew install sngrep
