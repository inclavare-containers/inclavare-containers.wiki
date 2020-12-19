# CI/CD快速入门

请参考[文档](https://docs.github.com/cn/free-pro-team@latest/actions/quickstart)，在 5 分钟或更短时间内将 GitHub Actions 工作流程添加到现有仓库。

# Inclavare-containers CI/CD介绍

GitHub 只要发现`.github/workflows`目录里面有`.yml`文件，就会自动运行该文件。

目前Inclavare-containers支持七个测试工作流，具体信息可以查看下述表格：

|                    工作流                                     | 运行环境     | 触发条件                             | 功能                      |
| ------------------------------------------------------------ | ------------ | ------------------------------------ | ------------------------- |
| [commit_centos.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/commit_centos.yml) | SGX1 machine | 给PR打上testing-before-checkin标签后 | 相关组件功能测试          |
| [commit_ubuntu.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/commit_ubuntu.yml) | SGX1 machine | 给PR打上testing-before-checkin标签后 | 相关组件功能测试          |
| [commit_compile_check.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/commit_compile_check.yml) | Github build machine | 提交PR或者PUSH操作                   | 编译测试                  |
| [manually_crictl_image.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/manually_crictl_image.yml) | Github build machine | 手动触发                             | 制作CI/CD测试镜像         |
| [manually_repository_setup.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/manually_repository_setup.yml) | Github build machine | 手动触发                             | 更新部署仓库              |
| [manually_wamr_image.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/manually_wamr_image.yml) | SGX1 machine | 手动触发                             | 制作wamr参考镜像          |
| [nightly.yml](https://github.com/alibaba/inclavare-containers/blob/master/.github/workflows/nightly.yml) | SGX1 machine | 手动触发和Nightly触发(2AM CST)       | Nightly集成containerd测试 |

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