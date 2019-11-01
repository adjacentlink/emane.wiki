The following instructions are for installing EMANE from pre-built distribution packages.

See the [[Build]] page for information on building EMANE from source.

## Contents
* [Bundles](#bundles)
* [RHEL/CentOS 7 (x86_64)](#rhelcentos-7-x86_64)
* [Fedora 30 (x86_64)](#fedora-30-x86_64)
* [Fedora 31 (x86_64)](#fedora-31-x86_64)
* [Ubuntu 16.04 LTS (amd64)](#ubuntu-1604-lts-amd64)
* [Ubuntu 18.04 LTS (amd64)](#ubuntu-1804-lts-amd64)
* [Package Signature](#package-signature)

## Bundles

Pre-built packages for popular distributions are bundled together for convenience. [[Package Signature](#package-signature)]

| Distro        | Bundle                                        | sha1sum |
|---------------|-----------------------------------------------|---------|
|RHEL/CentOS 7|[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.el7.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.el7.x86_64.tar.gz.asc)|97413c52a2793e8e283722e0194a6ddd5a93ffcf|
|Fedora 28      |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.f30.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.f30.x86_64.tar.gz.asc)|dd3abb552c678d62dc0ec3df210b0063b6f1c846|
|Fedora 31      |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.f31.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.f31.x86_64.tar.gz.asc)|7cdf271eb4905b45bee39982321dab49b22f31b0|
|Ubuntu 16.04   |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.ubuntu-16_04.amd64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.ubuntu-16_04.amd64.tar.gz.asc)|79378cd266dc06d8bc1dd6ad742f5d8478fface5|
|Ubuntu 18.04   |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.ubuntu-18_04.amd64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.ubuntu-18_04.amd64.tar.gz.asc)|b6af97b38a303aefd2e6f1f316b4f8e0c3fa3e1e|


## RHEL/CentOS 7 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.el7.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.5-release-1.el7.x86_64.tar.gz
    # cd emane-1.2.5-release-1/rpms/el7/x86_64
    # yum install epel-release 
    # yum install *.rpm
   ```

## Fedora 30 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.f30.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.5-release-1.f30.x86_64.tar.gz 
    # cd emane-1.2.5-release-1/rpms/f30/x86_64
    # dnf install *.rpm
    ```

## Fedora 31 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.f31.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.5-release-1.f31.x86_64.tar.gz 
    # cd emane-1.2.5-release-1/rpms/f31/x86_64
    # dnf install *.rpm
    ```

## Ubuntu 16.04 LTS (amd64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.ubuntu-16_04.amd64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.5-release-1.ubuntu-16_04.amd64.tar.gz 
    # cd emane-1.2.5-release-1/debs/ubuntu-16_04/amd64
    # dpkg -i *.deb
    # apt-get install -f
    ```

## Ubuntu 18.04 LTS (amd64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.2.5-release-1.ubuntu-18_04.amd64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.2.5-release-1.ubuntu-18_04.amd64.tar.gz 
    # cd emane-1.2.5-release-1/debs/ubuntu-18_04/amd64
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
