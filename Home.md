Kubernetes Quick Start
Kuberenetes! Kubernetes! Kubernetes!

I can show you simple way to install kubernetes in windows 10 using minikube installation methods

Step1: Install the chocolatey package manager in windows by using below link

Installation

That's it! All you need is choco.exe (that you get from the installation scripts) and you are good to go! No Visual…
chocolatey.org	
Step 2: Install kubectl using choco package manager

choco install kubernetes-cli

Verify version by using command : kubectl version

Step 3: If you attempt installation in laptop then we have to install minikube for running kubernetes cluster — single node

Download latest minikube.exe file and execute the installation

link : https://github.com/kubernetes/minikube/releases

Step 4: Start Minikube to create the cluster by downloading OS get installed on hypervisor ie., in Virtual box or

minikube start

This will start minikube with kubernetes cluster

Thats it finally you are done with Kubernetes installation.

Resources :

https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl
https://kubernetes.io/docs/setup/minikube/
https://chocolatey.org/install
https://github.com/kubernetes/minikube/releases
