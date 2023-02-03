# For compiling in Debian 11:

32 bit LIBRARIES FOR SPCOMP

* tried: apt-get install clang lib32stdc++-7-dev lib32z1-dev libc6-dev-i386 linux-libc-dev:i386
* tried: apt-get install clang lib32stdc++-7-dev lib32z1-dev libc6-dev-i386 linux-libc-dev:i386
* tried: apt-get install lib32z1 libncurses5:i386 libbz2-1.0:i386 lib32gcc1 lib32stdc++6 libtinfo5:i386 libcurl3-gnutls:i386 libsdl2-2.0-0:i386

these two worked:
* apt-get install libc6-i386
* apt-get install lib32stdc++6

