***

* ### Mavros node crashes with segmentation fault

We don't know exactly which version of Mavros causes this and why, but updating to 0.28.0 fix the issue.

***

* ### Protobuf version compile error
`#error regenerate this file with a newer version of protoc`

This error comes from having a protobuf version higher than 2.6.1, which was used to compile gazebo 7.0.0 messages. If `protoc --version` gives you 3.x.x, you need to install version 2.6.1:

```
wget https://github.com/google/protobuf/releases/download/v2.6.1/protobuf-2.6.1.tar.gz
tar xzf protobuf-2.6.1.tar.gz
cd protobuf-2.6.1
sudo apt-get update
sudo apt-get install build-essential
sudo ./configure
sudo make
sudo make check
sudo make install
sudo ldconfig
protoc --version
```

Credits for [https://gist.github.com/samklr/0b8a0620f82005e7f556](https://gist.github.com/samklr/0b8a0620f82005e7f556).

***
