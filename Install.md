The following instructions are for installing EMANE from pre-built distribution packages.

See the [[Build]] page for information on building EMANE from source.

## Contents
* [Bundles](#bundles)
* [RHEL/Rocky 8 (x86_64)](#rhelrocky-8-x86_64)
* [RHEL/Rocky 9 (x86_64)](#rhelrocky-9-x86_64)
* [Fedora 41 (x86_64)](#fedora-39-x86_64)
* [Ubuntu 22.04 LTS (amd64)](#ubuntu-2204-lts-amd64)
* [Ubuntu 24.04 LTS (amd64)](#ubuntu-2404-lts-amd64)
* [Package Signature](#package-signature)

## Bundles

Pre-built packages for popular distributions are bundled together for convenience. [[Package Signature](#package-signature)]

| Distro        | Bundle                                        | sha256sum |
|---------------|-----------------------------------------------|-----------|
|RHEL/Rocky 8|[64-bit](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.el8.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.el8.x86_64.tar.gz.asc)|6d244b74e4565e208d7b04f1f8beeebecf74537c1adc6bb53e9d3d76e13b13bd|
|RHEL/Rocky 9|[64-bit](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.el9.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.el9.x86_64.tar.gz.asc)|c7bba98bef82ef3a3f4b2f6a1a165f045701e3f8e22e34c9695abf3dd5629928|
|Fedora 41      |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.f41.x86_64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.f41.x86_64.tar.gz.asc)|5365939c3c2dbeed7dbc4393953f27969248240614eaab996e2d2c6b31c2b298|
|Ubuntu 22.04   |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.ubuntu-22_04.amd64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.ubuntu-22_04.amd64.tar.gz.asc)|451f513d6dbfe80bbd7b9f5d9ca3ac66046edd593fd2251b8a2d6934a27ab26e|
|Ubuntu 24.04   |[64-bit](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.ubuntu-24_04.amd64.tar.gz) [*(sig)*](https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.ubuntu-24_04.amd64.tar.gz.asc)|a60a2fd1ebf73cc2a26e7fa48e8eef0c5cac44e17b11ab7e31dd06de6cf53638|

## RHEL/Rocky 8 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.el8.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.5.3-release-1.el8.x86_64.tar.gz
    # cd emane-1.5.3-release-1/rpms/el8/x86_64
    # dnf install epel-release 
    # dnf config-manager --set-enabled powertools
    # dnf install *.rpm
   ```


## RHEL/Rocky 9 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.el9.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.5.3-release-1.el9.x86_64.tar.gz
    # cd emane-1.5.3-release-1/rpms/el9/x86_64
    # dnf install epel-release 
    # dnf config-manager --set-enabled powertools
    # dnf install *.rpm
   ```


## Fedora 41 (x86_64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.f41.x86_64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.5.3-release-1.f41.x86_64.tar.gz 
    # cd emane-1.5.3-release-1/rpms/f41/x86_64
    # dnf install *.rpm
    ```

## Ubuntu 22.04 LTS (amd64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.ubuntu-22_04.amd64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.5.3-release-1.ubuntu-22_04.amd64.tar.gz 
    # cd emane-1.5.3-release-1/debs/ubuntu-22_04/amd64
    # dpkg -i *.deb
    # apt-get install -f
    ```

## Ubuntu 24.04 LTS (amd64)

1. Get the latest EMANE bundle:

    ```
    # wget https://adjacentlink.com/downloads/emane/emane-1.5.3-release-1.ubuntu-24_04.amd64.tar.gz
    ```

2. Install EMANE from a pre-built bundle:

    ```
    # tar zxvf emane-1.5.3-release-1.ubuntu-24_04.amd64.tar.gz 
    # cd emane-1.5.3-release-1/debs/ubuntu-24_04/amd64
    # dpkg -i *.deb
    # apt-get install -f
    ```

## Package Signature

All packages built by Adjacent Link LLC are signed with the following [key](https://adjacentlink.com/downloads/emane/RPM-GPG-KEY-adjacentlink) (previous [key](https://adjacentlink.com/downloads/emane/RPM-GPG-KEY-adjacentlink.12450795)):

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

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
3LbHvyNDPFyY/lWXqY6ttZ2gw6tYi4J202EFKTs=
=2i8U
-----END PGP PUBLIC KEY BLOCK-----
```
