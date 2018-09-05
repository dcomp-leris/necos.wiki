## Introduction

Hello there. <br><br>
This is a little tutorial to deploy Openstack on bare-metal environment. We're using our scripts to install and configure the required services to do that, including Openstack Services. First of all, we'll give you an overview about the environment to be deployed.

## Overview

To create our scripts, we used the Openstack documentation, specifically an installation guide that can be found [here](https://docs.openstack.org/install-guide/). In this guide, you can understand how Openstack works and how to deploy a minimal Openstack environment (only essential services with basic configuration to get a functional environment). Our goal is to make this installation easier and faster by using scripts. <br><br>
Because we use the official installation guide, using our scripts and our tutorial you'll be able to install the following Openstack services: <br>

* Identity Service (Keystone);
* Image Service (Glance);
* Compute Service (Nova);
* Network Service (Neutron);
* Dashboard Service (Horizon).

Explaining a little, in every Openstack environment we have a central computer called **controller**, which is the management node. It has the _identity service_, _image service_, management portions of _compute and network services_, _dashboard_, and other needed services like _database_, _NTP server_ and _message queue service_. So, it's responsible to control the other nodes of the environment.<br><br>

Those 'other nodes' include compute nodes, storage nodes, and other kinds of nodes (for more details, you can verify [this page](https://docs.openstack.org/install-guide/overview.html)). Because we're following the minimal installation guide, our scripts will help you to deploy only compute nodes. A compute node is a computer that has a hypervisor running on it which is responsible to operate instances. So, using the controller node is possible to instantiate virtual machines on compute nodes.<br><br>

Like the base tutorial we follow, the computers need to have at least 2 network interfaces. One of them is used to the management network, with a fixed IP on network 10.0.0.0, and the other is used to provide internet connection, with IP provided by DHCP. In our scripts, we used **10.0.0.17** to controller node and **10.0.0.3x** to compute nodes. <br><br>

To keep it easy, we separate controller's and compute's scripts in different folders, named **controller** and **compute**. Now, let's go to the tutorial!

## Basic Tutorial

In this tutorial, we're using computers with Linux and shell script. To execute this kind of script, use the following syntax on terminal: <br><br>
_**bash <script_path> [arguments]**_ <br><br>
For instance, to execute _6-keystone.sh_, use the following command without arguments: <br><br> _**bash necos/bare-metal/controller/6-keystone.sh**_ <br>

To keep it easy, the scripts are enumerated. You just need to follow the order. Another detail is that the default password to all the services is _'devstack'_. <br>
The first step is to install and configure services on **controller node**.

### Controller node

We recommend a dedicated computer to be the controller node. However, one computer can be controller and another node (like compute, block-storage, ...) at the same time.

1. Execute _0-apt.sh_;
2. Execute _1-chrony.sh_. This install and configure a Network Time Protocol (NTP) to synchronize the nodes;
3. Execute _2-mariadb.sh_. This install a MySQL database and create a database user called _root_;
4. Execute _3-rabbitmq.sh_. This install and configure a message-queueing service, creating a user called _openstack_;
5. Execute _4-memcached.sh_;
6. Execute _5-etcd.sh_;
7. Execute _6-keystone.sh_;
8. Execute _7-glance.sh_;
9. Execute _8-nova.sh_;
10. Execute _9-neutron.sh_;
11. Execute _10-horizon.sh_. 