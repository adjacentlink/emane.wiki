The following instructions are for installing EMANE from pre-built distribution packages.

See the [[Build]] page for information on building EMANE from source.

## Contents
* [Bundles](#bundles)
* [RHEL/CentOS 7 (x86_64)](#rhelcentos-7-x86_64)
* [Fedora 26 (x86_64)](#fedora-26-x86_64)
* [Fedora 27 (x86_64)](#fedora-27-x86_64)
* [Ubuntu 14.04 LTS (amd64)](#ubuntu-1404-lts-amd64)
* [Ubuntu 16.04 LTS (amd64)](#ubuntu-1604-lts-amd64)
* [Ubuntu 18.04 LTS (amd64)](#ubuntu-1804-lts-amd64)
* [Package Signature](#package-signature)

## Bundles

Pre-built packages for popular distributions are bundled together for convenience. [[Package Signature](#package-signature)]

| Distro        | Bundle                                        | sha1sum |
|---------------|-----------------------------------------------|---------|
|RHEL/CentOS 7|[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-1.el7.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-1.el7.x86_64.tar.gz.asc)|fcdd2ca35be3c0bbe5b3dd05dd11742a6e7260d8|
|Fedora 26      |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-1.f26.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-1.f26.x86_64.tar.gz.asc)|3cef7085f04a8107b03bc5d4f8d4b64e946f440b|
|Fedora 27      |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-1.f27.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-1.f27.x86_64.tar.gz.asc)|03a1b147b7827f45cde0cd45d58768edceaa3f03|
|Ubuntu 14.04   |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-2.ubuntu-14_04.amd64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-2.ubuntu-14_04.amd64.tar.gz.asc)|d8a8b091910a06c354afe14cef8e997e6a21e204|
|Ubuntu 16.04   |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-2.ubuntu-16_04.amd64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-2.ubuntu-16_04.amd64.tar.gz.asc)|8fe6a0da38c0f628e07627c45e1d8bc92a83532d|
|Ubuntu 18.04   |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-2.ubuntu-18_04.amd64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.1-release-2.ubuntu-18_04.amd64.tar.gz.asc)|e1be427af05a78fe469e01c07837a911b4bc97f0|


## RHEL/CentOS 7 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.1-release-1.el7.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.1-release-1.el7.x86_64.tar.gz
    # cd emane-1.2.1-release-1/rpms/el7/x86_64
    # yum install epel-release 
    # yum install *.rpm
   ```

## Fedora 26 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.1-release-1.f26.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.1-release-1.f26.x86_64.tar.gz 
    # cd emane-1.2.1-release-1/rpms/f26/x86_64
    # dnf install *.rpm
    ```

## Fedora 27 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.1-release-1.f27.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.1-release-1.f27.x86_64.tar.gz 
    # cd emane-1.2.1-release-1/rpms/f27/x86_64
    # dnf install *.rpm
    ```

## Ubuntu 14.04 LTS (amd64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.1-release-2.ubuntu-14_04.amd64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.1-release-2.ubuntu-14_04.amd64.tar.gz 
    # cd emane-1.2.1-release-2/debs/ubuntu-14_04/amd64
    # dpkg -i *.deb
    # apt-get install -f
    ```

## Ubuntu 16.04 LTS (amd64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.1-release-2.ubuntu-16_04.amd64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.1-release-2.ubuntu-16_04.amd64.tar.gz 
    # cd emane-1.2.1-release-2/debs/ubuntu-16_04/amd64
    # dpkg -i *.deb
    # apt-get install -f
    ```

## Ubuntu 18.04 LTS (amd64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.1-release-2.ubuntu-18_04.amd64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.1-release-2.ubuntu-18_04.amd64.tar.gz 
    # cd emane-1.2.1-release-2/debs/ubuntu-18_04/amd64
    # dpkg -i *.deb
    # apt-get install -f
    ```


## Package Signature

All packages built by Adjacent Link LLC are signed with the following [key](https://adjacentlink.com/downloads/emane/RPM-GPG-KEY-adjacentlink):

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQINBFmIbJgBEAC5sh1v4DnCZrE874QKHejnWTXMO4KZt6V7kWw446Zk8ANDWJ2T
KFv3P+mUvTXRMADmiGQrc2vJ1I05/tyKmzgvzCCKYXTryObLql1szO+u3JM/37xF
UWTM8s62O7vjCFnAp8sZcGDmpphJBsNnhrMR9V5rvu+tcFSkJk44i7OgocG0wE3O
D2YYI5re9PicutJIx63OW6+Y9TAcSsbuEdHiTVtkDCLWmwhs0Mdj24MvVFNy7jIO
8vscAaMengaiRRxexW4wUnGMi3EaDcM+R+b7eG9PCCUxhZysmjuo5E+tgLTzx6lI
Oa4lFy50jG6Ge8Mf/ahYlLhfeKKxPkM/OIt6xyY298Ylu5sVn+LsxdVfYklMYzHD
utD88acfM8QrDcVCqCvgikSsgbPD5gdYYWvFLGUeXbMBmYsliZfma3hHII7tSE+d
y6GvWaF24Atr8S0JFIvmladnYPQtaM50iMts0ZxTWrvmR7VN9CKMz2/JR3Wycvvj
ocfkj2PdfRaObvDXT2z11Ef4wzb9YTPr9z2BSKPnRNVXYcqyy5qksO0n3HdI0nCj
zFFTcQFwuyoRsU9kCusMxYHNSIGOT1Io1PTLjbiCM5DFZYg9XLVkLdVtk/mN37bz
Nn3ns0VLPFGVRfxTinDQAKAXf/OYhS6ZLO0c+rjLlpsRiXCJXAoE4PF4ZQARAQAB
tDVBZGphY2VudCBMaW5rIExMQyAoQ29kZSBTaWduKSA8bGFic0BhZGphY2VudGxp
bmsuY29tPokCPQQTAQgAJwUCWYhsmAIbAwUJB4TOAAULCQgHAgYVCAkKCwIEFgID
AQIeAQIXgAAKCRAsHtprK4ecpT+WD/9m/WZntmJp9IreXfvzyh1NXcZB4Ltvmrh8
41KfmuQWfYOb8IeGCWbkbtJmElbyiVlw2FnlUkzZy6ycsR3lKTP75gpoZxdzA9vO
bnSoabRKpe/NXYfcZYg7ywh8HfGhBrbj1pIAkf6EFX1BB3apoLK9zLoFheQcyuQs
9VMiqTzKE8/21WUwgv6GBZHsQI1qeABZZdoSBhaICVNVb2QNlJH3hcGvHN7mexgF
ErLXS4WpaBurXAUxlpB3MVi5i+Y/iJO6IykAqQTb96o9MCzoRmZ4L3yz6U2BMVEO
hPRdk10HWys35DMXa+9/YXMxuqPb58lSkZ5dZ2E4dCDxZ3EfRR12hRE8S6WmMlra
OgtO+ZF1j3MBphOGUilAj4dhTEthGnYJG+BGSLv1V7m4tD4drSlDLO1rH97xvaO0
D3Q6+l1hpKIDhTasi3i6NTuAPy2r4Gca1R9aPvNnpA/KbUgbKUQxuEM0C/lm8gIZ
sqTMC4+aaGaG9BYGbH6PTz3+euyw+SrXM+UmL8jyG5YZ9e96k4tTFNOc/0uEsBQb
A1d2rNQXKyuA4Lu77tM36sC9FzZRZ8phIA9eTNLtQThMkeZjpvif7LuSVSn1RbXm
zG0YHPZ5cTNGWolxi4Tpq53zw2Hm/Zv2v6hVuYjvTd61M2DZj8a5VBYsi/PYXuZV
FCf/uCFX0g==
=CXjU
-----END PGP PUBLIC KEY BLOCK-----
```
