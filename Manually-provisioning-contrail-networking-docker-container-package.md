### Table of Contents 

1.   [Topology](https://github.com/Juniper/contrail-server-manager/wiki/Manually-provisioning-contrail-networking-docker-container-package#topology)
2.   [Manual steps to deploy Contrail containers](https://github.com/Juniper/contrail-server-manager/wiki/Manually-provisioning-contrail-networking-docker-container-package#manual-steps-to-deploy-contrail-containers)
2.  [Manual steps to provision vrouter in the compute node](https://github.com/Juniper/contrail-server-manager/wiki/Manually-provisioning-contrail-networking-docker-container-package#manual-steps-to-provision-vrouter-in-the-compute-node)
3.  [Manual steps to provision neutron-plugin in the Openstack node](https://github.com/Juniper/contrail-server-manager/wiki/Manually-provisioning-contrail-networking-docker-container-package#manual-steps-to-provision-neutron-plugin-in-the-openstack-node-where-neutron-server-is-running)
4.  [Appendix](https://github.com/Juniper/contrail-server-manager/wiki/Manually-provisioning-contrail-networking-docker-container-package#appendix)

## Topology

![](https://github.com/Juniper/contrail-charms/blob/master/specs/Screen%20Shot%202017-04-18%20at%201.15.57%20PM.png)

##  Manual steps to deploy Contrail containers
The following are the steps to manually provision the contrail networking docker container package
You need to be in the 'root' user mode to perform the steps given below

 1. Install the docker-engine package. You can follow the steps given in the following page.

     Ubuntu:  
         https://docs.docker.com/engine/installation/linux/ubuntu/#install-using-the-repository  

     Redhat:  
         https://docs.docker.com/engine/installation/linux/rhel/  

  2. contrail-networking-docker_4.0.0.0-3056.tgz contains contrail-docker-images_4.0.0.0-3056.tgz.   
     Get the   controller, analytics and analyticsdb container packages by untar'ing the 
    contrail-docker-images_4.0.0.0-3056.tgz

    tar -xzvf contrail-docker-images_4.0.0.0-3056.tgz
   
    You will get the below files after untar'ing

    contrail-controller-u14.04-4.0.0.0-3056.tar.gz 
    contrail-analytics-u14.04-4.0.0.0-3056.tar.gz 
    contrail-analyticsdb-u14.04-4.0.0.0-3056.tar.gz

  3. Load the docker image
    
    docker load -i /root/contrail-controller-u14.04-4.0.0.0-3056.tar.gz
    docker load -i /root/contrail-analytics-u14.04-4.0.0.0-3056.tar.gz 
    docker load -i /root/contrail-analyticsdb-u14.04-4.0.0.0-3056.tar.gz  

  4. Create the /etc/contrailctl directory and and configure the following files

    /etc/contrailctl/controller.conf
    /etc/contrailctl/analytics.conf
    /etc/contrailctl/analyticsdb.conf

## controller.conf sample (This is sample with 3 controller instance HA)

    [GLOBAL]
    cloud_orchestrator = openstack
    controller_list = ["192.168.1.252","192.168.1.253","192.168.1.254"]
    analytics_list  = ["192.168.1.252","192.168.1.253","192.168.1.254"]
    [KEYSTONE]
    ip = 172.16.70.30
    admin_password = contrail123

The full controller.conf sample is here: [controller.conf full sample](https://github.com/Juniper/contrail-docker/blob/master/tools/python-contrailctl/examples/configs/controller.conf)

## analytics.conf sample (This is sample with 3 analytics instance HA)

    [GLOBAL]
    cloud_orchestrator = openstack
    controller_list  = ["192.168.1.252","192.168.1.253","192.168.1.254"]
    analytics_list   = ["192.168.1.252","192.168.1.253","192.168.1.254"]
    analyticsdb_list = ["192.168.1.252","192.168.1.253","192.168.1.254"]
    [KEYSTONE]
    ip = 172.16.70.30
    admin_password = contrail123

The full analytics.conf sample is here: [analytics.conf full sample](https://github.com/Juniper/contrail-docker/blob/master/tools/python-contrailctl/examples/configs/analytics.conf)
## analyticsdb.conf sample (This is sample with 3 analyticsdb instance HA)

    [GLOBAL]
    cloud_orchestrator = openstack
    controller_list = ["192.168.1.252","192.168.1.253","192.168.1.254"]
    analyticsdb_list = ["192.168.1.252","192.168.1.253","192.168.1.254"]
    analytics_list = ["192.168.1.252","192.168.1.253","192.168.1.254"]
    [KEYSTONE]
    ip = 172.16.70.30
    admin_password = contrail123

The full analyticsdb.conf sample is here: [analyticsdb.conf full sample](https://github.com/Juniper/contrail-docker/blob/master/tools/python-contrailctl/examples/configs/analyticsdb.conf)

  5. Run the docker image

    docker run --net=host --cap-add=AUDIT_WRITE --privileged --env='CLOUD_ORCHESTRATOR=openstack' --name=contrail-controller --volume=/etc/contrailctl:/etc/contrailctl -itd <docker_image_id>

    docker run --net=host --cap-add=AUDIT_WRITE --privileged --env='CLOUD_ORCHESTRATOR=openstack' --name=contrail-analytics --volume=/etc/contrailctl:/etc/contrailctl -itd <docker_image_id>

    docker run --net=host --cap-add=AUDIT_WRITE --privileged --env='CLOUD_ORCHESTRATOR=openstack' --name=contrail-analyticsdb --volume=/etc/contrailctl:/etc/contrailctl -itd <docker_image_id>

Command for listing docker image : docker images

  6. Check if the containers are running
    Issue the 'docker ps' command

    root@host05:/etc/contrailctl# docker ps
    CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               
    NAMES
    f7cee96eb387        0a3a117841b6        "/bin/sh -c /entrypoi"   5 seconds ago       Up 4 seconds                            
    contrail-controller
    a71e918cf808        5fe9d6c6bc88        "/bin/sh -c /entrypoi"   45 seconds ago      Up 45 seconds                           
    contrail-analytics
    7429bc460e75        c2361c35bb56        "/bin/sh -c /entrypoi"   55 seconds ago      Up 54 seconds                           
    contrail-analyticsdb

## Manual steps to provision vrouter in the compute node
  1. The following packages needs to be installed first

    Ubuntu:
        apt-get install contrail-vrouter-dkms
        apt-get install contrail-vrouter-agent
        apt-get install contrail-utils
        apt-get install contrail-vrouter-common
        apt-get install contrail-vrouter-init
        apt-get install contrail-nodemgr

    Redhat:
        yum -y install contrail-vrouter-common

  2. Run the 'contrail-compute-setup' command as given in the link to provision vrouter-kernel mode successfully: [contrail-compute-setup command](https://github.com/Juniper/contrail-controller/tree/master/src/vnsw/provisioning)

  3. Reboot the node
    
    reboot

##  Manual steps to provision neutron-plugin in the Openstack node (where neutron-server is running)

    1. Install Contrail Neutron plugin packages
       Ubuntu:  
           apt-get install neutron-plugin-contrail  

       Redhat:
           yum -y install neutron-plugin-contrail python-contrail contrail-heat python-neutron-lbaas

  2. Configure the /etc/default/neutron-server configuration file with the following

    NEUTRON_PLUGIN_CONFIG="/etc/neutron/plugins/opencontrail/ContrailPlugin.ini"

  3. Configure the /etc/neutron/plugins/opencontrail/ContrailPlugin.ini (sample one below)

    [APISERVER]
    #Put the lb server ip
    api_server_ip = 192.168.1.16
    api_server_port = 8082
    multi_tenancy = True

    [KEYSTONE]
    admin_user = admin
    admin_password = password
    admin_tenant_name = admin
    auth_url = http://192.168.1.241:5000/v2.0

    [keystone_authtoken]
    #Specify keystone vip here
    auth_host = 192.168.1.241
    auth_port = 5000
    auth_protocol = http
    admin_user = admin
    admin_password = password
    admin_tenant_name = admin

  3. Restart the neutron-server

    service neutron-server restart

# Appendix

# Making changes to the configuration when the docker containers are already running
After making changes in the /etc/contrailctl/*.conf files, issue the below command for the configuration changes to take effect

    if controller.conf file is modified, issue the command
    /usr/bin/docker exec contrail-controller contrailctl config sync -c controller -F
   
    if analytics.conf file is modified, issue the command
    /usr/bin/docker exec contrail-analytics contrailctl config sync -c analytics -F 
 
    if analyticsdb.conf file is modified, issue the command
    /usr/bin/docker exec contrail-analyticsdb contrailctl config sync -c analyticsdb -F