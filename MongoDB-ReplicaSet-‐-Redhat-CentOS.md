# MongoDB Replica Set Setup on Rocky Linux

## Overview
This guide provides step-by-step instructions to set up a MongoDB replica set on Rocky Linux. A replica set is a group of MongoDB servers that maintain the same data set, providing redundancy and high availability.

## Prerequisites
- **Rocky Linux 8** or later installed.
- **MongoDB 4.2** or later installed on all nodes.
- **Sudo access** on all servers.
- **Firewall ports** configured (default port: 27017).

## Architecture Diagram
![MongoDB Replica Set Diagram](insert-diagram-url-here)

## Step 1: Install MongoDB
1. **Add MongoDB Repository**  
   Open a terminal and create a MongoDB repo file:
   ```bash
   sudo nano /etc/yum.repos.d/mongodb-org-4.2.repo

    ```bash
  [mongodb-org-4.2]
  name=MongoDB Repository
  baseurl=https://repo.mongodb.org/yum/redhat/8/mongodb-org/4.2/x86_64/
  gpgcheck=1
  enabled=1
  gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
   ```bash

2. **Install MongoDB**
   Run the following command:

   ```bash
  sudo dnf install -y mongodb-org
   ```bash