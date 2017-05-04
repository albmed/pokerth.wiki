This is a very long and complicated process.  
It could easily take over 2-3 hours, if everything goes well.  
Take your time! 

## Requirements
* QT 5 for android: (https://www.qt.io/download-open-source/#section-2)
* Android NDK toolset (https://developer.android.com/ndk/downloads/index.html)
* JDK v7+ 
* ant 1.8+

## CMOSS 
CMOSS is a set of libraries built for android. 

To get CMOSS and build them: 

```
$ git clone https://github.com/doitux/cmoss.git
$ cd cmoss/build-droid/
$ ./build-all.sh [NDK_DIRECTORY] ## (eg: ./build-all.sh ~/android/android-ndk-r13b) 
```

Remarks:  
* This process could lauch some errors. It's possible one has to manually modify some variables in build-all.sh. Good luck ;) 
* If don't have wine installed (https://www.winehq.org/) there is two options:
    * Install it ;) 
    * Some steps... 
        * Check your protoc version ($ protoc --version) 
        * Edit build-all.sh and replace [export PROTOBUF_VERSION="2.4.1"] for [export PROTOBUF_VERSION="<protoc version>"] 
        * Edit build-protobuf.sh and replace [--with-protoc=\`wine ${TOPDIR}/protoc-2.4.1.exe\`] for [--with-protoc=/usr/bin/protoc] in ./configure command 
        * Edit pokerth-protocol.pro and remove "wine" from android entry 
    * Depending on your device, might be usefull to edit build-all.sh and replace: 
        * [export ARM_TARGET="armv5"] for [export ARM_TARGET="armv7"]
        * [export ANDROID_API_LEVEL="9"] for [export ANDROID_API_LEVEL="<NDK_VERSION>"], where <NDK_VERSION> is your ANDROID NDK version. 

## Get code 
