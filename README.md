# ClusterChatServer —— 基于分布式集群架构的高并发即时通讯服务器

[![Platform](https://img.shields.io/badge/platform-Linux-lightgrey.svg)](https://www.linux.org/)
[![C++](https://img.shields.io/badge/language-C%2B%2B11-orange.svg)](https://en.cppreference.com/)

## 📖 项目简介
本项目是一个基于 **muduo 网络库** 开发的高性能分布式聊天服务器。通过引入 **Nginx TCP 负载均衡** 解决了单机并发瓶颈，并利用 **Redis 发布/订阅（Pub/Sub）机制** 实现了跨服务器的消息转发，能够支撑大规模用户同时在线聊天。

---

## 🛠️ 技术栈核心
* **核心框架**：muduo 网络库 (基于 Epoll + 非阻塞 I/O 的 Reactor 模型)
* **中间件**：
    * **Nginx**：实现 TCP 负载均衡，提升后端集群并发处理能力
    * **Redis**：作为消息中转总线，处理跨服务器的即时通信
* **存储层**：MySQL (持久化存储用户信息、好友关系及群组数据)
* **序列化**：JSON for Modern C++ (`nlohmann/json`)
* **构建工具**：CMake, Linux Shell 脚本

---

## 🚀 核心功能点
- [x] **网络解耦**：利用 `std::function` 绑定消息回调，实现网络模块与业务逻辑完全解耦。
- [x] **跨服通信**：基于 Redis Channel 订阅发布，确保用户在不同服务器下也能实时互发消息。
- [x] **负载均衡**：Nginx 反向代理分发连接，支持服务器集群的动态扩容。
- [x] **异常处理**：完善的客户端异常下线（断网/闪退）状态清理机制。
- [x] **离线存储**：支持离线消息暂存，待用户上线后自动推送并清空缓存。

---

## 🏗️ 系统架构图
```text
      +----------+      +----------+
      | Client A |      | Client B |
      +----+-----+      +----+-----+
           |                 |
     +-----v-----------------v-----+
     |        Nginx (TCP LB)       |
     +-----------+---------+-------+
                 |         |
      +----------v--+   +--v----------+
      | ChatServer 1|   | ChatServer 2|
      +------+---+--+   +---+---+-----+
             |   |          |   |
             |  +-----------+   |
             |  |   Redis      |  | (Publish/Subscribe)
             |  +-----------+   |
      +------v-------+   +------v------+
      |    MySQL     |   |    MySQL    |
      +--------------+   +-------------+
