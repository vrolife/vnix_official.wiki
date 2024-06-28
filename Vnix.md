# Vnix ‐ 安卓容器模拟器

## 特色

1. 为安卓系统提供免 root 的容器运行时模拟环境

2. 与 Docker/Podman 相似的容器管理命令

3. 运行无需修改的容器镜像, 可直接从 docker.io 等 registry 拉取运行. 兼容列表见下文

## 运行要求

- 操作系统: Android 6.0+
- 处理器: Aarch64(arm64)

## 快速体验

```shell
~ $ vnix run --name a -it alpine
/ # apk add neofetch
/ # neofetch
```

## 兼容性

Vnix 目前还处于非常早期的版本, 只有有限的镜像和软件得到测试验证.

经过验证的容器镜像

- docker.io/library/alpine
- docker.io/library/debian

经过验证的软件

- emacs/spacemacs/vim/nano
- mc/ncdu
- git/gitea
- xvfb/x11vnc
- clang/clangd/gcc/g++/make/cmake
- nodejs/python3/golang/java

## 开发计划

- 兼容rust
- GPU加速
- 内嵌的 Wayland
- wine
- AOSP 在容器中的运行一个安卓系统
- 开发云端版, 实现类似 DinD 的 Container in Container 功能, 并支持容器中的镜像构建
- 实现安卓 App 的多开功能

## 开放计划

Vnix 安卓版和其容器模拟器核心暂定为闭源软件, 并不可避免地寻求任何形式的资金支持.

Vnix 使用了相当多的开源软件, 我心之所向亦是开源. 但是我是名独立开发者, 单靠用爱发电实在难以为继. 因此本项目会在保持核心竞争力的情况下, 将部分组件剥离开源, 以回馈开源社区, 这项工作会在首个稳定版发布后安排进行.
