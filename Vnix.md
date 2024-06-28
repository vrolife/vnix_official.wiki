# Vnix ‐ 安卓容器模拟器

## 特色

1. 为安卓系统提供免 root 的容器运行时模拟环境

2. 与 Docker/Podman 相似的容器管理命令

3. 运行无需修改的容器镜像. 例如可直接从 docker.io 等 registry 拉取运行. 兼容列表见下文

## 运行要求

- 操作系统: Android 6.0+
- 处理器: Aarch64(arm64)

## 快速体验
运行前, 请先看下文的隐私和安全声明.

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

## 隐私和安全声明

1. Vnix 是一个容器模拟器, 因为技术原因容器之间不可能有效隔离. 这意味着容器内的程序可以逃逸到容器外. 当同时运行多个容器时, 容器之间可以互相侵入. 因此当容器中包含恶意内容或有漏洞时, 会产生安全风险, 用户需自行承担风险. 用户保存在设备上的信息包括登陆 registry 的密码或凭据, 用户需自行保证其安全性.

2. Vnix 不收集隐私, 也没有自主的联网行为. 用户拉取镜像时与 registry 产生的信息交换, 属于自愿向所请求的 registry 提供必要信息, 其中包括联网信息, 密码凭证等, 这取决于 registry 的要求. 

3. Vnix 不提供任何官方镜像, 也不托管/proxy/缓存第三方镜像. 用户需自行保证运行环境与 registry 的网络通畅. Vnix 遵循行业标准(docker/podman/skopeo/crane/k8s等), 将镜像名缩写根据[行业惯例](https://github.com/containers/shortnames)替换为与特定 registry 相关的镜像名, 也会在用户没有指定 registry 时默认将 registry 认定为 docker.io. Vnix 与 docker.io 没有任何关系.

4. Vnix 不会甄别包含恶意内容的镜像, 也不会甄别恶意内容, 用户需要自行保证其运行的容器的安全性. 

5. Vnix 不会主动向用户告知本声明的变更, 用户需要自行留意.
