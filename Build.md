The following instructions are for building distribution packages from EMANE source. The emane git repository *master* branch always contains the latest EMANE release.  Older versions are available as tags. Use the *develop* branch for access to the latest non-stable source.

See the [[Install]] page for information on installing EMANE from pre-built packages.

## Contents
* [General Build Instructions](#general-build-instructions)
* [RHEL/CentOS 6](#rhelcentos-6)
* [RHEL/CentOS 7](#rhelcentos-7)
* [Fedora 23/24](#fedora-2324)
* [Ubuntu 14.04/16.04 LTS](#ubuntu-14041604-lts)

## General Build Instructions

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

2. Clone the EMANE repo:

    ```
    # git clone https://github.com/adjacentlink/emane.git
    ```

3. Build and install EMANE:

    ```
    # cd emane
    # ./autogen.sh && ./configure --prefix=/usr && make install
    ```

## RHEL/CentOS 6

1. Create a devtools-2 repo (required for C++11 support). Place the following lines in */etc/yum.repos.d/devtools-2.repo*:

    ```
    [testing-devtools-2-$releasever]
    name=testing devtools-2 for CentOS $releasever
    baseurl=http://people.centos.org/tru/devtools-2/6/$basearch/RPMS
    gpgcheck=0
    ```

2. Install EMANE build dependencies and tools:
 
    ```
    # sudo yum install devtoolset-2-gcc-c++ devtoolset-2-binutils gcc-c++  autoconf \
    automake git libtool libxml2-devel libpcap-devel pcre-devel libuuid-devel \
    python-devel python-lxml python-setuptools rpm-build make
    ```

3. Enable the [EPEL](https://fedoraproject.org/wiki/EPEL) package repository and install Google Protocol Buffer dependencies:
  
    ```
    # sudo yum install epel-release
    # sudo yum install protobuf protobuf-devel protobuf-compiler protobuf-python
    ```

4. Clone the EMANE repo:

     ```
     # git clone https://github.com/adjacentlink/emane.git
     ```

5. Build RPMs:

    ```
    # cd emane
    # . /opt/rh/devtoolset-2/enable
    # ./autogen.sh && ./configure && make rpm
    ```

6. Install RPMs:

    ```
    # cd .rpmbuild
    # sudo yum install $(ls RPMS/x86_64/*.rpm RPMS/noarch/*.rpm | grep -v debuginfo)
    ```

## RHEL/CentOS 7

1. Install EMANE build dependencies and tools:
 
    ```
    # sudo yum install autoconf automake git libtool libxml2-devel libpcap-devel \
    pcre-devel libuuid-devel python-devel python-lxml python-setuptools rpm-build \
    make gcc-c++ 
    ```

3. Enable the [EPEL](https://fedoraproject.org/wiki/EPEL) package repository and install Google Protocol Buffer dependencies:
  
    ```
    # sudo yum install epel-release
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
    # sudo yum install $(ls RPMS/x86_64/*.rpm RPMS/noarch/*.rpm | grep -v debuginfo)
    ```


## Fedora 23/24

1. Install EMANE build dependencies:
 
    ```
    # sudo dnf install gcc-c++ autoconf automake libtool libxml2-devel protobuf-devel \
    protobuf-python libpcap-devel pcre-devel libuuid-devel python-lxml rpm-build \
    python-setuptools git make
    ```

2. Clone the EMANE repo:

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
    # sudo dnf install $(ls RPMS/x86_64/*.rpm RPMS/noarch/*.rpm | grep -v debuginfo)
    ```


## Ubuntu 14.04/16.04 LTS

1. Install EMANE build dependencies:
 
    ```
    # sudo apt-get install gcc g++ autoconf automake libtool libxml2-dev libprotobuf-dev \
    python-protobuf libpcap-dev libpcre3-dev uuid-dev debhelper pkg-config python-lxml \
    python-setuptools protobuf-compiler git dh-python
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
    # sudo dpkg -i *.deb
    ```
