# Docker_practise

## What is mean by Docker
Docker is containerization platform for developing, packaging, shipping and running application.

## Difference between container and Virtual machines 

Conatiners vs Virtual machines

1. Containers share the host operating system kernel, making them lighter and faster than VMs.
    VMs has itself OS and hypervisor, making them more resource-intensive.

2. Portability: Containers are designed to be portable and can run on any system with a compatible
                 host operating system.
    VMs are less portable as they need a compatible hypervisor to run.

3. Security: VMs provide a higher level of security as each VM has its own operating system
              and can be isolated from the host and other VMs.
   Containers provide less isolation, as they share the host operating system.


 ## What is docker demon 
 
 Docker demon is heart of docker , whenever you running docker cli command --> receveid by 
 docker demon --> they created docker image and containers  --> we can push to docker registery
