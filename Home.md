# Welcome to the ci-cd wiki!

## Description
This project is a Personal Development task. Main goals are to learn CI/CD and orchestration tools like: Jenkins, AWS CLI, Ansible. Plus: Zabbix monitoring and web server deployment.

## Tasks:
1. Jenkins job creates AWS instance
2. Asnible provision AWS instance with Tomcat and Zabbix agent
3. Jenkins job pull from git and compile java poject and pulls it to artifactory
4. Jenkins job take build from artifactory and push it to AWS instance
5. AWS instance should be monitored on Zabbix server

### Additional tasks:
1. Bring up local Virtual Box VMs with Vagrant

### Servers are need to be installed and provisioned:
1. Jenkins + artifactory plugin
2. Zabbix monitoring server
