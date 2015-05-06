The following instructions are for installing EMANE from pre-built distribution packages.

See the [[Build]] page for information on building EMANE from source.

## <a name='Contents'></a>Contents
* [Bundles](#Bundles)
* [RHEL/CentOS 6.5 (x86_64)](#RHEL/CentOS 6.5 (x86_64))
* [Fedora 20 (x86_64)](#Fedora 20 (x86_64))
* [Fedora 21 (x86_64)](#Fedora 21 (x86_64))
* [Ubuntu 12.04 LTS (amd64)](#Ubuntu 12.04 LTS (amd64))
* [Ubuntu 14.04 LTS (amd64)](#Ubuntu 14.04 LTS (amd64))
* [Package Signature](#Package Signature)

## <a name='Bundles'></a>Bundles

Pre-built packages for popular distributions are bundled together for convenience. [[Package Signature](#Package Signature)]

| Distro        | Arch | Bundle                                        | sha1sum |
|---------------|------|-----------------------------------------------|---------|
|RHEL/CentOS 6.5|x86_64|[emane-0.9.2-release-1.el6_5.x86_64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.2-release-1.el6_5.x86_64.tar.gz)|e306cd60d5a5739cd88d1c5eb43b3c1a2d47b143|
|Fedora 20      |x86_64|[emane-0.9.2-release-1.f20.x86_64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.2-release-1.f20.x86_64.tar.gz)  |083ee407272c17ec2cae88226d180d64740c1126|
|Fedora 21      |x86_64|[emane-0.9.2-release-2.f21.x86_64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.2-release-2.f21.x86_64.tar.gz)  |d110caabf7c5d61c335e1904aa70360b82bcb72f|
|Ubuntu 12.04   |amd64 |[emane-0.9.2-release-1.ubuntu-12_04.amd64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.2-release-1.ubuntu-12_04.amd64.tar.gz) |5bbd65f39b946b669affce98634696541fef9090|
|Ubuntu 14.04   |amd64 |[emane-0.9.2-release-1.ubuntu-14_04.amd64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.2-release-1.ubuntu-14_04.amd64.tar.gz) |2fede0d9ee250247ae8439227478e7ca8aea4e9f|

## <a name='RHEL/CentOS 6.5 (x86_64)'></a>RHEL/CentOS 6.5 (x86_64)

1. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.2-release-1.el6_5.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.2-release-1.el6_5.x86_64.tar.gz
# cd emane-0.9.2-release-1/rpms/EL6_5/x86_64
# yum install python-lxml *.rpm
```

## <a name='Fedora 20 (x86_64)'></a>Fedora 20 (x86_64)

1. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.2-release-1.f20.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.2-release-1.f20.x86_64.tar.gz 
# cd emane-0.9.2-release-1/rpms/F20/x86_64
# yum install python-lxml *.rpm
```

## <a name='Fedora 21 (x86_64)'></a>Fedora 21 (x86_64)

1. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.2-release-2.f21.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.2-release-2.f21.x86_64.tar.gz 
# cd emane-0.9.2-release-2/rpms/F21/x86_64
# yum install python-lxml *.rpm
```

## <a name='Ubuntu 12.04 LTS (amd64)'></a>Ubuntu 12.04 LTS (amd64)

1. Install the required EMANE dependencies:
  ```
# sudo apt-get install libxml2 libprotobuf7 python-protobuf libpcap0.8 libpcre3 \
libuuid1 libace-6.0.1 python-lxml python-setuptools
```

2. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.2-release-1.ubuntu-12_04.amd64.tar.gz
```

3. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.2-release-1.ubuntu-12_04.amd64.tar.gz 
# cd emane-0.9.2-release-1/debs/ubuntu-12_04/amd64
# dpkg -i emane*.deb
```

## <a name='Ubuntu 14.04 LTS (amd64)'></a>Ubuntu 14.04 LTS (amd64)

1. Install the required EMANE dependencies:
  ```
# sudo apt-get install libxml2 libprotobuf8 python-protobuf libpcap0.8 libpcre3 \
libuuid1 libace-6.0.3 python-lxml python-setuptools
```

2. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.2-release-1.ubuntu-14_04.amd64.tar.gz
```

3. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.2-release-1.ubuntu-14_04.amd64.tar.gz 
# cd emane-0.9.2-release-1/debs/ubuntu-14_04/amd64
# dpkg -i emane*.deb
```

## <a name='Package Signature'>Package Signature

All packages built by Adjacent Link LLC are signed with the following key:

```
-----BEGIN PGP PUBLIC KEY BLOCK-----
Version: GnuPG v2.0.19 (GNU/Linux)

mQINBFI3saQBEADPaTjKWDNQfDjbqFNC/qql6jog9fp0APXRIQHO/CAmuHJk89D4
xXiFLvqIs+/894fb5Md2Mbr456PBaqeZ5XdZunLNwX3nc7btDu3XhWs8qWMcnOj8
vLG2HGWs7c8huPNd41bQp/NBbv9PLwc0nE/UeCYcQTXyP3mvyKQ6ALP7TfZ89pY0
naWK1Rmy2HtnnGCHi3fXl3VV6Dy3q/pjBxHkYk1DW60/GhvPW6ifI7Vqzv+PfaEa
9UmCXZiDJODBVLSRCWzbz91qVHWxwQbCVMLqk5bnsSwn7BFDD/gP+oj0nxfeLPjg
atqZ/NwA+sTboTl4F8VyJcdOq1dmFlucUYhO9Ve1y7GGBVlyESQMBn8rcKx8Z2b6
IH2Kvnv3fk/p1m/+K1Bqx5JVEFPSQgpyFFJTW0hbP/xERk2mWmBbhAsyKzN8z5qy
BYcsFwltb6ryEY4TnYXfLylQXMg1C+JKm/3SmWaW7leNd/tneT9RsjcXzb9GoXiJ
kJ/u8ToXVOupd7cHN5SvOEDt2HMaZmS1Qt0z3ZW5YFuhCBCBJ9/8dFr+f+ZUGvFa
4z4RqScxVT1TMX2PFFdy/kj+jDR/nD6SaH1mTQn+iHyLVbKR7Vmwe/SQ5Vhsblt/
+KJ7+Qecg5yUashyWTXH2A4vEI6n0u/ZDPtMAEhJeEWd2y1wjhgbSCj4uwARAQAB
tDVBZGphY2VudCBMaW5rIExMQyAoQ29kZSBTaWduKSA8bGFic0BhZGphY2VudGxp
bmsuY29tPokCPwQTAQIAKQUCUjexpAIbAwUJA8JnAAcLCQgHAwIBBhUIAgkKCwQW
AgMBAh4BAheAAAoJELOMFYkDI9lHfEsP/0b7W2XjC3VIFjvzx+OhCgKCsyWK0NNF
K/EkfVj9hqjmsTdpP+tMZMA6qy0nAZ+CPkLLCKzonQA9kkyhY/dTlcGy16vhz6RB
C39YHDLmCkymQjIKXseOyuI2Bc41h3nQYI+wjl5RiJtNip69cAcfCFOv56ZIF8ZX
X+KvP8h2BwXkc3IoA9hC8U1DrtpFV0ZK6l6eax0vfFWRL3Iop/uFmXZpZW4e4TsN
Y+C3YDOyDQTvLggMtzh+W0h1qhMkvDeLGa3LJOMWJP9n0EhGRCZpDxnO8YKMmv82
p6BydsK4w6zrmPoNfi/HgxZsNH8U6/WNSH2700OuFTnm2iVqzY0cw40a2/zzMCC1
NYd7KWn6Etxxlrpolz6Y8IMeCoCWFNf1IM9I1XuC8A+bKmpMeoRCbCh1dCoFGSt7
FP+C39dx+I82ronq23kGUE8g+9jRsDMsyNIo2/SQrVpnxlQxStQzTwBeiFOBhPqo
VaBiCylWctziYuATS6spGxWySssVOymlW+QcIBIXEKISYcO6ddtv1hlbS8T3XXAc
Bx6e/K2Dxg/3gXnNYh+emznZaREv9EKTYXFPXriGb94dr7VMzIIn2iCxIRCj150B
bqXdHC82VFTwrsum1ZiOQ1kR4rSyGObk9M1/AvE/MbFI3Kyz6FCAzzA7Jy5PLyWE
949wc9wz1var
=nAMP
-----END PGP PUBLIC KEY BLOCK-----

```