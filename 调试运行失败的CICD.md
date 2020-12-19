# 确定问题的性质

- Re-run即可恢复的问题
- 无法访问现场的问题
- 能访问现场的问题

发生在github build machine

## Re-run即可恢复的问题

目前一些CI/CD会因为网络问题导致执行失败。这里问题的workround方法就是`Re-run jobs`。

这里问题主要有以下两类：

- 由于网速问题导致安装依赖失败。典型情况大都带有`command not found`这个关键错误信息。
- 由于网速原因导致dragonwell-web或openjdk的pod没有启动起来导致这两个测试失败。

## 无法访问现场的问题

在提交PR时就自动触发的commit_compile_check.yml CI/CD是运行在github build machine上的。该测试只会进行编译，因此通常这类错误比较明显，也无需通过访问现场来解决。

## 能访问现场的问题

所有基于SGX machine的CI/CD的错误现场都是保留的且可访问的。