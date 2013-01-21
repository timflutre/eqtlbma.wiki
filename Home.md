## Overview
eQtlBma is a package implementing statistical methods aiming at detecting eQTLs jointly in multiple subgroups (e.g. tissues). More details in the preprint available on arXiv ([Flutre _et al_](http://arxiv.org/abs/1212.4786), see also [Wen & Stephens](http://arxiv.org/abs/1111.1210) and [Wen](http://arxiv.org/abs/1208.4621)).

## Installation
First you need to retrieve the code, whether by [downloading a tagged release](https://github.com/timflutre/eqtlbma/tags) as a compressed archive (most users would do this), or by cloning the whole repository (only if you want to contribute to the code).

Then, it should be possible to install the package easily with the following commands:
`tar xzvf eqtlbma-1.0.tar.gz; cd eqtlbma-1.0; autoreconf --force; ./configure; make; make check; make install`

If you have any trouble while doing this, it's likely not due to the package itself. Indeed, it uses the GNU Build System (Autotools) in order to be portable. Therefore, any error may rather be due to the fact that your system has versions of the Autotools that are a bit too old, or you didn't provide enough options required for a successful compilation of the code. To solve this, upgrade your system and/or read the file `INSTALL`.

Note that "[autoreconf](http://www.gnu.org/software/autoconf/manual/autoconf.html#autoreconf-Invocation)" needs to be run in order to create the "configure" script. Otherwise, a release of the code used in Flutre _et al_ is available [here](http://stephenslab.uchicago.edu/software.html#eqtlbma) and it already contains the "configure" script.

## Usage
Thanks to the GNU Build System, it's easy to access the manual of the package in different ways:
* directly in a terminal via `info eqtlbma` (the "info" file is created when running `make`, and is installed when running `make install`);
* by opening `doc/manual_eqtlbma.pdf` with any pdf viewer (after running `make pdf`);
* by opening `doc/manual_eqtlbma.html/index.html` with any internet browser (after running `make html`).

Note that the manual doesn't describe the methods in details. Read the [preprint](http://arxiv.org/abs/1212.4786) instead.

## Troubleshooting
For anything related to the package, be sure that you read the manual as well as its FAQ. If this doesn't answer your question(s), you can [add an issue](https://github.com/timflutre/eqtlbma/issues) on Github.

## NEWS
* 16/1/2013: first public release (v1.0)

## Authors
* Timothée Flutre (University of Chicago)
* Xiaoquan Wen (University of Michigan)

Please let us know if you want to substantially contribute to the code and fork the repository.