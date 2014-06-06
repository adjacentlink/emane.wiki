The following instructions are for installing EMANE from pre-built distribution packages.

See the [[Build]] page for information on building EMANE from source.

## <a name='Contents'></a>Contents
* [Bundles](#Bundles)
* [RHEL/CentOS 6.5 (x86_64)](#RHEL/CentOS 6.5 (x86_64))
* [Fedora 20 (x86_64)](#Fedora 20 (x86_64))
* [Fedora 19 (x86_64)](#Fedora 19 (x86_64))
* [Ubuntu 12.04 LTS (amd64)](#Ubuntu 12.04 LTS (amd64))
* [Ubuntu 12.04 LTS (i386)](#Ubuntu 12.04 LTS (i386))
* [Ubuntu 13.10 (amd64)](#Ubuntu 13.10 (amd64))
* [Package Signature](#Package Signature)

## <a name='Bundles'></a>Bundles

Pre-built packages for popular distributions are bundled together for convenience. [[Package Signature](#Package Signature)]

| Distro        | Arch | Bundle                                        | sha1sum |
|---------------|------|-----------------------------------------------|---------|
|RHEL/CentOS 6.5|x86_64|[emane-0.9.1-release-2.el6_5.x86_64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-2.el6_5.x86_64.tar.gz)|7d515cef0f1f9cb64a6d847170bf749ca1882df1|
|Fedora 19      |x86_64|[emane-0.9.1-release-1.f19.x86_64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.f19.x86_64.tar.gz) |54ec2cc0851fde5611e244ad945229e82421b90f|
|Fedora 20      |x86_64|[emane-0.9.1-release-1.f20.x86_64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.f20.x86_64.tar.gz)  |fe331b37721020d9f47406d440b46c47fe153997|
|Ubuntu 12.04   |amd64 |[emane-0.9.1-release-1.ubuntu-12_04.amd64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.ubuntu-12_04.amd64.tar.gz) |af7eefe5aa8ac6aec9a526310aabbc841a1af07c|
|Ubuntu 12.04   |i386 |[emane-0.9.1-release-1.ubuntu-12_04.i386.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.ubuntu-12_04.i386.tar.gz) |2f9f35e0a2255ca09240c4bf4afcc5dd01b6484a|
|Ubuntu 13.10   |amd64 |[emane-0.9.1-release-1.ubuntu-13_10.amd64.tar.gz](http://adjacentlink.com/downloads/emane/emane-0.9.1-release-1.ubuntu-13_10.amd64.tar.gz) |2146e018fbe58b28a779471f920665c7943a2071|

## <a name='RHEL/CentOS 6.5 (x86_64)'></a>RHEL/CentOS 6.5 (x86_64)

1. Get the last EMANE bundle:

 ```
# wget http://adjacentlink.com/downloads/emane/emane-0.9.1-release-2.el6_5.x86_64.tar.gz
```

2. Install EMANE from a pre-built bundle:

  ```
# tar zxvf emane-0.9.1-release-2.el6_5.x86_64.tar.gz
# cd emane-0.9.1-release-2/rpms/EL6_5/x86_64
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