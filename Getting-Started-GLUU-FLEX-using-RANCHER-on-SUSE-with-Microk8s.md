<!--- [Give the motivation for the guide, its scope, and its intended audience.] -->

# Introduction 

Gluu Flex is designed to support cloud-native deployments and it is a self-hosted software stack to enable your organization to build a world class digital identity platform to authenticate both people and software. 

With Helm charts available out of the box, Gluu Flex can handle the most demanding requirements for concurrency. Thanks to cloud native auto-scaling and zero downtime updates, you can build a robust, multi-datacenter topology. You can take advantage of new cloud databases like Amazon Aurora and Google Spanner. 

This guide focuses on setting-up (installation and configuration) of the Gluu Flex using Rancher on Suse (Linux in general).  This guide also covers details on securing a web application using Gluu Flex. To secure a web application, this guide uses the mod_auth_openidc Apache module to add Relying Party (RP) functionality to existing Apache reverse proxy. RP implements authentication flows from OpenID Connect specification.   

## Motivation 

The motivation behind this guide is to prepare detailed instructions for easy setup and understanding Gluu Flex. Following these instructions will quickly set up the environment and use it to secure a web application. 

## Scope 

This guide will cover the Gluu Flex installation using Rancher and demonstrate using it for securing a web application. 

## Audience 

This guide is intended as a quick start guide for the new users, it will help with easy setup and configuration of Gluu Flex using Rancher. This guide also covers securing a web application by using Gluu Flex which is an OpenID Connect Provider (OP). 

<!--- [Provide an overview of the minimum viable architecture with hints or guidance for upscaling to fully-supported, enterprise deployment.  Include relevant images.] -->

# Technical overview  

<!--- [Be sure to clearly state prerequisites for this guide.  Reference other documents to provide guidance where possible.  Include any special consideration notes.] -->

# Prerequisites 

<!--- [Provide step-by-step guide (provide console commands or focused screenshots) to installing the components of this solution, assuming the prerequisites are in place.  If it helps clarity, subdivide into sections for each component.] -->

# Installation 

## Rancher Marketplace

