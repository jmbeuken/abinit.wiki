# Brief introduction

How to maintain code integrity despite numerous modifications (including bug insertion) ?
This is addressed by maintaining a test suite, combining reference input files and corresponding output files,
against which all modifications of ABINIT are confronted, especially when a merge request in the trunk is issued.
For ABINIT, a test farm with about twenty "builders" spread on a dozen of different computers, is available
for running such test suite on different architecture and operating systems.

Buildbot is the software used to launch and analyze the automatic tests of ABINIT on the ETSF test farm. 

## External links
  *  https://buildbot.net/ (the buildbot site)

## Internal links

  * **Configurations**   
    *  [Slave matrix](#slave-matrix)
    *  [Builder matrix](#builder-matrix)
    *  [Additional notes](#additional-notes)

  * **Operations**
    *  [The ABINIT waterfall on the ETSF test farm](https://buildbot.abinit.org/waterfall?reload=100)
    *  [Nightly builds Status](https://bbportal.abinit.org/#/status) (restricted access)

## Particulars
  * [Particulars of the use of buildbot](#particulars-of-the-use-of-buildbot-for-abinit) in the ABINIT environment (e.g. how to trigger the tests, how to handle failures, how to access directly the test farm).
  * [How to add a new test](https://docs.abinit.org/developers/developers_howto/#how-to-add-a-new-test-in-the-test-suite)

***

# Slave matrix

The current reference slave is "alps", with reference [Builder matrix](builder) "alps_gnu_9.3_openmpi".

 | Name  | CPU/GPU | #cores THD | freq(Ghz) RAM(Gb) | OS | compilers | MPI | MATH | misc | purchase | S/N | Name |
 | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
  | abiref   | Xeon E5-2670v3    | 2x12/48  | 2.3 / 32 | CentOS 7.9 | gcc7.4/9.5 | openmpi-4.0.4 mpich-4.0.2 | OpenBLAS | ref py36 ve | _4/15 5Yrs_ | HP DL360 G9 CZJ520082T | abiref |
 | alps     | Xeon Gold 6230 | 2x20/80 | 2.1 / 64 | CentOS 8.3  | gcc8.3/9.3/10.2 ifort-19.1.3 intel-oneAPI NAG-7.1 | mpich-3.3 openmpi-4.0.5   | OpenBLAS mkl_2020  ELPA | py36 | 6/20 3Yrs | HP DL360G10 CZ20190LT4 | alps |
 | atlas    | Xeon E5-2623v4 | 2x4/16 | 2.6 / 64  | CentOS 7.9  | gcc7.4/9.2 ifort18/19.1 | openmpi-3.1.3 mpich-3.3.2 | OpenBLAS mkl2018     | py37 ve| _2017_ | Supermicro | atlas    |
 | bob      | Xeon E5-2603v3  | 2x6/12  | 1.6 / 16 | Fedora 23 | gcc5.3 gcc7.5 |  | atlas 3.10 | py37 conda    | _4/16 4Yrs_  | Dell R430 PowerEdge      |  bob  |
 | buda2    | Xeon Silver 4110 2xK40+TitanV | 2x8 / 32 | 2.1 / 16 | CentOS 7.9 | gcc6.4/8.3 ifort14 | openmpi-3 mpich-3.1  | atlas 3.10 Magma1.5 GSL1.14 | cuda 10 py36 conda | _4/18 3Yrs_  | TDH Supermicro    | buda2    |
 | graphene | Xeon E5-2697     | 1x12/24 | 2.7 / 64  | MacOS 11.5.2  | gcc11.2  | openmpi_4.1.1 | OpenBLAS 0.3.17    | MacPorts py36      | _10/15 3Yrs_ | PowerMac CK82708T1Z9   | graphene |
 | higgs    | Xeon E5-2440     | 2x6/24  | 2.4 / 32 | Ubuntu 18.04LTS | gcc7.5 ifort19.0 | openmpi-3.1 mpich-3.2| mkl 2019      | py37 conda  | _10/17 3Yrs_ | HP DL360 G8 CZJ2511HHR | higgs    |
 | max2     | AMD Opteron 6140 | 2x8/16  | 2.6 / 16 | Slinux 6.10     | gcc5.3 gcc6.5    | mpich3 3.2    | ACML6.0| py37 conda    | 07/11 5Yrs | HP DL165 G7 CZ3126KJC1 | max2     |
 | scope    | AMD EPYC 7502    | 2x32/128| 2.5 / 96 | Ubuntu 18.04LTS | gcc7.5 ifort19.1 | openmpi-4 mpich3-3.3 | mkl 2020      | py36   | 6/20 3Yrs    | HP DL385G10 CZJ520082V | scope    |
 | ubu      | Xeon E5-2670v3   | 2x12/48 | 2.3 / 32 | Ubuntu 16.04LTS | gcc5.3/9.3 ifort15/16/17| mpich3-3.2    | mkl11.2| py37 conda    | _4/15 5Yrs_  | HP DL360 G9 CZ20230JW5 | ubu      |

#cores = # of Cores (**hardware** term that describes the number of independent central processing units)

#THD  = # of Threads (**software** term for the basic ordered sequence of instructions that can be passed through or processed by a single CPU core)

***

# Builder matrix

## The reference builder

The current reference [Slave matrix](slaves) is "alps", with reference builder "alps_gnu_9.3_openmpi (LPR)".

In order to understand the rationale behind the set of the different builders let's first detail this reference builder LPR.

LPR "alps_gnu_9.3_openmpi" is characterized by the following elements :

*  The compiler is gcc 9.3 with "-O2 -g -Wall -Wno-maybe-uninitialized -ffpe-trap=invalid,zero,overflow -fbacktrace -pedantic -fcheck=all" flags.
*  The MPI is Open MPI version 4.0.4.
*  The compilation is done with "make -j 8", with the external libraries : NetCDF-C(-Fortran), HDF5, LibXC, OpenBLAS, Wannier90, BigDFT and PSML, build with MPI and with MPI_IO .

*  GW is compiled with double precision

*  The tests are executed with "./runtests.py" (and the list of tests is coherent with the fallbacks and flags)



This reference builder is not doing everything :

*  The buildsys, abirules, robodoc-parent-abiauty, seq, tparal, gpu tests are not executed by LPR

*  OpenMP, and memory profiling is not activated for LPR

*  Several procedures are not tested by LPR, like distchck.

*  GW is not tested in single precision

*  BigDFT tests are not executed (for the time being)

## The other builders

Each one of the other builders departs from the reference, in order to test the portability of the build system and automatic tests.
The characteristics of this departure are indicated in the last column of the table.

Thus some reference files cannot be generated on abiref. For this purpose, auxiliary reference builders are provided :

*  alps_gnu_9.3_serial (for the seq tests)

*  buda2_gnu_8.5_cuda (for the gpu tests)

*  scope_gnu_10.2_paral (for the tparal tests, that need more than 10 procs)

Also, some bots provide unique services :

*  bob_gnu_7.5_openmp and ubu_intel_16.0_openmp (OpenMP)

*  max2_gnu_6.5_mpich (enable_memory_profiling=yes, detect memory leak)

*  abiref_gnu_9.5_sdebug (for buildsys, abirules, robodoc, distchk [checking the production of the .tar.gz package], html link checker, and robodoc-html tar.gz package)...

*  higgs_gnu_7.5_cov and ubu_intel_16.0_mpich test the BigDFT library.

## Matrix of builders


 | slave    | #nightly builds | builder                    | nightly?       | compilo               | MPI           | linalg                   | Libs Tested | departure from ref                                                                 |
 | -----    | --------------- | -------                    | --------       | -------               | ---           | ------                   | ----------- | ------------------                                                                 |
 | abiref   | 2               | abiref_gnu_9.5_sdebug      | yes            | gnu-9.5               | mpich-4.0.2   | OpenBLAS_0.3.9           |             | many services                                                                      |
 | :::      | :::             | abiref_intel_19.1_mpich    | yes            | intel-19.1.3          | mpich-3.3.2   | mkl 2020                 | APW         | scalapack enabled                                                                  |
 | alps     | 4               | alps_gnu_9.3_openmpi       | reference      | gnu-9.3               | openmpi-4.0.4 | OpenBLAS_0.3.10 fftw3  | ABPW        | -fno-frontend-optimize -ffpe-trap=i,z,o                                          |
 | :::      | :::             | alps_gnu_9.3_serial        | reference      | gnu-9.3               |               | OpenBLAS_0.3.10 fftw3  | APW         | fcheck=all -ffpe-trap=i,z,o                                                      |
 | :::      | :::             | alps_intel_21.4_elpa       | yes            | intel oneAPI_2021.4 | intel mpi     | mkl 2021.4               | APW         | scalapack elpa 2020.11                                                           |
 | :::      | :::             | alps_nag_7.1_openmpi       | yes            | nag-7.1               | openmpi-4.1.2 | netlib_3.10.0            | A           | enable-netcdf-default                                                              |
 | atlas    | 2               | atlas_intel_18.0_openmpi   | yes            | intel-18.0            | openmpi-3.0   | mkl 2018                 | APW         | enable-netcdf-default                                                              |
 | :::      | :::             | atlas_intel_19.1_bdir      | yes            | intel-19.1            | mpich-3.3.2   | mkl 2020                 | APW         | build/ dir enable-netcdf-default                                                 |
 | bob      | 1               | bob_gnu_7.5_openmp         | yes            | gnu-7.5               |               | atlas-3.10               | P           | Fedora packages                                                                    |
 | buda2    | 3               | buda2_gnu_8.5_cuda         | yes            | gnu-8.5               | openmpi-4.1.3 | mkl 2019.0.1 cuda 11.2 |             | enable_gpu                                                                         |
 | :::      | :::             | buda2_gnu_8.2_mpich3       | yes            | gnu-8.2               | mpich-3.2.1   | mkl 2017                 | APW         | -finit=nan                                                                         |
 | :::      | :::             | buda2_intel_17.0_openmpi   | yes            | intel-17.0            | openmpi-4.0.4 | mkl 2017                 | APW         | enable-netcdf-default                                                              |
 | graphene | 1               | graphene_gnu_11.2_macports | yes            | gnu-11.2              | openmpi-4.1.1 | OpenBLAS fftw3         | AW          | MacPorts GW_SP                                                                   |
 | higgs    | 1               | higgs_intel_19.0_serial    | yes            | intel-19.0            |               | mkl 2019                 | APW         |                                                                                    |
 | :::      | :::             | higgs_gnu_7.5_triqs2       | no             | gnu-7.5               | mpich-3.2     | netlib fftw3           |             | triqs 2.0.x                                                                        |
 | :::      | :::             | higgs_gnu_7.5_cov          | odonly         | gnu-7.5               | mpich-3.2     | mkl 2019                 | ABPW        | coverage analysis enable-netcdf-default                                          |
 | :::      | :::             | higgs_gnu_7.5_hpc          | no             | gnu-7.5               |               |                          |             | hpc tests                                                                          |
 | max2     | 1               | max2_gnu_6.5_mpich         | yes            | gnu-6.5               | mpich-3.2     | acml 6                   | APW         | enable_memory_profiling                                                            |
 | scope    | 2               | scope_gnu_10.2_paral       | ref for tparal | gnu-10.2              | mpich-3.2     | OpenBLAS                 | PW          | mpirun -np 2 if max_nprocs allows it (dynamically)   enable-netcdf-default GW_SP |
 | :::      | :::             | scope_gnu_7.5_dep          | yes            | gnu-7.5               | mpich-3.2     | OpenBLAS                 | PW          | check dependency enable-netcdf-default                                           |
 | :::      | :::             | scope_gnu_10.2_s64         | no             | gnu-10.2              | mpich-3.2     | OpenBLAS                 | PW          | tutoparal with np=64                                                               |
 | ubu      | 3               | ubu_gnu_9.2_openmpi        | yes            | gnu-9.2.0             | openmpi-4.0.2 | mkl 11.2                 | APW         | check=all -fno-frontend-optimize                                                 |
 | :::      | :::             | ubu_intel_16.0_mpich       | yes            | intel-16.0            | mpich-3.2     | mkl 11.3                 | ABPW        |                                                                                    |
 | :::      | :::             | ubu_intel_16.0_openmp      | yes            | intel-16.0            |               | mkl 11.3                 | A           | OpenMP / dfti                                                                      |

*Caption for external fallbacks : A= AtomPAW, B= BigDFT, P= PSML+XMLF90, W= Wannier90 * Mandatory fallbacks : linalg, netCDF-C/netCDF-Fortran with HDF5 support and libXC


***

# Particulars of the use of buildbot for ABINIT

***

# Additional notes

Sometimes, during transition periods, the file **config/specs/testfarm.conf** is automatically replaced by the file with the same name, present on the gitlab machine, with path

**/home/buildbot/WorkSpace/abinit/Buildmaster/buildbot_slave/testfarm.conf**

When this is the case, there is a buildbot step entitled “downloading to…”
