The following instructions are for building distribution packages from EMANE source. The emane git repository *master* branch always contains the latest EMANE release.  Older versions are available as tags. Use the *develop* branch for access to the latest non-stable source.

See the [[Install]] page for information on installing EMANE from pre-built packages.

## <a name='Contents'></a>Contents
* [General Build Instructions](#General Build Instructions)
* [RHEL/CentOS 6.5](#RHELCentOS 6.5)
* [RHEL/CentOS 7](#RHELCentOS 7)
* [Fedora 20](#Fedora 20)
* [Ubuntu 12.04 LTS](#Ubuntu 12.04 LTS)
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
# ./configure --prefix=/usr && make install
# cd src/emanesh
# make
# python setup.py install
```

  If you encounter autotools version related issues, run *autoreconf* prior to *./configure*:

  ```
 # autoreconf && ./configure --prefix=/usr && make install
```

## <a name='RHELCentOS 6.5'></a>RHEL/CentOS 6.5

1. Create a devtools-2 repo (required for C++11 support). Place the following lines in */etc/yum.repos.d/devtools-2.repo*:

  ```
[testing-devtools-2-$releasever]
name=testing devtools-2 for CentOS $releasever
baseurl=http://people.centos.org/tru/devtools-2/6/$basearch/RPMS
gpgcheck=0
```

2. Install EMANE build dependencies:
 
  ```
# sudo yum install devtoolset-2.0-gcc-c++ devtoolset-2-binutils gcc-c++ autoconf automake \
libtool libxml2-devel libpcap-devel pcre-devel libuuid-devel python-lxml rpm-build \
python-devel python-setuptools
```

3. Install ACE:
  ```
# ACE_VERSION=6.2.7-47; sudo yum install \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/CentOS_CentOS-6/$(arch)/ace-$ACE_VERSION.el6.$(arch).rpm \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/CentOS_CentOS-6/$(arch)/ace-devel-$ACE_VERSION.el6.$(arch).rpm \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/CentOS_CentOS-6/$(arch)/mpc-$ACE_VERSION.el6.$(arch).rpm
```

  Note: Due to the way [ORBZone](http://orbzone.org) publishes pre-built packages you will only be able to retrieve the latest version of ACE. Modify *ACE_VERSION* in the above command accordingly.

4. Build RPMs for protobuf 2.5.0 ([EPEL](https://fedoraproject.org/wiki/EPEL) version is too old):
  
  ```
# cd /tmp
# wget https://dl.fedoraproject.org/pub/fedora/linux/development/rawhide/source/SRPMS/p/protobuf-2.5.0-7.fc21.src.rpm
# wget http://adjacentlink.com/downloads/emane/protobuf-2.5.0-7-spec_optional_emacs.patch
# rpm -i protobuf-2.5.0-7.fc21.src.rpm
# pushd ~/rpmbuild/SPECS && patch -p 0 < /tmp/protobuf-2.5.0-7-spec_optional_emacs.patch
# rpmbuild -ba  protobuf.spec --without java
# sudo yum install ../RPMS/$(arch)/protobuf{,-compiler,-devel,-python}-2.5.0-7.el6.$(arch).rpm
# popd
```

5. Clone the EMANE repo:

   ```
# git clone https://github.com/adjacentlink/emane.git
```

6. Build RPMs:

  ```
# cd emane
# autoreconf
# . /opt/rh/devtoolset-2/enable
# ./configure && make rpm
```

7. Install RPMs:

  ```
# cd .rpmbuild
# sudo yum install RPMS/x86_64/*.rpm RPMS/noarch/*.rpm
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

4. Build RPMs for protobuf 2.5.0:
  
  ```
# cd /tmp
# wget https://dl.fedoraproject.org/pub/epel/7/SRPMS/p/protobuf-2.5.0-7.el7.src.rpm
# wget http://adjacentlink.com/downloads/emane/protobuf-2.5.0-7-spec_optional_emacs.patch
# rpm -i protobuf-2.5.0-7.el7.src.rpm
# pushd ~/rpmbuild/SPECS && patch -p 0 < /tmp/protobuf-2.5.0-7-spec_optional_emacs.patch
# rpmbuild -ba  protobuf.spec --without java
# sudo yum install ../RPMS/$(arch)/protobuf{,-compiler,-devel,-python}-2.5.0-7.el7.centos.$(arch).rpm
# popd
```

5. Clone the EMANE repo:

   ```
# git clone https://github.com/adjacentlink/emane.git
```

6. Build RPMs:

  ```
# cd emane
# autoreconf
# ./configure && make rpm
```

7. Install RPMs:

  ```
# cd .rpmbuild
# sudo yum install RPMS/x86_64/*.rpm RPMS/noarch/*.rpm
```

## <a name='Fedora 20'></a>Fedora 20

1. Install EMANE build dependencies:
 
  ```
# sudo yum install gcc-c++ autoconf automake libtool libxml2-devel protobuf-devel \
protobuf-python libpcap-devel pcre-devel libuuid-devel python-lxml rpm-build \
python-setuptools
```

2. Install ACE:
  ```
# ACE_VERSION=6.2.7-47.1; sudo yum install \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/Fedora_20/$(arch)/ace-$ACE_VERSION.$(arch).rpm \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/Fedora_20/$(arch)/ace-devel-$ACE_VERSION.$(arch).rpm \
http://download.opensuse.org/repositories/devel:/libraries:/ACE:/micro/Fedora_20/$(arch)/mpc-$ACE_VERSION.$(arch).rpm
```

  Note: Due to the way [ORBZone](http://orbzone.org) publishes pre-built packages you will only be able to retrieve the latest version of ACE. Modify *ACE_VERSION* in the above command accordingly.

3. Clone the EMANE repo:

   ```
# git clone https://github.com/adjacentlink/emane.git
```

4. Build RPMs:

  ```
# cd emane
# ./configure && make rpm
```

5. Install RPMs:

  ```
# cd .rpmbuild
# sudo yum install RPMS/x86_64/*.rpm RPMS/noarch/*.rpm
```

## <a name='Ubuntu 12.04 LTS'></a>Ubuntu 12.04 LTS

1. Add the ppa:ubuntu-toolchain-r/test repository for gcc 4.9 (required for C++11 support):

  ```
# sudo add-apt-repository ppa:ubuntu-toolchain-r/test
# sudo apt-get update
```

2. Install EMANE build dependencies:
 
  ```
# sudo apt-get install gcc-4.9 g++-4.9 autoconf automake libtool libxml2-dev libprotobuf-dev \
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
# autoreconf
# export CXX=g++-4.9
# ./configure && make deb
```

5. Install debs:

  ```
# cd .debbuild
# sudo dpkg -i emane*.deb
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
# autoreconf -i
# ./configure && make deb
```

5. Install debs:

  ```
# cd .debbuild
# sudo dpkg -i emane*.deb
```