Installation of PCE Dependencies on Brie
========================================

* Python 2.7.5
    1. `$ sudo apt-get install libsqlite3-dev libbz2-dev libdb4.7-dev libgdbm-dev
      libssl-dev`
    2. `$ module load intelcc/11.1.080`
    3. `$ wget http://python.org/ftp/python/2.7.5/Python-2.7.5.tar.xz`
    4. `$ tar -xf Python-2.7.5.tar.xz`
    5. `$ cd Python-2.7.5`
    6. `$ CC=$(which icc) CXX=$(which icc) nice ./configure
       --prefix=${BCCD_SW}/python/2.7.2/${ARCHPATH} --enable-shared
       --enable-unicode=ucs4 --without-gcc && nice make -j3`
    7. `$ sudo nice make install`
    8. `$ sudo echo '/bccd/software/python/2.7.5/Linux/BCCD/x86_64/lib/' > etc/ld.so.conf.d/python-2.7.5`
    9. `$ sudo ldconfig`
   10. Add the following to the end of ~/.bashrc:
       `PATH=/bccd/software/python/2.7.5/Linux/BCCD/x86_64/bin:$PATH`
       `LD_LIBRARY_PATH=/bccd/software/python/2.7.5/Linux/BCCD/x86_64/lib:$LD_LIBRARY_PATH`

* Virtualenv
    1. `$ sudo easy_install pip`
    2. `$ sudo pip -v install --upgrade distribute==0.7.3`
    3. `$ sudo pip -v install --upgrade virtualenv==1.9.1`
