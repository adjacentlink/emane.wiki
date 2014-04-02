## <a name='Contents'></a>Contents
* [Bundles](#Bundles)
* [RHEL/CentOS 6.5 (x86_64)](#RHEL/CentOS 6.5 (x86_64))
* [Fedora 20 (x86_64)](#Fedora 20 (x86_64))
* [Fedora 19 (x86_64)](#Fedora 19 (x86_64))
* [Ubuntu 12.04 LTS (amd64)](#Ubuntu 12.04 LTS (amd64))
* [Ubuntu 12.04 LTS (i386)](#Ubuntu 12.04 LTS (i386))
* [Ubuntu 13.10 (amd64)](#Ubuntu 13.10 (amd64))

## <a name='Bundles'></a>Bundles

Pre-built packages for popular distributions are bundled together for convenience. 

| Distro        | Arch | Bundle                                        | sha1sum |
|---------------|------|-----------------------------------------------|---------|
|RHEL/CentOS 6.5|x86_64|[emane-0.9.1-release-1.el6_5.x86_64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.el6_5.x86_64.tar.gz)|94b26a4cf672b2f6103585662cd6b47125cca554|
|Fedora 19      |x86_64|[emane-0.9.1-release-1.f19.x86_64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.f19.x86_64.tar.gz) |54ec2cc0851fde5611e244ad945229e82421b90f|
|Fedora 20      |x86_64|[emane-0.9.1-release-1.f20.x86_64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.f20.x86_64.tar.gz)  |fe331b37721020d9f47406d440b46c47fe153997|
|Ubuntu 12.04   |amd64 |[emane-0.9.1-release-1.ubuntu-12_04.amd64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.ubuntu-12_04.amd64.tar.gz) |af7eefe5aa8ac6aec9a526310aabbc841a1af07c|
|Ubuntu 12.04   |i386 |[emane-0.9.1-release-1.ubuntu-12_04.i386.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.ubuntu-12_04.i386.tar.gz) |2f9f35e0a2255ca09240c4bf4afcc5dd01b6484a|
|Ubuntu 13.10   |amd64 |[emane-0.9.1-release-1.ubuntu-13_10.amd64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.ubuntu-13_10.amd64.tar.gz) |2146e018fbe58b28a779471f920665c7943a2071|

## <a name='RHEL/CentOS 6.5 (x86_64)'></a>RHEL/CentOS 6.5 (x86_64)

1. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.el6_5.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.1-release-1.el6_5.x86_64.tar.gz
# cd emane-0.9.1-release-1/rpms/EL6_5/x86_64
# yum install python-lxml *.rpm
```

## <a name='Fedora 20 (x86_64)'></a>Fedora 20 (x86_64)

1. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.f20.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.1-release-1.f20.x86_64.tar.gz 
# cd emane-0.9.1-release-1/rpms/F20/x86_64
# yum install python-lxml *.rpm
```

## <a name='Fedora 19 (x86_64)'></a>Fedora 19 (x86_64)

1. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.f19.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.1-release-1.f19.x86_64.tar.gz 
# cd emane-0.9.1-release-1/rpms/F19/x86_64
# yum install python-lxml *.rpm
```


## <a name='Ubuntu 12.04 LTS (amd64)'></a>Ubuntu 12.04 LTS (amd64)

1. Install the required EMANE dependencies:
  ```
# sudo apt-get install libxml2 libprotobuf7 python-protobuf libpcap0.8 libpcre3 \
libuuid1 libace-6.0.1 python-lxml libxml-simple-perl libxml-libxml-perl \
python-setuptools
```

2. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.ubuntu-12_04.amd64.tar.gz
```

3. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.1-release-1.ubuntu-12_04.amd64.tar.gz 
# cd emane-0.9.1-release-1/debs/ubuntu-12_04/amd64
# dpkg -i emane*.deb
```

## <a name='Ubuntu 12.04 LTS (i386)'></a>Ubuntu 12.04 LTS (i386)

1. Install the required EMANE dependencies:
  ```
# sudo apt-get install libxml2 libprotobuf7 python-protobuf libpcap0.8 libpcre3 \
libuuid1 libace-6.0.1 python-lxml libxml-simple-perl libxml-libxml-perl \
python-setuptools
```

2. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.ubuntu-12_04.i386.tar.gz
```

3. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.1-release-1.ubuntu-12_04.i386.tar.gz 
# cd emane-0.9.1-release-1/debs/ubuntu-12_04/i386
# dpkg -i emane*.deb
```

## <a name='Ubuntu 13.10 (amd64)'></a>Ubuntu 13.10 (amd64)

1. Install the required EMANE dependencies:
  ```
# sudo apt-get install libxml2 libprotobuf7 python-protobuf libpcap0.8 libpcre3 \
libuuid1 libace-6.0.3 python-lxml libxml-simple-perl libxml-libxml-perl \
python-setuptools
```

2. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.ubuntu-13_10.amd64.tar.gz
```

3. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.1-release-1.ubuntu-13_10.amd64.tar.gz 
# cd emane-0.9.1-release-1/debs/ubuntu-13_10/amd64
# dpkg -i emane*.deb
```