The following instructions are for building distribution packages from EMANE source. The emane git repository *master* branch always contains the latest EMANE release.  Older versions are available as tags. Use the *develop* branch for access to the latest non-stable source.

See the [[Install]] page for information on installing EMANE from pre-built packages.

## <a name='Contents'></a>Contents
* [General Build Instructions](#General Build Instructions)
* [RHEL/CentOS 7](#RHELCentOS 7)
* [Fedora 23](#Fedora 23)
* [Ubuntu 14.04 LTS](#Ubuntu 14.04 LTS)

## <a name='General Build Instructions'></a>General Build Instructions

The general steps to build EMANE are the same across all distributions.

1. Install the required build dependencies. The following dependencies are available via your distribution package manager:

  1. libxml2
  2. libpcap
  3. pcre
  4. libuuid
  5. protobuf
  6. python-protobuf
  7. python-lxml

  Dependency package names vary slightly between distributions. Consult the below instructions for distribution specifics.

2. EMANE also uses [ACE](http://www.cs.wustl.edu/~schmidt/ACE.html). On Ubuntu systems ACE is available via *apt*. Fedora/RHEL/CentOS users can obtain ACE RPMs from [ORBZone](http://orbzone.org). Consult the below instructions for distribution specifics.

3. Clone the EMANE repo:

   ```
# git clone https://github.com/adjacentlink/emane.git
```

4. Build and install EMANE:

  ```
# cd emane
# ./autogen.sh && ./configure --prefix=/usr && make install
# cd src/emanesh
# make
# python setup.py install
```

## <a name='RHELCentOS 7'></a>RHEL/CentOS 7

1. Install EMANE build dependencies and tools:
 
  ```
# sudo yum install autoconf automake git libtool libxml2-devel libpcap-devel \
pcre-devel libuuid-devel python-devel python-lxml python-setuptools rpm-build wget
```

2. Install ACE:
  ```
# ACE_VERSION=6.3.3-55.1; sudo yum install \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/CentOS_7/$(arch)/ace-$ACE_VERSION.$(arch).rpm \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/CentOS_7/$(arch)/ace-devel-$ACE_VERSION.$(arch).rpm \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/CentOS_7/$(arch)/mpc-$ACE_VERSION.$(arch).rpm
```

  Note: Due to the way [ORBZone](http://orbzone.org) publishes pre-built packages you will only be able to retrieve the latest version of ACE. Modify *ACE_VERSION* in the above command accordingly.

3. Enable the [EPEL](https://fedoraproject.org/wiki/EPEL) package repository and install Google Protocol Buffer dependencies:
  
  ```
# sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
# sudo yum install protobuf protobuf-devel protobuf-compiler protobuf-python
```

4. Clone the EMANE repo:

   ```
# git clone https://github.com/adjacentlink/emane.git
```

5. Build RPMs:

  ```
# cd emane
# ./autogen.sh && ./configure && make rpm
```

6. Install RPMs:

  ```
# cd .rpmbuild
# sudo yum install RPMS/x86_64/*.rpm RPMS/noarch/*.rpm
```

## <a name='Fedora 23'></a>Fedora 23

1. Install EMANE build dependencies:
 
  ```
# sudo dnf install gcc-c++ autoconf automake libtool libxml2-devel protobuf-devel \
protobuf-python libpcap-devel pcre-devel libuuid-devel python-lxml rpm-build \
python-setuptools
```

2. Install ACE:
  ```
# ACE_VERSION=6.3.3-55.1; sudo dnf install \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/Fedora_23/$(arch)/ace-$ACE_VERSION.$(arch).rpm \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/Fedora_23/$(arch)/ace-devel-$ACE_VERSION.$(arch).rpm \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/Fedora_23/$(arch)/mpc-$ACE_VERSION.$(arch).rpm
```

  Note: Due to the way [ORBZone](http://orbzone.org) publishes pre-built packages you will only be able to retrieve the latest version of ACE. Modify *ACE_VERSION* in the above command accordingly.

3. Clone the EMANE repo:

   ```
# git clone https://github.com/adjacentlink/emane.git
```

4. Build RPMs:

  ```
# cd emane
# ./autogen.sh && ./configure && make rpm
```

5. Install RPMs:

  ```
# cd .rpmbuild
# sudo dnf install RPMS/x86_64/*.rpm RPMS/noarch/*.rpm
```


## <a name='Ubuntu 14.04 LTS'></a>Ubuntu 14.04 LTS

1. Install EMANE build dependencies:
 
  ```
# sudo apt-get install gcc g++ autoconf automake libtool libxml2-dev libprotobuf-dev \
python-protobuf libpcap-dev libpcre3-dev uuid-dev libace-dev python-stdeb debhelper \
pkg-config python-lxml python-setuptools protobuf-compiler
```

3. Clone the EMANE repo:

   ```
# git clone https://github.com/adjacentlink/emane.git
```

4. Build debs:

  ```
# cd emane
# ./autogen.sh && ./configure && make deb
```

5. Install debs:

  ```
# cd .debbuild
# sudo dpkg -i emane*.deb
```