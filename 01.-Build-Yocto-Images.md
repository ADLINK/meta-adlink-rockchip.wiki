This section explains the steps required to setup Yocto build environment and build images.


#### 

#### 1.  Recommended Hardware

To setup the build environment for Yocto image creation, a Linux host with the following configuration is recommended. A host machine with adequate processing power and disk space is ideal as the packages can run several GBs in size and the build can take a lot of time.

- Intel Core-i7 processor (>= 4 cores)
- 8 GB RAM
- 1 TB disk space
- High speed network connectivity
- OS: Ubuntu 16.04 LTS



#### 2.  Setup Environment

Please issue the following commands for installing the required software package to build Yocto BSP on your host PC.

```
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat 
$ sudo apt-get install libsdl1.2-dev xterm 
$ sudo apt-get install make xsltproc docbook-utils fop dblatex xmlto
$ sudo apt-get install autoconf automake libtool libglib2.0-dev nfs-common xutils-dev
```

**Note**: 

- Please do NOT use “root” to build BSP. It will cause unpredictable error.
- Please do NOT name your folder by “Blank” in your build path.



#### 3.  How to Build

##### 3.1 Fetch the source from various git locations and checkout the specific commit as below:

| **Layer**            | **Git Branch** | **Git Commit Id**                        |
| -------------------- | -------------- | ---------------------------------------- |
| Poky                 | thud           | 8cd3ee6e1a50ad9f40466bcadb236c619c42ef19 |
| meta-rockchip        | yocto-next     | 5b8997a5992204cb773a55dca9406c0f95a4d061 |
| meta-openembedded    | thud           | 446bd615fd7cb9bc7a159fe5c2019ed08d1a7a93 |
| meta-adlink-rockchip | thud           | 03fedaaca4131d1ac89cac1eed62c5ba93282e06 |

&nbsp;&nbsp;**Note**: 

Please check the correct branch for each layers and enter the variable ${BRANCH}
For example: 


   ```
$ git clone git://git.yoctoproject.org/poky.git -b thud
   ```



* poky layer:

```
$ git clone git://git.yoctoproject.org/poky.git -b ${BRANCH}
```

* meta-openmbedded layer:

```
$ git clone git://git.openembedded.org/meta-openembedded.git -b ${BRANCH}
```

* meta-rockchip layer:

```
$ git clone https://github.com/rockchip-linux/meta-rockchip.git -b ${BRANCH}
```

* ADLINK layer:

```
$ git clone https://github.com/adlink/meta-adlink-rockchip.git -b ${BRANCH}
```

#### 3.2 Configure

* Set up the build environment variables and build directory
```
$ TEMPLATECONF=$PWD/meta-adlink-rockchip/conf/adlink-conf/
$ source poky/oe-init-build-env
```

 

#### 3.3  Start to build the image

| Image Type                         | command                   |
| ---------------------------------- | ------------------------- |
| minimal image with basic functions | $ bitbake core-image-mini |
| xfce desktop image                 | $ bitbake core-image-xfce |



#####   3.4  Images Location

After finished, images will be located at `{BSP_FOLDER}/build/tmp/deploy/image/${machine}/`


#####   3.5  Next action to deploy the storage

* <a href="https://github.com/ADLINK/meta-adlink-rockchip/wiki/02.-How-to-flash-Image-into-SD-Card">how to Flash Image to SD Card</a>







