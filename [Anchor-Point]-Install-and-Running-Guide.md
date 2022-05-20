# Anchor Point (AP)

Here we explain how to set up the anchor point for your experimental environment and what packages you need.

## Development Environment
* Raspberry Pi 4B
* Python 3

## Install Packages
* numpy
* scipy
* sympy
```bash
$ pip3 install sympy
```
* bluez
```bash
$ sudo apt-get update
$ sudo apt-get install bluetooth bluez libbluetooth-dev
$ sudo python3 -m pip install pybluez
```

## Setting Experimental Environment
* Server에서 설정한 `HOST`변수 값 확인
* `udp-client.py`의 `initSetting`함수에서 `serverHost`변수 값 설정