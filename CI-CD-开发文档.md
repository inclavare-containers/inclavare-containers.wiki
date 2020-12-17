# CI/CD快速入门

请参考[文档](https://docs.github.com/cn/free-pro-team@latest/actions/quickstart)，在 5 分钟或更短时间内将 GitHub Actions 工作流程添加到现有仓库。

# Inclavare-containers CI/CD介绍

GitHub 只要发现`.github/workflows`目录里面有`.yml`文件，就会自动运行该文件。

目前Inclavare-containers支持七个测试工作流，具体信息可以查看下述表格：

|                                                              | 运行环境     | 触发条件                             | 功能                      |
| ------------------------------------------------------------ | ------------ | ------------------------------------ | ------------------------- |
| [commit_centos.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/commit_centos.yml) | 真实SGX1机器 | 给PR打上testing-before-checkin标签后 | 相关组件功能测试          |
| [commit_ubuntu.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/commit_ubuntu.yml) | 真实SGX1机器 | 给PR打上testing-before-checkin标签后 | 相关组件功能测试          |
| [commit_compile_check.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/commit_compile_check.yml) | Github机器   | 提交PR或者PUSH操作                   | 编译测试                  |
| [manually_crictl_image.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/manually_crictl_image.yml) | Github机器   | 手动触发                             | 制作CI/CD测试镜像         |
| [manually_repository_setup.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/manually_repository_setup.yml) | Github机器   | 手动触发                             | 更新部署仓库              |
| [manually_wamr_image.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/manually_wamr_image.yml) | 真实SGX1机器 | 手动触发                             | 制作wamr参考镜像          |
| [nightly.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/nightly.yml) | 真实SGX1机器 | 手动触发和Nightly触发(2AM CST)       | Nightly集成containerd测试 |



以最常用[commit_centos.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/commit_centos.yml)测试为例子：

该工作流的运行环境是真实SGX1机器，包含一个job。该job运行在容器环境里，会依次执行以下主要steps：

```
启动测试容器 ------> 安装依赖  ------> 编译安装最新的binary ------> 构建occlum镜像 ------> 构建skeleton镜像
------> 运行occlum镜像 ------> 运行skeleton镜像 ------> 运行多种pod ------> 运行Occlum镜像 ------> 运行Occlum bundle 
------> 运行skeleton bundle ------> 测试rune attest ------> 测试sgx-tools命令 ------> 删除测试容器
```

- 当其中某个步骤出错时，整个工作流会停止，开发者可以登录到SGX真实机器上，在测试失败的容器里进行调试。当成功定位并解决问题之后，一定要将该容器删除，防止占用资源。

- 如果整个工作流正常运行，会自动清除测试容器。

# 添加新的工作流

1. 首先确定自己的测试流程是否需要真实SGX支持。如果需要的话，参考[文档](https://docs.github.com/cn/free-pro-team@latest/actions/hosting-your-own-runners/adding-self-hosted-runners)将自托管的运行器添加到自己的仓库中，从而自定义用于在 GitHub Actions 工作流程中运行作业的环境。

2. 确定工作流的触发事件。
   - 如果需要每个pr都需要进行测试，尽量将工作流集成到[commit_centos.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/commit_centos.yml)或者[commit_ubuntu.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/commit_ubuntu.yml)中，不仅可以提交代码复用性，还可以提高测试速度。
   - 如果是Nightly测试的话，参考[nightly.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/nightly.yml)进行编写工作流。
   - 触发周期不固定的话，可以采用手动触发方式，手动运行工作流。参考[manually_repository_setup.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/manually_repository_setup.yml)进行编写
   - 更多触发事件，参考[文档](https://docs.github.com/cn/free-pro-team@latest/actions/reference/events-that-trigger-workflows)。
   
3. 编写测试流程。将自己的工作流，分为若干个顺序执行的steps。要注意遵循yaml语法。

4. 在自己的仓库里进行测试。

   测试的时候，如果触发事件比较特殊，建议把触发事件改成`push`或者`workflow_dispatch`，方便调试。当测试通过后，可以将触发事件改成预期触发事件，再提交代码到inclavare containers仓库。

   - `push`表示：一旦往自己的仓库里提交代码，便会触发工作流。
   - `workflow_dispatch`表示：仅在手动触发时运行工作流。

5. 测试通过后，提交代码到inclavare containers仓库。

# Q&A

## 如何添加私密变量？

请参考[文档](https://docs.github.com/cn/free-pro-team@latest/actions/reference/encrypted-secrets)将敏感信息（主机IP，密码等）存储在仓库或组织Secret中，GitHub 使用 [libsodium 密封盒](https://libsodium.gitbook.io/doc/public-key_cryptography/sealed_boxes)对密码加密，并且在您于工作流程中使用它们之前一直保持加密状态。

## 如何添加环境变量？

GitHub 为每个 GitHub Actions 工作流程运行设置默认环境变量。详情参考[文档](https://docs.github.com/cn/free-pro-team@latest/actions/reference/environment-variables)。

## 如何解决真实SGX机器网速慢问题？

由于目前线上的SGX测试机位于中国，且大部分测试在容器里进行，容器环境里网络相比Host侧更糟糕。

因此在镜像拉取和依赖包安装的过程中，可能会因为网络不稳定的原因导致workflow运行失败。

在确认是网络问题后，可能的workaround方法有：

方法一：

```shell
apt-get update;
apt-get install -y proxychains4;
cat <<- EOF >/etc/proxychains.conf
strict_chain
[ProxyList]
socks5 127.0.0.1 5432
EOF
```

在容器环境里安装proxychains4 ，比较推荐，相对方法二比较消耗时间。

方法二：

```shell
export https_proxy=socks5://localhost:5432
export no_proxy=localhost,127.0.0.1,mirror.aliyuncs.com,alibaba-inc.com
```

能够大幅度增加git clone的速度，wget的时候会显示无法解析socks5。如果不需要wget的时候，推荐方法二。

## 基于Docker测试还是直接在Host上测试？

目前只有nightly测试是基于host主机测试的。其他CI/CD测试尽量基于docker环境测试，不要改变host环境。

## 没有找到手动触发按钮怎么办？

假如workflow的触发事件是`workflow_dispatch`，则该workflow所在的仓库branch要和仓库中的默认branch一致，才会触发`workflow_dispatch`。

## 书写工作流YAML的时候要注意什么？

工作流本质是yaml文件，要遵循**yaml语法**，下面列举比较常见的yaml语法问题。

### 使用|保留换行符

```yaml
    - name: Build Occlum application image on centos
      run: | 
        docker exec $centos bash -c "
        cat >/root/occlum_instance/Dockerfile <<-EOF
        FROM scratch
        ADD occlum_instance.tar.gz /
        ENTRYPOINT [\"/bin/hello_world\"]
        EOF"
```

### 注意单引号，双引号的用法

在编写比较复杂的命令的时候，会涉及到引号嵌套的问题，这点需要格外注意。具体参考以下示例：

```yaml
docker exec make-rpm bash -c 'echo "${{ secrets.RPM_PRIVATE_KEY }}" > /root/rpm_private_key'
docker exec make-deb bash -c "echo 'export GOROOT=/usr/lib/go' >> /etc/profile"
```

其他细节零零碎碎比较多，在此不再赘述。

### `-`与`_`的区别

```yaml
# 错误
rune-crictl-centos=$(docker run -itd --privileged crictl-occlum:centos8.1)

# 正确
rune_crictl_centos=$(docker run -itd --privileged crictl-occlum:centos8.1)
```

如果`-`链接，整行会被yml识别为命令，从而报错：命令找不到。尽量使用`_`。

## 如何支持并行jobs？

在SGX机器上可能存在多个jobs同时运行，采用以下方式区分不同的测试容器，从而支持并行jobs。

```yaml
centos=$(docker run -itd --privileged --rm --net host --device /dev/isgx crictl-occlum:centos8.1)
echo "centos=$centos" >> $GITHUB_ENV
docker exec $centos bash -c "yum install -y libseccomp-devel“
```

## 不支持tty设备，怎么办？

由于Github CI/CD不支持tty设备，所以要采取后台模式运行。

```shell
docker run -itd --privileged crictl-occlum:centos8.1)
```

## 如何启动一个一直running的程序？

在`docker exec` 之后添加`&`，启动一个服务进程。

```shell
docker exec $centos bash -c "containerd" &
```

## 不能读取私密变量？

使用`pull_request_target` 触发事件赋予来自forks仓库的PR读取私密变量的权限。

commit_centos工作流测试之前的触发事件是`pull_request`，在运行过程中需要读取`SPID`等私密变量。当触发该工作流的是来自forked 仓库的pr，会因为权限问题导致私密变量不会传递给runner，从而导致测试失败。

Github对forked 仓库进行限制的原因是：防止恶意攻击者使用该工作流损害上游或下游存储库。

解决方法是：可以使用`pull_request_target`事件，此事件类似于`pull_request`，只不过它在拉取请求的基础仓库的上下文中运行，而不是在合并提交中运行。 这意味着您可以更安全地将您的密码提供给由拉取请求触发的工作流程，因为只有在基础仓库的提交中定义的工作流程才会运行。 例如，此事件允许您根据事件有效负载的内容创建工作流程来标识和评论拉取请求。

需要注意的是：pull_request 改成pull_request_target后，测试的代码是upstream的代码，不包含该pr修改的代码。需要把git ref 修改成`refs/pull/${{ github.event.pull_request.number }}/merge`，从而将该pr修改的代码merge进去。

## 真实SGX机器上git版本大于等于2.18？

在`run actions/checkout@v2`过程中，Git必须大于等于2.18版本，才可以在本机创建一个本地Git仓库。

## Pouch能和docker一起测试吗？

在容器里同时运行pouch会跟docker有一定的冲突，最好不要两个同时运行，所以对于pouch容器的测试不要在容器里开启docker。

## 如何提升测试速度？

- 使用make -j${nproc}编译程序
- 使用scratch镜像
- 将安装依赖包等重复不变的步骤添加到测试镜像中

# 运行稳定性问题

目前CI/CD还存在稳定性问题，会因为网络问题导致测试失败，目前的workround方式是`Re-run jobs`。

主要有以下两类：

## 安装依赖失败

- 由于网速问题导致安装依赖失败，从而报错`command not found`。

- 解决方法是`Re-run jobs`。

##  dragonwell-web/openjdk pods测试失败

- 所以测试都通过了，只有dragonwell-web 或者openjdk测试失败。
- 由于网速原因导致dragonwell-web或者openjdk的pod没有启动起来。
- 解决方法是`Re-run jobs`。

# Github CI/CD的缺陷

- 不支持重新运行单个jobs 或者简单的重新运行所有失败的job。
- 不支持当job失败后，自动重新执行job。


