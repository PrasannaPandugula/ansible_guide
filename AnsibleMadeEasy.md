Ansible is configuration management tool

It is used to manage configurations of multiple servers

Before these tools: applications are on on-perm servers(data centers, physical server 10GB) and system admin/team are responsible for upgrading packages, security patches, installation it become tough, later moved to cloud here num of services created increased to 10x and size of the servers got reduced by 10x(because of MicroService architecture configurations/computes become less)

Types of configuration management tools:

1. puppet

2. Ansible —- most devops/companies use ansible

3. chef

4. salt

Why Ansible play book:

1.Its a push mechanism model (suppose if u want to maintain 10 EC2 instances you can write scripts in ur machine and and push configuration to 10 EC2 instances ), Ex- puppet, etc..other tool maintain pull mechanism.

2.** Agent less model meaning you can write all servers into inventory file in our system and provide password less authentication, so that we can connect to instances easily.

if you take puppet its master-slave architecture, master puppet server for all of this 10 EC2 instances as slaves 1…10 similar to jenkins , then puppet can make change sin EC2 ..

So, in ansible the inventory file we just have to add the EC2 instance IP address or DNS

3 . Dynamic inventory: by making few config changes Ansible is cable of detecting inventory files and manage it

Ansible supports very good with windows and linux (it provides good modules for both)

Ansible uses YAML language its a global one no need to learn separately, if you take puppet we have to learn puppet lang .

we can write our own custom modules. Ex- installing load balancers or deleting load balancer you can share these modules to other companies using ansible galaxy.

Dis Adv of Ansible: 1. windows supports not that great then linux

2. Debugging mechanism need to improve

3. bit need to increase performance.

Interview Que:

which lan ansible using & have you created modules: ansible using python , but there was no requirement to write module, but when even it req i can do it.

Does ansible supports windows/linux ?

yes. for windows it uses protocol called win RM and linux is use SSH

why ansible or puppet vs ansible or chef vs ansible

does Ansible supports all cloud providers?

For ansible it does not matter about cloud provider or where our instance present , it only mattres Ansible required public IP address, SSH enabled to machine, is SSH for this machine allowed to access from ansible host or laptop.

===========================================================

Install Ansible:

sudo apt update — common cmd before installing any s/w

sudo apt install ansible -y

ansible —version

Note: to play with ansible you need min 2 servers

1. to communicate with other server need password less authentication

how?

source host - try ssh {private ip of target server cause both are in aws} permission denied

try - ssh-keygen [will generate both public and private key] [private key never share with anyone, always use public key for communication]

now, will talk to target server using above public key

in source server, run ssh-keygen it will generate both public and private key, copy public key here and go to target server run same command and goto authorized_keys paste copied public key.

- in source sever run ssh {ip_add} of target private ip address.. connection will establish.