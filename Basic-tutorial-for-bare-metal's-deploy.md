## Introduction

Hello there. <br><br>
This is a little tutorial to deploy Openstack on bare-metal environment. We're using our scripts to install and configuring the required services to do that, including Openstack Services. First of all, we'll give you an overview about the environment to be deployed.

## Overview

To create our scripts, we used the Openstack documentation, specifically an installation guide that can be found [here](https://docs.openstack.org/install-guide/). In this guide, you can understand how Openstack works and how to deploy a minimal Openstack environment (only essential services with basic configuration to get a functional environment). Our goal is to make this installation easier and faster by using scripts. <br><br>
Because we use the official installation guide, using our scripts and our tutorial you'll be able to install the following Openstack services: <br>

* Identity Service (Keystone);
* Image Service (Glance);
* Compute Service (Nova);
* Network Service (Neutron).