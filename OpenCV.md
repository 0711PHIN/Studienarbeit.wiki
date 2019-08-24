
* $ sudo fallocate -l 1G /swapfile
* $ sudo chmod 600 /swapfile
* $ sudo mkswap /swapfile
* $ sudo swapon /swapfile

* $ sudo apt-get update
* $ sudo apt-get upgrade

* $ sudo apt-get install build-essential cmake unzip pkg-config
* $ sudo apt-get install libjpeg-dev libpng-dev libtiff-dev
* $ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
* $ sudo apt-get install libxvidcore-dev libx264-dev
* $ sudo apt-get install libgtk-3-dev
* $ sudo apt-get install libatlas-base-dev gfortran
* $ sudo apt-get install python3-dev


* $ fdisk -l
* $ sudo mount /dev/sdc1 /mnt

* $ cd /mnt
* $ wget -O opencv.zip https://github.com/opencv/opencv/archive/4.0.0.zip
* $ wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.0.0.zip
* $ unzip opencv.zip
* $ unzip opencv_contrib.zip
* $ mv opencv-4.0.0 opencv
* $ mv opencv_contrib-4.0.0 opencv_contrib