## Installing the Bayesembler
The Bayesembler runs on both Linux and OS X and is freely available under the [MIT License](http://opensource.org/licenses/MIT).
### Static builds 
* Linux x86_64 ([latest release](https://github.com/bioinformatics-centre/bayesembler/releases/download/v1.1.1/bayesembler_v1.1.1_linux_x86_64.tar.gz))
* OS X x86_64 (will be available soon)

### Building the Bayesembler from source using CMake
1. Install [CMake](http://www.cmake.org/)
1. Install the [Boost](http://www.boost.org/), [Eigen](http://eigen.tuxfamily.org/) and [Bamtools](https://github.com/pezmaster31/bamtools) libraries
1. Install the [CEM](http://alumni.cs.ucr.edu/~liw/cem.html) assembler and [samtools](http://www.htslib.org/) and set the environment variables CEM_PROCESSSAM_PATH and SAMTOOLS_PATH to the locations of the processsam (part of CEM) and samtools binaries, respectively
1. Download the Bayesembler source code ([latest release](https://github.com/bioinformatics-centre/bayesembler/archive/v1.1.1.tar.gz)) or `git clone https://github.com/bioinformatics-centre/bayesembler.git`
1. Add a `CMakeLists.txt` file to your `src` directory ([example Bayesembler CMakeLists.txt](https://github.com/bioinformatics-centre/bayesembler/wiki/CMakeLists.txt-example))
1. `mkdir build` next to your `src` directory
1. In `build`, `cmake ../src` and `make`