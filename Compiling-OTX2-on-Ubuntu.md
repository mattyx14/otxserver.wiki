# **UBUNTU 16 IS RECOMMENDED!**
If you want to use **UBUNTU 18 or newer** you, will have to manually install openssl 1.0.2, since the package 'libssl-dev' contains a newer version not compatible with OTX2!

# COMPILING IN UBUNTU LINUX FOR OTX SERVER 2.X.S.4(2-3)

A detailed and always up-to-date tutorial may be found here:
Download required packages
Launch a terminal, and paste in the following commands:

	apt-get update
	apt-get install git subversion autoconf build-essential pkg-config libboost-dev  libgmp3-dev libxml2-dev libtcmalloc-minimal4 liblua5.1-0-dev libmysqlclient-dev ccache libboost-filesystem-dev libboost-regex-dev libboost-system-dev libboost-thread-dev screen libssl-dev libboost-iostreams-dev

(ps, on debian 8+, you must enable backports, or better yet, replace `libmysqlclient-dev` with `libmariadbclient-dev-compat`)

Compiling

Download sources - Launch a terminal, and paste in this command:

for otx2:

	git clone https://github.com/mattyx14/otxserver.git -b otxserv2

Launch a terminal, and type this:
Into Folder run:

	sh ./autogen.sh && ./configure --enable-server-diag --enable-mysql --enable-root-permission && make -j $(nproc)
where $(nproc) is the amount of cores that the system will use to compile the sources. If you have a system with 4 cores, it should be like this:

	sh ./autogen.sh && ./configure --enable-server-diag --enable-mysql --enable-root-permission && make -j 4
<br>

**If it fails with an error about the libtcmalloc-minimal4 not being found, open the configure.ac file inside the sources folder and look for '/usr/lib/libtcmalloc_minimal.so.4' and change it to the correct path.**_(it may vary based on your operational system)_

<br>
If you using 7x, protocol version can be changed in the Makefile.am - $(OPTIONAL_FLAGS), just add -D_MULTIPLATFORM7X where X is 6 or 7.

	-D_MULTIPLATFORM77
	-D_MULTIPLATFORM76

If you no use this flags the compilation for default is 7.4
