# Kubernetes 对象

了解 Kubernetes 对象模型以及如何使用这些对象。

## 理解 Kubernetes 对象

Kubernetes 对象是 Kubernetes 系统中的持久性实体。 Kubernetes 使用对象表示集群状态。
它们描述如下信息：

  - 哪些容器化应用正在运行（以及在哪些节点上运行）
  - 可以被应用使用的资源
  - 关于应用运行时行为的策略，比如重启策略、升级策略以及容错策略

Kubernetes 对象是一种“意向表达（Record of Intent）。一旦创建该对象， Kubernetes 系统将不断工作以确保该对象存在。通过创建对象，本质是告知 Kubernetes 系统，集群工作负载状态看起来应是什么样子的， 这就是**期望状态（Desired State）**。

### 对象规约（Spec）与状态（Status）

几乎每个 Kubernets 对象都包含对象 spec（规约） 和对象 status（状态），它们负责管理对象的配置。

### 描述 Kubernetes 对象

创建 Kubernetes 对象时，必须提供对象的 `spec`，用来描述该对象的期望状态， 以及关于对象的一些基本信息（例如名称）。

### 必须字段

需要配置如下字段：

  - `apiVersion` - 创建该对象所使用的 Kubernetes API 的版本
  - `kind` - 想要创建的对象的类别
  - `metadata` - 帮助唯一标识对象的一些数据，包括一个 `name` 字符串、`UID` 和可选的 `namespace`
  - `spec` - 你所期望的该对象的状态

## 服务器字段验证

从 Kubernetes v1.25 开始，API 服务器提供了服务器端[字段验证](https://kubernetes.io/zh-cn/docs/reference/using-api/api-concepts/#field-validation)， 可以检测对象中未被识别或重复的字段。它在服务器端提供了 `kubectl --validate` 的所有功能。

