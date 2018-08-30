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