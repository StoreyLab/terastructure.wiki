The following software is required to install `terastructure`:

- GNU Scientific Library (GSL) with support for GSL BLAS: https://www.gnu.org/software/gsl/
- POSIX Threads (pthread): https://computing.llnl.gov/tutorials/pthreads/

Currently `terastructure` runs smoothest on UNIX systems. See Mac installation section for additional details.

You can clone the `terastructure` source code using the following command: `git clone https://github.com/StoreyLab/terastructure`.

Then, navigate to the `terastructure` directory and run the commands:

```
./configure
make
make install
```

By default, the binary `terastructure` will be installed in /usr/local/bin unless a different prefix is provided to configure. See the file [INSTALL](https://github.com/StoreyLab/terastructure/blob/master/INSTALL) for more details.

## Mac installation

We have a branch `macinstall` (https://github.com/StoreyLab/terastructure/tree/macinstall) where some modifications have been made that will allow `terastructure` to compile on Macs.