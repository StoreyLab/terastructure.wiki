The following software is required to install `terastructure`:

- GNU Scientific Library (GSL) with support for GSL BLAS: https://www.gnu.org/software/gsl/
- POSIX Threads (pthread): https://computing.llnl.gov/tutorials/pthreads/

Currently only UNIX systems as supported.

You can clone the `terastructure` source code using the following command: `git clone https://github.com/StoreyLab/terastructure`.

Then, navigate to the `terastructure` directory and run the commands:

```
./configure
make
make install
```

By default, the binary `terastructure` will be installed in /usr/local/bin unless a different prefix is provided to configure. See the file [INSTALL](https://github.com/StoreyLab/terastructure/blob/master/INSTALL) for more details.

## Mac installation

Instructions TBA.
