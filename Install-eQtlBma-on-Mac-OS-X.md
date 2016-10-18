The eQtlBma package can be compiled and installed on Mac OS X. Because several of the libraries and software installed natively in Mac OS X are incompatible with the current eQtlBma implementation, you will likely have to re-install some of these software packages/libraries. To facilitate this process of installing different library/software versions, we *highly* recommend using [Homebrew](http://brew.sh). 

The instructions below assume that you are using Homebrew. Bear in mind that the exact installation steps may be slightly different depending on the version of Mac OS X and Homebrew you are using. (Most recently, we confirmed that these steps work on a MacBook running Mac OS X 10.11.6, XCode 8.0 and Homebrew 1.0.7.) Homebrew, in particular, seems to be in a constant state of evolution. Please [post an issue](https://github.com/timflutre/eqtlbma/issues) if you experience any problems with the installation steps provided here.

1. Install [XCode](https://developer.apple.com/xcode), then install the command-line tools: `xcode-select --install`. 

2. Install Homebrew 1.0.7 from [here](http://brew.sh).

3. Install GCC 4.8.5 using Homebrew: `brew install homebrew/versions/gcc48`

4. Install GSL 1.16: `brew install homebrew/versions/gsl1`

5. Install zlib 1.2.8: `brew install homebrew/dupes/zlib`

6. Install R (3.3.1 or a more recent version) from [here](http://r-project.org).

7. Install R package MASS (version 7.3-45 or greater) if it isn't installed already.

8. Finally, to install eQtlBma in your home directory (`$HOME`), enter:

```
./configure --prefix=$HOME/eqtlbma \
  LDFLAGS="-L/usr/local/lib -L/usr/local/opt/zlib/lib" CXX="g++-4.8" \
  CPPFLAGS="-I/usr/local/include -I/usr/local/opt/zlib/include"
```

These installation instructions are based on [a previous discussion](https://github.com/timflutre/eqtlbma/issues/24).

The documentation is available in doc/manual_eqtlbma.pdf.