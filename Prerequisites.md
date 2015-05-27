### Prerequisites setup

Upon first build in a repository, make would try to setup prerequisites, necessary for further development and precommit testing:
- stm32f3 and stm32f4 libraries
- nuttx's headers
- cppcheck 1.66
- vera++ 1.2.1

However, there are some dependencies, that are not installed
automatically, and need to be installed manually:
- gcc / g++ (recommended \>= 4.8.2)
  - native
  - arm-none-eabi

   ```
   sudo apt-get install gcc-arm-none-eabi
   ```

- cmake \>= 2.8.12.2
- make \>= 3.81
- bash \>= 4.3.11
- cppcheck requires `libpcre`

   ```
   sudo apt-get install cmake libpcre3 libpcre3-dev
   ```

- vera++ requires `tcl`, `tk` and `boost`

   ```
   sudo apt-get install tcl8.6 tcl8.6-dev tk8.6-dev
   sudo apt-get install libboost-all-dev
   ```

Several shell utilities:
- find
- bc
- awk
- sed
- sha256sum
- wget