For this quick start we will use a [single node Kubernetes (microk8s)](https://rancher.com/docs/rancher/v2.6/en/installation/other-installation-methods/single-node-docker/). 

> For a more generic setup, you may use Rancher UI to deploy the setup. For more options please follow this [link](https://rancher.com/docs/rancher/v2.6/en/installation/). 


**Summary of steps**:

### Installation Requirements

1. Provision a Linux 4 CPU, 16 GB RAM, and 100GB SSD VM with ports `443` and `80` open. Save the VM IP address. For development environments, the VM can be set up using VMWare Workstation Player or VirtualBox with a desired SUSE version running inside the VM.

2. Install [snap](https://snapcraft.io/docs/installing-snap-on-opensuse) on SUSE. Snap is a software packaging and deployment system. This will be used to install Microk8s in the next step.

3. Install [Microk8s](https://microk8s.io/docs/getting-started).

    For example at the time of writing, the following steps install snap and microk8s on openSUSE 15.3

      ```bash

      # Be sure to change openSUSE_Leap_15.3 in the repository URL according with your system. E.g. for openSUSE 15.2 use openSUSE_Leap_15.2, for openSUSE Tumbleweed use openSUSE_Tumbleweed
      sudo zypper addrepo --refresh https://download.opensuse.org/repositories/system:/snappy/openSUSE_Leap_15.3 snappy

      # import repo's GPG key
      sudo zypper --gpg-auto-import-keys refresh

      # upgrade the package cache to include the new snappy repository
      sudo zypper dup --from snappy

      sudo zypper install snapd

      # source /etc/profile to have /snap/bin added to PATH
      source /etc/profile

      # enable and start the snapd service
      sudo systemctl enable --now snapd

      # If you're using Leap 15.3 and Tumbleweed, enable and start the snapd.apparmor service
      sudo systemctl enable --now snapd.apparmor

      # Install MicroK8s
      sudo snap install microk8s --classic --channel=1.21
      sudo usermod -a -G microk8s $USER
      sudo chown -f -R $USER ~/.kube
      su - $USER

      # check if it's running
      microk8s status --wait-ready
      microk8s kubectl get services
      ```

4. Enable Microk8s services `dns`, `storage`, `registry` and `ingress`.

   ```bash
   microk8s.enable dns registry ingress storage

   # set alias for microk8s kubectl
   sudo snap alias microk8s.kubectl kubectl

   # Place kube config in root location. This is for demo purposes only
   microk8s.config > ~/.kube/config
   ```

5. Install [Helm](https://helm.sh/docs/intro/install/). Run the command listed in the [snap section](https://helm.sh/docs/intro/install/#from-snap)

   ```bash
   sudo snap install helm --classic
   ```

6. Map the ip of your SUSE VM with domain `rancher.my.org` that we're using in `/etc/hosts`. For example, Run `sudo vim /etc/hosts` on the terminal and add the following mapping.
   
   ```
   .....
   3.65.27.95 rancher.my.org
   ```

### Rancher SSL Option Configuration

  ```
  Note: For security purposes, SSL/TLS is required when using Rancher. SSL secures all Rancher network communication, like when you login or interact with a cluster.

  A number of options are provided, some of which include;

  Option A: Default Rancher-generated Self-signed Certificate
  Option B: Bring Your Own Certificate, Self-signed
  Option C: Bring Your Own Certificate, Signed by a Recognized CA

  We are going to look at option B in this tutorial.

  For more details, please refer to the [official docs](https://rancher.com/docs/rancher/v2.6/en/installation/other-installation-methods/single-node-docker/)
  ```

  7. In this step, we generate our own CA signed certificate for our example domain `rancher.my.org`. The Rancher management server is designed to be secure by default and requires SSL/TLS configuration. 

      ```bash
      # namespace to install rancher in. this should always be `cattle-system`
      kubectl create ns cattle-system

      openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/CN=rancher.my.org/O=rancher.my.org"

      kubectl create secret tls secret --key tls.key --cert tls.crt -n cattle-system
      ```

  8. After generating the self signed certificate, follow these [instructions](https://rancher.com/docs/rancher/v2.6/en/installation/other-installation-methods/air-gap/install-rancher/#4-install-rancher) to install Rancher with Helm. Note the option `ingress.tls.source=secret` which shows configuration of certificates from files.

      For example, we run the following commands in this tutorial to install rancher. 

      ```bash
      # add repo that contains charts to install rancher
      helm repo add rancher-latest https://releases.rancher.com/server-charts/latest

      helm repo update

      # Finally, install rancher in the cluster. the name of the Rancher installation in the cattle-system namespace should always be rancher
      # here providing password `admin` for logging in to the rancher UI
      helm install rancher rancher-latest/rancher \
        --namespace cattle-system \
        --set hostname=rancher.my.org \
        --set bootstrapPassword=admin \
        --set ingress.tls.source=secret
      ```

      You can check to see if rancher was rolled out successfully or see the status of the deployment using the following commands.

      ```bash
      # The opertaion could take some little time for rancher to be rolled out
      kubectl -n cattle-system rollout status deploy/rancher
      
      # It should show the same count for DESIRED and AVAILABLE.
      kubectl -n cattle-system get deploy rancher
      ```

### Accessing the Rancher UI and Logging in.
  
9. After, go to the browser and open `https://rancher.my.org` that you already mapped to VM the IP in `/etc/hosts` Accept the terms& conditions and log in with the password `admin`. Next you'll see the Rancher home page with a list of existing clusters. By default, the name of the newly created cluster would be `local`. Navigate to that cluster to go to the dashboard.

### Installing Charts.

10. From the top-left menu expand `Apps` and click `charts`.

11. Install NGINX-Ingress 

    - Open a kubectl shell from the top right navigationl menue `>_`. 
    ```bash
    kubectl create ns ingress-nginx
    helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
    helm repo add stable https://charts.helm.sh/stable
    helm repo update
    helm install nginx ingress-nginx/ingress-nginx --namespace=ingress-nginx
    ```

12. [OPTIONAL; IF USING SQL] To install a quick setup with `MySQl` as the backend, you need to either provide the connection parameters to a fresh setup or follow the below instructions for a test setup :

    - Since Rancher UI currently doesn't have a `MySQL` chart. Hence, we will install it manually.
    - Open a kubectl shell from the top right navigationl menue `>_`. 
    - Run `helm repo add bitnami https://charts.bitnami.com/bitnami`
    - Run `helm repo update`
    - Run `kubectl create ns gluu`
    - Pass in a custom password for the database. Here we used `Test1234#`. The admin user will be left as `root`. Notice we are installing in the `gluu` namespace. Run `helm install my-release --set auth.rootPassword=Test1234#,auth.database=jans bitnami/mysql -n gluu`
    - Once mysql is up and running. Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
    - Click on `Install` on the right side of the window. 
    - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window.
    - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
    - only change `SQL database host uri` to `my-release-mysql.gluu.svc.cluster.local`, `SQL database username` to `root` and `SQL password` to the password you chose when you installed mysql. For us that would be `Test1234#`.
    - Click on the next section labeled `NGINX` and enable all the endpoints.
    - Enable Casa and the Admin UI. Navigate to Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes. 
    - You may also customize the settings for the Flex installation like. Specifically `Optional Services` from where you can enable different services like ClientApi and Jackrabbit.
    - Click on `Install` on the bottom right of the window

13. [OPTIONAL; IF USING OPENDJ]:
    - Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
    - Click on `Install` on the right side of the window. 
    - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window. Note that to install the app into a new namespace enter it's name in the Namespace field and select it.
    - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
    - Change the `Gluu Persistence backend` to `ldap` and `Enable installation of OpenDJ`.
    - Enable Casa and the Admin UI. Navigate to Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes.
    - You may also customize the settings for the Flex installation. Specifically `Optional Services` from where you can enable different services.
    - Click on `Install` on the bottom right of the window

14. NOTE: To enable `Casa` and `Admin Ui` after having deployed the first time, go to the rancher UI -> Apps -> Search for the gluu chart -> Upgrade -> Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes and click Update.

### Accessing the Setup.

The different gluu flex components like `casa`, `admin ui`, `scim`, `auth server`, etc can be viewed by navigating through the Rancher UI. Go to workloads and see the running pods, Go under service discovery and checkout the ingresses and services. All should be in a healthy and running state. 

15. In order to access the setup from a browser or another VM, we need to change the ingress class annotation from `kubernetes.io/ingress.class: nginx` to `kubernetes.io/ingress.class: public` E.g For the specific component you want to access publicly in the browser;
    - Navigate to through the rancher UI to `Service Discovery` -> `Ingresses`
    - Choose the name of the ingress for a component that points to a certain target / url e.g `gluu-nginx-ingress-fido2-configuration` for fido 
    - Click on the three dots in the top right corner 
    - Click on `Edit Yaml `
    - On line 6, change the `kubernetes.io/ingress.class` annotation value from `nginx` to `public`
    - Click `Save`.

16. In order to access the setup from a browser or another VM the ip of the SUSE vm need to get mapped inside `/etc/hosts` with the domain chosen for gluu. Make sure to remove the previous mapping done for your rancher ui access. 
   ```
   .....
   #3.65.27.95 rancher.my.org
   3.65.27.95 demoexample.gluu.org
   ```

17. Go to the browser and try accessing some gluus endpoints like `https://demoexample.gluu.org/.well-known/fido2-configuration` that we worked with in this example. You should get a similar response like the one below;

```{"version":"1.1","issuer":"https://demoexample.gluu.org","attestation":{"base_path":"https://demoexample.gluu.org/jans-fido2/restv1/attestation","options_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/attestation/options","result_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/attestation/result"},"assertion":{"base_path":"https://demoexample.gluu.org/jans-fido2/restv1/assertion","options_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/assertion/options","result_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/assertion/result"}}```

Kindly note that you can also access those endpoints via curl.

18. You can do the same for every ingress of each component that you want to access publicly from the browser. 
