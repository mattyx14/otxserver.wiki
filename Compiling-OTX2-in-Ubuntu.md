# COMPILING IN UBUNTU LINUX FOR OTX SERVER 2.X.S.4(2-3)

A detailed and always up-to-date tutorial may be found here:
Download required packages
Launch a terminal, and paste in the following commands:

	apt-get update
	apt-get install git subversion autoconf build-essential pkg-config libboost-dev libgmp3-dev libxml2-dev liblua5.1-0-dev libmysqlclient-dev ccache libboost-filesystem-dev libboost-regex-dev libboost-system-dev libboost-thread-dev screen libssl-dev libboost-iostreams-dev

(ps, on debian 8+, you must enable backports, or better yet, replace `libmysqlclient-dev` with `libmariadbclient-dev-compat`)

Compiling
Download sources - Launch a terminal, and paste in this command:

for otx2:

	git clone https://github.com/mattyx14/otxserver.git -b otxserv2

Launch a terminal, and type this:
Into Folder run:

	sh ./autogen.sh && ./configure --enable-server-diag --enable-mysql --enable-root-permission && make -j $(nproc)

If you using 7x, protocol version can be changed in the Makefile.am - $(OPTIONAL_FLAGS), just add -D_MULTIPLATFORM7X where X is 6 or 7.

	-D_MULTIPLATFORM77
	-D_MULTIPLATFORM76

If you no use this flags the compilation for default is 7.4
