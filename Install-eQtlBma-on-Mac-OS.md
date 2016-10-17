The eQtlBma package can be compiled and installed on Mac OS X. Because several of the libraries and software installed natively in Mac OS X are incompatible with the current eQtlBma implementation, you will likely have to re-install some of these software packages and libraries. To facilitate this process of installing different library/software versions, we *highly* recommend using [Homebrew](http://brew.sh). 

The instructions below assume that you are using Homebrew. Bear in mind that the exact installation steps may be slightly different depending on the version of Mac OS X and Homebrew you are using. (Most recently, we confirmed that these steps worked on a MacBook running Mac OS X 10.11.6 and Homebrew 1.0.7.) Homebrew, in particular, seems to be in flux. Please post an Issue if you experience any problems with the installation steps provided here.

1) install [XCode](https://developer.apple.com/xcode/) to get the gcc compiler as well as other tools. Apple requires you to register on their website before being allowed to download XCode. The package itself is quite big. Once the install is done, open a terminal and run "gcc --version". Check also for "curl --version".

2) install the GNU Autotools (for portable installation). Open a terminal and follow the steps below (the tests via "make check" are commented because they take time to run):

```Shell
mkdir -p ~/src_ext # where all packages will be downloaded and compiled
sudo mkdir -p /usr/local # where all packages will be installed
```

```Shell
cd ~/src_ext
curl -o autoconf-2.69.tar.gz ftp://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.gz
tar xzvf autoconf-2.69.tar.gz
cd autoconf-2.69
./configure
make
#make check
sudo make install
```

```Shell
cd ~/src_ext
curl -o automake-1.13.1.tar.gz ftp://ftp.gnu.org/gnu/automake/automake-1.13.1.tar.gz
tar xzvf automake-1.13.1.tar.gz
cd automake-1.13.1
./configure AUTOCONF=/usr/local/bin/autoconf
make
#make check
sudo make install
```

```Shell
cd ~/src_ext
curl -o libtool-2.4.2.tar.gz ftp://ftp.gnu.org/gnu/libtool/libtool-2.4.2.tar.gz
tar xzvf libtool-2.4.2.tar.gz
cd libtool-2.4.2
./configure AUTOCONF=/usr/local/bin/autoconf AUTOMAKE=/usr/local/bin/automake
make
#make check
sudo make install
```

```Shell
cd ~/src_ext
curl -o texinfo-5.2.tar.gz http://ftp.gnu.org/gnu/texinfo/texinfo-5.2.tar.gz
tar xzvf texinfo-5.2.tar.gz
cd texinfo-5.2
./configure AUTOCONF=/usr/local/bin/autoconf AUTOMAKE=/usr/local/bin/automake
make
#make check
sudo make install
```

3) install zlib (to handle compressed files) and gsl (for numerical computations). Open a terminal and follow the steps below:

```Shell
cd ~/src_ext
curl -o zlib-1.2.8.tar.gz http://zlib.net/zlib-1.2.8.tar.gz
tar xzvf zlib-1.2.8.tar.gz
cd zlib-1.2.8
./configure
make
#make check
sudo make install
```

```Shell
cd ~/src_ext
curl -o gsl-1.16.tar.gz ftp://ftp.gnu.org/gnu/gsl/gsl-1.16.tar.gz
tar xzvf gsl-1.16.tar.gz
cd gsl-1.16
./configure --prefix=/usr/local
make
#make check
sudo make install
```

4) install GNU getopt to allow bash scripts to recognize long options (it depends on GNU gettext). Open a terminal and follow the steps below:

```Shell
cd ~/src_ext
curl -o gettext-0.18.3.1.tar.gz http://ftp.gnu.org/pub/gnu/gettext/gettext-0.18.3.1.tar.gz
tar xzvf gettext-0.18.3.1.tar.gz
cd gettext-0.18.3.1
./configure AUTOCONF=/usr/local/bin/autoconf AUTOMAKE=/usr/local/bin/automake
make
sudo make install
```

```Shell
cd ~/src_ext
curl -o getopt-1.1.5.tar.gz http://software.frodo.looijaard.name/getopt/file/getopt-1.1.5.tar.gz
make LDFLAGS="-lintl"
sudo make install
```

5) finally, install eQtlBma. Open a terminal and follow the steps below::

```Shell
cd ~/src_ext
curl -o eqtlbma-1.2.1.tar.gz -L https://github.com/timflutre/eqtlbma/archive/v1.2.1.tar.gz
# or: wget -O master.zip https://github.com/timflutre/eqtlbma/archive/master.zip
tar xzvf eqtlbma-1.2.1.tar.gz; cd eqtlbma-1.2.1/
# or: unzip master.zip; cd eqtlbma-master/
/usr/local/bin/autoreconf --force
./configure AUTOCONF=/usr/local/bin/autoconf AUTOMAKE=/usr/local/bin/automake LDFLAGS="-L/usr/local/lib"
make
./tests/test_basic.bash -e ~/src_ext/eqtlbma-1.2.1/src/eqtlbma -R ~/src_ext/eqtlbma-1.2.1/tests/functional_tests.R # this requires R v >= 2.15
make pdf
sudo make install
```

The documentation is available in doc/manual_eqtlbma.pdf.