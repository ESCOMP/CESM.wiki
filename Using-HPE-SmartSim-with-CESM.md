Currently the CESM interface to SmartSim is on a branch and the SmartSim interface only works on casper.

1. git clone https://github.com/jedwards4b/cesm -b jedwards/smartsim cesm2_3.smartsim
1. cd cesm2_3.smartsim/cime/scripts
1. create the case 
1. cd casedir
1. ./xmlchange USE_SMARTSIM=TRUE
1. export REDIS_HOME=/glade/work/jedwards/sandboxes/SmartSim/SmartRedis

The call to initialize smartredis is in components/cmeps/driver/cime/esmApp.F90 and the client variable is sr_client 
the client is available in any component by adding the line
`use esm_utils_mod, only: sr_client`

Coming soon - how to submit a job and attach to the SmartSim database. 

