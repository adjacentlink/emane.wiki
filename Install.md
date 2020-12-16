The following instructions are for installing EMANE from pre-built distribution packages.

See the [[Build]] page for information on building EMANE from source.

## Contents
* [Bundles](#bundles)
* [RHEL/CentOS 7 (x86_64)](#rhelcentos-7-x86_64)
* [Fedora 33 (x86_64)](#fedora-33-x86_64)
* [Ubuntu 18.04 LTS (amd64)](#ubuntu-1804-lts-amd64)
* [Ubuntu 20.04 LTS (amd64)](#ubuntu-2004-lts-amd64)
* [Package Signature](#package-signature)

## Bundles

Pre-built packages for popular distributions are bundled together for convenience. [[Package Signature](#package-signature)]

| Distro        | Bundle                                        | sha1sum |
|---------------|-----------------------------------------------|---------|
|RHEL/CentOS 7|[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.el7.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.el7.x86_64.tar.gz.asc)|6ec4a5a9161667d90e5e2a39ce9cc7ecb5539d53|
|Fedora 33      |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.f33.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.f33.x86_64.tar.gz.asc)|7de17b4550a9f4222e2441f72f28dd93ef37cbba|
|Ubuntu 18.04   |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.ubuntu-18_04.amd64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.ubuntu-18_04.amd64.tar.gz.asc)|acfc2eb5938d48506c898e6e20ca8b72a2a6001d|
|Ubuntu 20.04   |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.ubuntu-20_04.amd64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.ubuntu-20_04.amd64.tar.gz.asc)|6dfbd09e111e661978ff81ffd14b635e48bd5982|

## RHEL/CentOS 7 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.el7.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.7-release-1.el7.x86_64.tar.gz
    # cd emane-1.2.7-release-1/rpms/el7/x86_64
    # yum install epel-release 
    # yum install *.rpm
   ```

## Fedora 33 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.f33.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.7-release-1.f33.x86_64.tar.gz 
    # cd emane-1.2.7-release-1/rpms/f33/x86_64
    # dnf install *.rpm
    ```

## Ubuntu 18.04 LTS (amd64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.ubuntu-18_04.amd64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.7-release-1.ubuntu-18_04.amd64.tar.gz 
    # cd emane-1.2.7-release-1/debs/ubuntu-18_04/amd64
    # dpkg -i *.deb
    # apt-get install -f
    ```

## Ubuntu 20.04 LTS (amd64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.7-release-1.ubuntu-20_04.amd64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.7-release-1.ubuntu-20_04.amd64.tar.gz 
    # cd emane-1.2.7-release-1/debs/ubuntu-20_04/amd64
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
