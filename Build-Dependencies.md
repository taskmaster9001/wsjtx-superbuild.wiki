## Packages to install in Ubuntu/ Raspbian

```
sudo apt install gfortran cmake g++ git libboost-all-dev \
                 libfftw3-dev libhamlib-dev \
                 qt5-default libqt5serialport5-dev \
                 libqt5multimedia5-plugins qtmultimedia5-dev qttools5-dev \
                 asciidoctor asciidoc
```

## Loader couldn't find udev when linking to wsjtx binary target; worked around using a symlink to pre-existing libudev.so.1

### 64 bit OS
```
sudo ln -s /usr/lib/aarch64-linux-gnu/libudev.so.1 \
           /usr/lib/aarch64-linux-gnu/libudev.so
```
### 32 bit OS
```
sudo ln -s /usr/lib/arm-linux-gnueabihf/libudev.so.1 \
           /usr/lib/arm-linux-gnueabihf/libudev.so
```
