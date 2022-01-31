## Debian / Ubuntu

 **If you're using a recent version of Debian/Ubuntu, you can find sngrep in the official Debian/Ubuntu repositories. (thanks to [@linuxmaniac](https://github.com/linuxmaniac))**

Otheriwse, you can use Irontec repositories for some of Debian and Ubuntu releases. <br/>

Binaries are built only for amd64 and i386 architectures right now with all supported features enabled.

###### Debian
Add Irontec repositories entry in your _/etc/apt/sources.list_ <br/>
Use your distrubution source line (**only one of these**)

<pre>deb http://packages.irontec.com/debian squeeze main
deb http://packages.irontec.com/debian wheezy main
deb http://packages.irontec.com/debian jessie main
deb http://packages.irontec.com/debian stretch main</pre>

###### Ubuntu
Add Irontec repositories entry in your _/etc/apt/sources.list_ <br/>
Use your distrubution source line (**only one of these**)

<pre>deb http://packages.irontec.com/ubuntu trusty main
deb http://packages.irontec.com/ubuntu precise main
deb http://packages.irontec.com/ubuntu vivid main
deb http://packages.irontec.com/ubuntu xenial main
deb http://packages.irontec.com/ubuntu zesty main
deb http://packages.irontec.com/ubuntu artful main</pre>

Install Repository key

    wget http://packages.irontec.com/public.key -q -O - | apt-key add -

Install the package

    apt-get update
    apt-get install sngrep

    
## CentOS / RHEL
You can use Irontec repositories for some of CentOS (5,6,7,8) and Red Hat versions (5,6,7,8). <br/>
Binaries are built only for amd64 and i386 architectures without SSL support.

Add Irontec repo information to _/etc/yum.repos.d/irontec.repo_ <br/>

For Centos:
<pre>[irontec]
name=Irontec RPMs repository
baseurl=http://packages.irontec.com/centos/$releasever/$basearch/</pre>

For Red Hat Enterprise Linux:
<pre>[irontec]
name=Irontec RPMs repository
baseurl=http://packages.irontec.com/rhel/$releasever/$basearch/</pre>

Add Irontec repositories public key:

    rpm --import http://packages.irontec.com/public.key

And install the package

    yum install sngrep

If you find trouble installing due to gpg errors try

    yum --nogpgcheck install sngrep

## Fedora Linux

sngrep is available from the [[community build server|https://copr.fedorainfracloud.org/coprs/irontec/sngrep/]] <br/>

Enable the repository

    dnf copr enable irontec/sngrep

Install sngrep package

    dnf install sngrep


## Alpine Linux
sngrep is available in community repositories starting from Alpine v3.3 (Thx Francesco Colista!)

Decomment community repository from /etc/apk/repositories (if commented)
 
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

## OpenWRT/LEDE
You can use official repositories for installing sngrep using:

    opkg install sngrep
