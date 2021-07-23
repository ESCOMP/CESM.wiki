Currently the CESM interface to [SmartSim](https://github.com/CrayLabs/SmartSim) is on a branch and the SmartSim interface only works on casper.

First you need to install the SmartSim tool, you should only need to do this once, from a casper login:
1. module purge
1. module load python/3.7.9 gnu/9.1.0 ncarenv ncarcompilers cmake
1. ncar_pylib -c  20201220 /glade/work/$USER/casper_npl_clone
1. ncar_pylib casper_npl_clone
1. pip install --no-cache-dir smartsim
1. smart --device cpu (this step requires gnu make >- 4.0, my build is in /glade/work/jedwards/make-4.3/bin)

Then you need the SmartRedis library
1. pip install --no-cache-dir smartredis
1. git clone git@github.com:jedwards4b/SmartRedis.git SmartRedis
1. pip install --no-cache-dir cmake
1. cd SmartRedis
1. make lib LIBRARY_PATH=`pwd`/install/lib
1. export REDIS_HOME=`pwd`

After you have completed the above steps once you just need to repeat step 4 each time you login.

1. git clone https://github.com/jedwards4b/cesm -b jedwards/smartsim cesm2_3.smartsim
1. cd cesm2_3.smartsim/cime/scripts
1. create the case  **you must specify the nuopc interface with --driver=nuopc **
1. cd casedir
1. ./xmlchange USE_SMARTSIM=TRUE

The call to initialize smartredis is in components/cmeps/driver/cime/esmApp.F90 and the client variable is sr_client 
the client is available in any component by adding the line
`use esm_utils_mod, only: sr_client`

Once you have completed the build step and you are ready to submit a job:

1. export CESM_ROOT=/path/to/src/cesm2_3.smartsim
1. $CESM_ROOT/cime/tools/smartsim/launch.py (--help for options)
1. This will start the database and your case or cases.

Tests using the cime testing infrastructure are available on casper with the intel and gnu compilers.  For example:

1. export CESM_ROOT=/path/to/src/cesm2_3.smartsim
1. cd $CESM_ROOT/cime/scripts
1. ./create_test SMS_Vnuopc.f19_g17.X.casper_intel.drv-smartsim

This tests a simple put get interaction with the database from the xatm component.  
Further information on cime testing can be found [here](https://esmci.github.io/cime/versions/master/html/users_guide/testing.html). 