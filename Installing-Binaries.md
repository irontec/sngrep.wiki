## Debian / Ubuntu

 **If you're using a recent version of Debian/Ubuntu, you can find sngrep in the official Debian/Ubuntu repositories. (thanks to [@linuxmaniac](https://github.com/linuxmaniac))**

Otheriwse, you can use Irontec repositories for some of Debian and Ubuntu releases. <br/>

Binaries are built only for amd64 and i386 architectures right now with all supported features enabled.

###### Debian
Add Irontec repositories entry in your _/etc/apt/sources.list_ <br/>
Use your distrubution source line (**only one of these**)

<pre>
deb http://packages.irontec.com/debian jessie main
deb http://packages.irontec.com/debian stretch main
deb http://packages.irontec.com/debian buster main
deb http://packages.irontec.com/debian bullseye main
deb http://packages.irontec.com/debian bookworm main</pre>

###### Ubuntu
Add Irontec repositories entry in your _/etc/apt/sources.list_ <br/>
Use your distrubution source line (**only one of these**)

<pre>
deb http://packages.irontec.com/ubuntu xenial main
deb http://packages.irontec.com/ubuntu bionic main
deb http://packages.irontec.com/ubuntu focal main
deb http://packages.irontec.com/ubuntu jammy main
deb http://packages.irontec.com/ubuntu noble main</pre>

Install Repository key

     wget http://packages.irontec.com/public.key -q -O /etc/apt/trusted.gpg.d/irontec-debian-repository.asc
  
  Newer releases must use 256 key instead

     wget http://packages.irontec.com/public-256.key -q -O /etc/apt/trusted.gpg.d/irontec-debian-repository.asc


Install the package

    apt-get update
    apt-get install sngrep

## Fedora / CentOS / RHEL Linux / AlmaLinux

sngrep is available from the [[community build server|https://copr.fedorainfracloud.org/coprs/irontec/sngrep/]] <br/>

Enable the repository

    dnf copr enable irontec/sngrep

or 

    yum copr enable irontec/sngrep


Install sngrep package

    dnf install sngrep

or

    yum install sngrep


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

## Static binaries

Static binaries for i386 and amd64 can be found in https://packages.irontec.com/binaries/
