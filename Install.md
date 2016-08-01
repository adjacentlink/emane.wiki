The following instructions are for installing EMANE from pre-built distribution packages.

See the [[Build]] page for information on building EMANE from source.

## <a name='Contents'></a>Contents
* [Bundles](#Bundles)
* [RHEL/CentOS 6 (x86_64)](#RHEL/CentOS 6 (x86_64))
* [RHEL/CentOS 7 (x86_64)](#RHEL/CentOS 7 (x86_64))
* [Fedora 23 (x86_64)](#Fedora 23 (x86_64))
* [Fedora 24 (x86_64)](#Fedora 24 (x86_64))
* [Ubuntu 14.04 LTS (amd64)](#Ubuntu 14.04 LTS (amd64))
* [Ubuntu 16.04 LTS (amd64)](#Ubuntu 16.04 LTS (amd64))
* [Package Signature](#Package Signature)

## <a name='Bundles'></a>Bundles

Pre-built packages for popular distributions are bundled together for convenience. [[Package Signature](#Package Signature)]

| Distro        | Arch | Bundle                                        | sha1sum |
|---------------|------|-----------------------------------------------|---------|
|RHEL/CentOS 6|x86_64|[emane-1.0.1-release-1.el6.x86_64.tar.gz](https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.el6.x86_64.tar.gz)|b9a83935069c8d82987edb61abf9868da32f8b4a|
|RHEL/CentOS 7|x86_64|[emane-1.0.1-release-1.el7.x86_64.tar.gz](https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.el7.x86_64.tar.gz)|e07bcf1fd70c1d3eb7cc466368c135d3d7ca48a2|
|Fedora 23      |x86_64|[emane-1.0.1-release-1.f23.x86_64.tar.gz](https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.f23.x86_64.tar.gz)|b1e59105be491dc919af04e9e0756ac64bd02b98|
|Fedora 24      |x86_64|[emane-1.0.1-release-1.f24.x86_64.tar.gz](https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.f24.x86_64.tar.gz)|67e7f7175ac21e78d2e79d908a3803856f4892b9|
|Ubuntu 14.04   |amd64 |[emane-1.0.1-release-1.ubuntu-14_04.amd64.tar.gz](https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.ubuntu-14_04.amd64.tar.gz)|8cf5586f117d3d225d928f694688c34de1103877|
|Ubuntu 16.04   |amd64 |[emane-1.0.1-release-1.ubuntu-16_04.amd64.tar.gz](https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.ubuntu-16_04.amd64.tar.gz)|26189db45377fb52100d02658388c084c8a2b0e7|

## <a name='RHEL/CentOS 6 (x86_64)'></a>RHEL/CentOS 6 (x86_64)

1. Get the latest EMANE bundle:

 ```
# wget https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.el6.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-1.0.1-release-1.el6.x86_64.tar.gz
# cd emane-1.0.1-release-1/rpms/el6/x86_64
# yum install epel-release
# yum install $(ls | egrep -v '(src|debuginfo|devel)')
```

## <a name='RHEL/CentOS 7 (x86_64)'></a>RHEL/CentOS 7 (x86_64)

1. Get the latest EMANE bundle:

 ```
# wget https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.el7.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-1.0.1-release-1.el7.x86_64.tar.gz
# cd emane-1.0.1-release-1/rpms/el7/x86_64
# yum install epel-release
# yum install $(ls | egrep -v '(src|debuginfo|devel)')
```

## <a name='Fedora 23 (x86_64)'></a>Fedora 23 (x86_64)

1. Get the latest EMANE bundle:

 ```
# wget https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.f23.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-1.0.1-release-1.f23.x86_64.tar.gz 
# cd emane-1.0.1-release-1/rpms/f23/x86_64
# dnf install $(ls | egrep -v '(src|debuginfo|devel)')
```

## <a name='Fedora 24 (x86_64)'></a>Fedora 24 (x86_64)

1. Get the latest EMANE bundle:

 ```
# wget https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.f24.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-1.0.1-release-1.f24.x86_64.tar.gz 
# cd emane-1.0.1-release-1/rpms/f24/x86_64
# dnf install $(ls | egrep -v '(src|debuginfo|devel)')
```

## <a name='Ubuntu 14.04 LTS (amd64)'></a>Ubuntu 14.04 LTS (amd64)

1. Get the last EMANE bundle:

 ```
# wget https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.ubuntu-14_04.amd64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-1.0.1-release-1.ubuntu-14_04.amd64.tar.gz 
# cd emane-1.0.1-release-1/debs/ubuntu-14_04/amd64
# dpkg -i $(ls | grep -v dev)
# apt-get install -f
```

## <a name='Ubuntu 16.04 LTS (amd64)'></a>Ubuntu 16.04 LTS (amd64)

1. Get the last EMANE bundle:

 ```
# wget https://adjacentlink.com/downloads/emane/emane-1.0.1-release-1.ubuntu-16_04.amd64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-1.0.1-release-1.ubuntu-16_04.amd64.tar.gz 
# cd emane-1.0.1-release-1/debs/ubuntu-16_04/amd64
# dpkg -i $(ls | grep -v dev)
# apt-get install -f
```


## <a name='Package Signature'>Package Signature

All packages built by Adjacent Link LLC are signed with the following [key](https://adjacentlink.com/downloads/emane/RPM-GPG-KEY-adjacentlink):

```
-----BEGIN PGP PUBLIC KEY BLOCK-----
Version: GnuPG v2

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
=tQn7
-----END PGP PUBLIC KEY BLOCK-----
```