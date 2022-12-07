<hr noshade="noshade">
<center>
<a href="Home"> [Home]</a>
<a href="Planning"> [Planning]</a>
<a href="Testing,-buildbot-and-the-test-farm"> [Testing,buildbot and the test farm]</a>
<a href="Git"> [Git]</a>
</center>
<hr noshade="noshade">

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
  * [Code Coverage](#code-coverage)
  * [How to add a new test](https://docs.abinit.org/developers/developers_howto/#how-to-add-a-new-test-in-the-test-suite).
  * [How to add a new variable](https://docs.abinit.org/developers/developers_howto/#how-to-add-a-new-input-variable).

***

# Slave matrix

The current reference slave is "alps", with reference [Builder matrix](#builder-matrix) "alps_gnu_9.3_openmpi".

 | Name  | CPU/GPU | #cores THD | freq(Ghz) RAM(Gb) | OS | compilers | MPI | MATH | misc | purchase | S/N | Name |
 | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
  | abiref   | Xeon E5-2670v3    | 2x12/48  | 2.3 / 32 | CentOS 7.9 | gcc7.4/9.5 | openmpi-4.0.4 mpich-4.0.2 | OpenBLAS | ref py36 ve | _4/15 5Yrs_ | HP DL360 G9 CZJ520082T | abiref |
 | alps     | Xeon Gold 6230 | 2x20/80 | 2.1 / 64 | CentOS 8.3  | gcc8.3/9.3/10.2 ifort-19.1.3 intel-oneAPI NAG-7.1 | mpich-3.3 openmpi-4.0.5   | OpenBLAS mkl_2020  ELPA | py36 | 6/20 3Yrs | HP DL360G10 CZ20190LT4 | alps |
 | atlas    | Xeon E5-2623v4 | 2x4/16 | 2.6 / 64  | CentOS 7.9  | gcc7.4/9.2 ifort18/19.1 | openmpi-3.1.3 mpich-3.3.2 | OpenBLAS mkl2018     | py37 ve| _2017_ | Supermicro | atlas    |
 | bob      | Xeon E5-2603v3  | 2x6/12  | 1.6 / 16 | Fedora 23 | gcc5.3 gcc7.5 |  | atlas 3.10 | py37 conda    | _4/16 4Yrs_  | Dell R430 PowerEdge      |  bob  |
 | buda2    | Xeon Silver 4110 2xK40+TitanV | 2x8 / 32 | 2.1 / 16 | CentOS 7.9 | gcc8.3/8.5 ifort17 | openmpi-3 mpich-3.1  | atlas 3.10 Magma1.5 GSL1.14 | cuda 10 py36 conda | _4/18 3Yrs_  | TDH Supermicro    | buda2    |
 | graphene | Xeon E5-2697     | 1x12/24 | 2.7 / 64  | MacOS 11.5.2  | gcc11.2  | openmpi_4.1.1 | OpenBLAS 0.3.17    | MacPorts py36      | _10/15 3Yrs_ | PowerMac CK82708T1Z9   | graphene |
 | higgs    | Xeon E5-2440     | 2x6/24  | 2.4 / 32 | Ubuntu 18.04LTS | gcc7.5 ifort19.0 | openmpi-3.1 mpich-3.2| mkl 2019      | py37 conda  | _10/17 3Yrs_ | HP DL360 G8 CZJ2511HHR | higgs    |
 | scope    | AMD EPYC 7502    | 2x32/128| 2.5 / 96 | Ubuntu 18.04LTS | gcc7.5 gnu10.2/12.2 | openmpi-4 mpich3-3.3 | mkl 2020      | py36   | 6/20 3Yrs    | HP DL385G10 CZJ520082V | scope    |
 | ubu      | Xeon E5-2670v3   | 2x12/48 | 2.3 / 32 | Ubuntu 16.04LTS | gcc5.3/9.3 ifort15/16/17| mpich3-3.2    | mkl11.2| py37 conda    | _4/15 5Yrs_  | HP DL360 G9 CZ20230JW5 | ubu      |

#cores = # of Cores (**hardware** term that describes the number of independent central processing units)  
#THD  = # of Threads (**software** term for the basic ordered sequence of instructions that can be passed through or processed by a single CPU core)

***

# Builder matrix

## The reference builder

The current reference [Slave matrix](#slave-matrix) is "alps", with reference builder "alps_gnu_9.3_openmpi (LPR)".  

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

*  scope_gnu_12.2_mpich  (enable_memory_profiling=yes, detect memory leak)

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
 | scope    | 3               | scope_gnu_10.2_paral       | ref for tparal | gnu-10.2              | mpich-3.2     | OpenBLAS                 | PW          | mpirun -np 2 if max_nprocs allows it (dynamically)   enable-netcdf-default GW_SP |
 | :::      | :::             | scope_gnu_7.5_dep          | yes            | gnu-7.5               | mpich-3.2     | OpenBLAS                 | PW          | check dependency enable-netcdf-default                                           |
 | :::     | :::               | scope_gnu_12.2_mpich         | yes            | gnu-12.2               | mpich-4.0.3     | OpenBLAS                   | APW         | enable_memory_profiling                                                            |
 | :::      | :::             | scope_gnu_10.2_s64         | no             | gnu-10.2              | mpich-3.2     | OpenBLAS                 | PW          | tutoparal with np=64                                                               |
 | ubu      | 3               | ubu_gnu_9.2_openmpi        | yes            | gnu-9.2.0             | openmpi-4.0.2 | mkl 11.2                 | APW         | check=all -fno-frontend-optimize                                                 |
 | :::      | :::             | ubu_intel_16.0_mpich       | yes            | intel-16.0            | mpich-3.2     | mkl 11.3                 | ABPW        |                                                                                    |
 | :::      | :::             | ubu_intel_16.0_openmp      | yes            | intel-16.0            |               | mkl 11.3                 | A           | OpenMP / dfti                                                                      |

* Caption for external fallbacks : A= AtomPAW, B= BigDFT, P= PSML+XMLF90, W= Wannier90  
* Mandatory fallbacks : linalg, netCDF-C/netCDF-Fortran with HDF5 support and libXC


***

# Particulars of the use of buildbot for ABINIT

## Triggering the execution of the automatic tests

Although the ETSF test farm might be accessed independently of buildbot, the usual mode of interaction with the test farm is through the buildbot system.
In the following, we suppose that you are a well-identified developer of ABINIT, hence, you have your own git branches.

There are two ways to trigger the tests on the test farm:

  * a merge request of your branch to trunk/develop will trigger the launch of automatic tests on the "merge" group slaves ;
  * a general "on-demand" Web page on bbportal. You can contact Xavier if you think you are sufficiently expert to use it, provided (of course) you need it for your development.

You will receive by mail the results of the execution of the tests, concerning each nightly slave, one for each slave.  
Congratulation if your compilation succeeded, all the tests succeeded, etc ! 

## How to handle failures ?

Let's now analyze what to do in case of failure. The mail from buildbot is rather self-explanatory, and one is quickly lead, through hyperlinks ("further details") to a list of the steps that were executed by buildbot, the failing one being indicated in red. 

If it is step "10 make_core", you have to click on the "10.2 make" or "10.3 stderr" hyperlink, and you will see the usual log/err file produced by the compiler. In case you would like to have direct access on the machine, this is possible, see below.

If it is step "12 testsuite", you have to click on the "12.4 summary" hyperlink, to identify whether tests "passed" or "failed", and to identify the test directories where such things happened. Remember : on the reference machine "abiref", all tests must "succeed", while on the other machines, no one test can "fail", but a "pass" is OK. More execution information is found in the "12.2 xreport" hyperlink.

In order to correct the test in the other series, use "12.5 All Results" hyperlink to identify precisely the tests that must be corrected.

The links "12.1 stdio" and "12.3 testsbot" are not very often used in the debugging process by standard users, but more by the maintainers.

    12.1 stdio     = the stdout of buildbot (Usually NOT useful for debugging)
    12.2 xreport   = detailed output of execution
    12.3 testbot   = output of the configuration use to drive // tests (Usually NOT useful for debugging)
    12.4 summary   = a short table, summarizing the status (succeeded, passed, failed) of the tests, per directory
    12.5 All Results = all results grouped by number of "cpu" (np= 1,2,4,10,...).

In order to correct the test in the "22. abirules" or "23. buildsys" series executed with abiref_gnu_5.3_debug, the "diff" hyperlink will likely be the most useful for you to correct your source code. Perhaps you will need also to complete the information from  "22.4 log" by a look to the "20.2 make" hyperlink.  
Do not hesitate to contact Xavier Gonze to find some reasonably elegant way to get rid of the "unused variable" or "unused arguments" problems in delicate cases.


##  Accessing directly some slave.

If you have git branches, you are entitled to have interactive access to each of the slaves. Moreover, you can login as "buildbot" user, and place yourself as if you were the one who just made the run reported in the mail that you received. Hence, you are directly placed in an environment ready to debug.
 

 1.   Login on a gateway (well, the first time, contact Jean-Michel Beuken, to allow your machine to connect to the private network - the following instruction assumes your public key is **~/.ssh/id_rsa_abinit** ) :  
create a new section in **~/.ssh/config** :  

>     Host abifarm
>         Hostname hall.abinit.org
>         Port XXXX
>         User USERNAME
>         IdentityFile ~/.ssh/id_rsa_abinit

and use 

>     ssh abifarm


 2.   To take the hand over buildbot, execute :
  
>     sudo su - buildbot  

 3.  Now, you need to access other machines of the testfarm, use the supplementary step

>      ssh `<name_of_the_machine>`

   where `<name_of_the_machine>` might be alps, ubu, scope, etc. e.g. **ssh alps**  
The first part of the name of the bot is the name_of_the_machine.

 4.   **cd ABINIT**
 5.   **cd**  to the directory for the particular builder that you want to debug (the machine might support more than one builder) ( ex: cd alps_gnu_9.3_openmpi )
 6.   **cd**  to the directory for the particular branch that you want to debug (the one bearing your name)  ( ex : cd trunk_develop )
 7.   Use the command **module load NAME_OF_BUILDER** to select the compiler that you want to use (type "module avail" to see the list of options)  
Try to solve your problem... !  You can modify the files, recompile, etc ...  
 8.   The slave can handle usual git commands. So you might make modifications, commit and push to your branch. Of course, after commit and push, it is also advised to test your modifications on your own machine, before using again the test farm, although this is no mandatory.

***

# Code Coverage

## Motivations

In computer science, code coverage is a measure used to describe the degree to which the source code of a program is tested by a particular test suite. A program with high code coverage has been more thoroughly tested and has a lower chance of containing software bugs than a program with low code coverage. Many different metrics can be used to calculate code coverage; some of the most basic are the percent of program subroutines and the percent of program statements called during execution of the test suite [[Code coverage](https://en.wikipedia.org/wiki/Code_coverage)].

We aim that the test suite covers all the functionalities of ABINIT.

## How does it work?


ABINIT is built with special options such that every function that is exercised (executed) in the program(s) is mapped back to the function points in the source code.

A .gcno file is generated when the source file is compiled with the GCC *-ftest-coverage* option. It contains information to reconstruct the basic block graphs and assign source line numbers to blocks [[gcov](http://gcc.gnu.org/onlinedocs/gcc-4.2.4/gcc/index.html#toc_Gcov)].

A .gcda file is generated when a program containing object files built with the GCC *-fprofile-arcs* option is executed. A separate .gcda file is created for each object file compiled with this option. It contains arc transition counts, and some summary information [[gcov](https://gcc.gnu.org/onlinedocs/gcc-4.2.4/gcc/index.html#toc_Gcov)].

We use lcov to analyze the .gcda files for generating a html report [[lcov](https://ltp.sourceforge.net/coverage/lcov.php)].

## How to trigger a coverage report?

There is one slave dedicated to "on-demand" execution of branches by the developers, that produces a code coverage report, at present, higgs_gnu_7.5_cov. It can be launched by the general "[on-demand](https://bbportal.abinit.org)" interface (see [Use of buildbot for ABINIT](#particulars-of-the-use-of-buildbot-for-abinit), contact Jean-Michel or Xavier if you do not yet have access to it).  
Code coverage reports from recent runs of the tests are available [here](https://coverage.abinit.org/).   
If you see parts of the code which are not well tested, please contribute to improving coverage by writing new tests!  


***

# Additional notes

Sometimes, during transition periods, the file **config/specs/testfarm.conf** is automatically replaced by the file with the same name, present on the gitlab machine, with path

**/home/buildbot/WorkSpace/abinit/Buildmaster/buildbot_slave/testfarm.conf**

When this is the case, there is a buildbot step entitled “downloading to…”
