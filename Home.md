**#ESP-32 IDF Windows setup**
 
There are many things in web about setup. But most of the time we struggle to make it work. So I am presenting my best effort to showcase install process in Windows 10 environment.

     Install Msys2
         * Install the msys 
         * Update packages
     Environment setup





      rm -rf esp-adf/
  424  rm -rf esp-mdf/
  425  rm -rf esp-idf/
  426  git clone --recursive https://github.com/espressif/esp-idf.git
  427  git clone --recursive https://github.com/espressif/esp-idf.git
  428  cd esp-idf/
  429  ls
  430  cd examples/
  431  ls
  432  cd protocols/
  433  ls
  434  cd mqtt/
  435  ls
  436  cd ws
  437  ls
  438  make menuconfig
  439  cd main/
  440  ls
  441  cd ,
  442  cd ..
  443  cd ..
  444  ls
  445  cd ws
  446  ls
  447  make flash
  448  printenv IDF_PATH
  449  cd /etc/profile.d/
  450  ls
  451  vi export_idf_path.sh
  452  vim export_idf_path.sh
  453  vim export_idf_path.sh
  454  printenv IDF_PATH
  455  ls
  456  cd ..
  457  ls
  458  cd esp/
  459  ls
  460  cd esp-idf/
  461  ls
  462  printenv IDF_PATH
  463  cd examples/protocols/mqtt/ws
  464  make flash
  465  C:/msys32/mingw32/bin/python.exe -m pip install --user -r C:/msys32/home/esp/esp-idf/requirements.txt
  466  cd ..
  467  cd ..
  468  cd ..
  469  cd ..
  470  cd ..
  471  python -m pip install --user -r $IDF_PATH/requirements.txt
  472  cd esp-idf/examples/protocols/mqtt/ws
  473  make flash
  474  exit
  475  cd ..
  476  cd esp/
  477  ks
  478  ls
  479  cd esp-idf/
  480  ls
  481  python -m pip install --user -r $IDF_PATH/requirements.txt
  482  ls
  483  cd ..
  484  cd esp/esp-idf/
  485  python -m pip install --user -r $IDF_PATH/requirements.txt
  486  vim $IDF_PATH/requirements.txt
  487  python -m pip install --user -r $IDF_PATH/requirements.txt
  488  exit
  489  python
  490  exit
  491  pacman -Syu
  492  pacman -Su
  493   ls
  494  cd ..
  495  cd ..
  496  exit
  497  python
  498  exit
  499  python
  500  exit
  501  python
  502  python -m pip install --user -r $IDF_PATH/requirements.txt
  503  python3 -m pip install --user -r $IDF_PATH/requirements.txt
  504  python -m pip install --user -r $IDF_PATH/requirements.txt
  505  history
  506  pacman -S base-devel gcc vim cmake
  507  python -m pip install --user -r $IDF_PATH/requirements.txt
  508  pacman -S mingw-w64-i686-toolchain
  509  pacman -S mingw-w64-i686-toolchain
  510  python -m pip install --user -r $IDF_PATH/requirements.txt
  511  cd ..
  512  cd esp/esp-idf/examples/protocols/mqtt/
  513  cd ws
  514  make flash
  515  pacman -S mingw-w64-i686-python2-cryptography
  516  make flash
  517  vim $IDF_PATH/requirements.txt
  518  pacman -S cryptography
  519  python -m pip install cryptography
  520  make flash
  521  make menuconfig
  522  make flash monitor
  523  make flash monitor
  524  make menuconfig
  525  make flash monitor
  526  history
