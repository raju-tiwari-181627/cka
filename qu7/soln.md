#first you have to drain all the pod from the master/ controlplane

kubectl drain -----master-node-name---- 


kubectl get node


#ssh to the master 



##add the latest version/required version repo

echo 'deb [signed-by=/etc/apt/trusted.gpg.d/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list


#then , 

sudo apt-get ypdate 

sudo apt-mark unhold kubeadm kubelet kubectl


# Check available versions first
apt-cache madison kubeadm


## then install 

sudo apt-get install -y kubeadm=your-version kubelet=your-version kubectl=your-version

sudo apt-mark hold kubeadm kubelet kubectl


# make control plane ready by uncordon 

kubectl uncordon  -----master-node-name----


### repeat the process for worker node
