Topics:

- Command line options
- File formats supported
- Output

# Command line options

Required options:
- `-file <name>`: location by individuals matrix of SNP values (0,1,2)
- `-n <N>`: number of individuals
- `-l <L>`: number of locations
- `-k <K>`: number of populations

Other options:
- `-help`: usage
- `-label`: descriptive tag for the output directory
- `-file-suffix`: save files with the corresponding iteration as suffix
- `-force`:  overwrite existing output directory
- `-rfreq <val>`: checks for convergence and logs output every <val> iterations
- `-idfile <name>`: file containing individual name/meta-data, one per line
- `-seed <val>`: value is a real number (read as "double") and sets the seed for GSL 

# File formats supported

# Output