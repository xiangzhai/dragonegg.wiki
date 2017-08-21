# Dependence

## Fedora 15

```
# yum check-update
# yum install gcc-plugin-devel gcc-c++
```

[build llvm-33 by yourself](https://github.com/xiangzhai/dragonegg/wiki/Build#llvm-release_33-branch)

## Fedora 19

```
# yum check-update
# yum install gcc-plugin-devel llvm-devel zlib-devel llvm-static gcc-c++
```

## Fedora 25

```
# dnf upgrade --refresh
# dnf install gcc-plugin-devel llvm-devel ncurses-devel zlib-devel gcc-c++ redhat-rpm-config
```

## Ubuntu 14

```
# apt-get upgrade
# apt-get install gcc-4.8-plugin-dev llvm-3.3-dev g++
```