Start with the general doc [using the CPE container.](https://www2.cisl.ucar.edu/resources/computational-systems/using-cpe-container-ncar-systems) 
These notes are relative to the latest cesm2.3 development code. 
Notes
  * I am using cime branch perlmutter_port in repo https://github.com/jedwards4b/cime
  * For the cray compiler parallelio must be updated to the latest master in the repo - changes are in the repo but a new tag has not yet been made.
  * export PKG_CONFIG_PATH=/opt/cray/pe/mpich/8.1.6.55/ucx/cray/10.0/lib/pkgconfig/:$PKG_CONFIG_PATH