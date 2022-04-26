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

1. Provision a Linux 4 CPU, 16 GB RAM, and 50GB SSD VM with ports `443` and `80` open. Save the VM IP address. For development environments, the VM can be set up using VMWare Workstation Player or VirtualBox with a desired SUSE version running inside the VM.

2. Install [snap](https://snapcraft.io/docs/installing-snap-on-opensuse) on SUSE. Snap is a software packaging and deployment system. This will be used to install Microk8s in the next step.

3. Install [Microk8s](https://microk8s.io/docs/getting-started).

    For example at the time of writing, the following steps install snap and microk8s on openSUSE 15.3

      ```bash

      # Be sure to change openSUSE_Leap_15.3 in the repository URL according with your system. E.g. for openSUSE 15.2 use openSUSE_Leap_15.2, for openSUSE Tumbleweed use openSUSE_Tumbleweed
      sudo zypper addrepo --refresh https://download.opensuse.org/repositories/system:/snappy/openSUSE_Leap_15.3 snappy

      sudo zypper --gpg-auto-import-keys refresh

      sudo zypper install snapd

      sudo systemctl enable --now snapd

      # If you're using Tumbleweed also do:
      $ sudo systemctl enable --now snapd.apparmor

      # Install MicroK8s
      $ sudo snap install microk8s --classic --channel=1.23/stable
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

  We are going to look at aoption A and B in this tutorial.

  For more details, please refer to the [official docs](https://rancher.com/docs/rancher/v2.6/en/installation/other-installation-methods/single-node-docker/)
  ```

  **Option A**:

  - Single Node using Docker

  7. If you are installing Rancher in a development or testing environment where identity verification isn’t a concern, install Rancher using the self-signed certificate that it generates. This installation option omits the hassle of generating a certificate yourself. Log into your host, and use the command below to start a Rancher container:

    ```bash
    docker run -d --restart=unless-stopped \
      -p 80:80 -p 443:443 \
      --privileged \
      rancher/rancher:latest
    ```

  **Option B**:

  8. In this step, we generate our own CA signed certificate for our example domain `rancher.my.org`. The Rancher management server is designed to be secure by default and requires SSL/TLS configuration. 

      ```bash
      kubectl create ns cattle-system

      openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/CN=rancher.my.org/O=rancher.my.org"

      kubectl create secret tls secret --key tls.key --cert tls.crt -n cattle-system
      ```

  - Single Node using Docker

      After generating the self signed certificate on a Single Node Using Docker, proceed to install Rancher. For example the command we run is;

      ```bash
      docker run -d --restart=unless-stopped \
        -p 80:80 -p 443:443 \
        -v /<CERT_DIRECTORY>/<FULL_CHAIN.pem>:/etc/rancher/ssl/cert.pem \
        -v /<CERT_DIRECTORY>/<PRIVATE_KEY.pem>:/etc/rancher/ssl/key.pem \
        -v /<CERT_DIRECTORY>/<CA_CERTS.pem>:/etc/rancher/ssl/cacerts.pem \
        --privileged \
        rancher/rancher:latest
      ```

  - Using Helm

      After generating the self signed certificate, follow these [instructions](https://rancher.com/docs/rancher/v2.6/en/installation/other-installation-methods/air-gap/install-rancher/#4-install-rancher) to install Rancher with Helm. Note the option `ingress.tls.source=secret` which shows configuration of certificates from files.

      For example, we run the following commands in this tutorial to install rancher. 

      ```bash
      # add repo that contains charts to install rancher
      helm repo add rancher-latest https://releases.rancher.com/server-charts/latest

      # this fetches the latest version of rancher and saves in the pwd as a .tgz file. You can add --version=vx.x.x if you require a specific version
      helm fetch rancher-latest/rancher 

      # Next, render the rancher template with the options you would like to use to install the chart
      helm template rancher ./rancher-<VERSION>.tgz --output-dir . \
        --no-hooks \ # prevent files for Helm hooks from being generated
        --namespace cattle-system \
        --set hostname=rancher.my.org \
        --set ingress.tls.source=secret \
        --set useBundledSystemChart=true # Use the packaged Rancher system charts

      # Finally, install rancher in the cluster
      helm install rancher rancher-latest/rancher \
        --namespace cattle-system \
        --set hostname=rancher.my.org \
        --set bootstrapPassword=admin \
        --set ingress.tls.source=secret
      ```

      You can check to see if rancher was rolled out successfully or see the status of the deployment using the following commands.

      ```bash
      kubectl -n cattle-system rollout status deploy/rancher

      kubectl -n cattle-system get deploy rancher
      ```

### Accessing the Rancher UI and Logging in.
  
9. Follow the following steps to acccess the rancher UI in the browser.

    **Option A**:
    
    If you installed Rancher using the self-signed certificate that it generates, go to the browser and open `https://rancher.my.org` that you already mapped to the IP running SUSE in `/etc/hosts`

    **Option B**

    To use Microk8s ingress that we enabled in the earlier steps, add an ingress to get immediate access to the rancher UI. 

      ```
      cat << EOF | kubectl apply -f -
      apiVersion: networking.k8s.io/v1
      kind: Ingress
      metadata:
        name: rancher
        namespace: cattle-system
        annotations:
          kubernetes.io/ingress.class: public
          nginx.ingress.kubernetes.io/ssl-redirect: "false"
          nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
      spec:
        tls:
          - hosts:
              - "rancher.my.org"
            secretName: secret
        rules:
          - host: "rancher.my.org"
            http:
              paths:
                - path: /
                  pathType: Prefix
                  backend:
                    service:
                      name: rancher
                      port:
                        number: 80
      EOF
      ```

    After, go to the browser and open `https://rancher.my.org` that you already mapped to the IP running SUSE in `/etc/hosts`

10. Open https://rancher.my.org in a browser and log in with the username `admin` and the password you'll get after running a few provided commands when you access the UI. 
If you are logging into Rancher for the first time, you'll need to enter just the provided password. Rancher will then ask you to reset your current password.

11. Next you'll see the Rancher home page with a list of existing clusters. By default, the name of the newly created cluster would be `local`. Navigate to that cluster to go to the dashboard.

### Installing Charts.

12. From the top-left menu expand `Apps & Marketplace` and click `charts`.

13. [OPTIONAL; IF USING SQL] To install a quick setup with `MySQl` as the backend you need to either provide the connection parameters to a fresh setup or follow the below instructions for a test setup :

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
    - You may also customize the settings for the Flex installation. Specifically `Optional Services` from where you can enable different services.
    - Click on `Install` on the bottom right of the window

14. [OPTIONAL; IF USING OPENDJ]:
    - Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
    - Click on `Install` on the right side of the window. 
    - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window. Note that to install the app into a new namespace enter it's name in the Namespace field and select it.
    - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
    - Change the `Gluu Persistence backend` to `ldap` and `Enable installation of OpenDJ`.
    - You may also customize the settings for the Flex installation. Specifically `Optional Services` from where you can enable different services.
    - Click on `Install` on the bottom right of the window

### Accessing the Setup.

15. In order to access the setup from a browser or another VM, the ip of the SUSE vm need to get mapped inside `/etc/hosts` with the domain chosen for gluu. 
    - Go to the browser, open and log in to `https://demoexample.gluu.org` if it's the domain you used in the setup.
    - Try accessing some gluus endpoints like `https://demoexample.gluu.org/.well-known/openid-configuration`

<!--- [Demonstrate a key functionality (include console commands or focused screenshots).  Be detailed enough for reader to follow the steps.] -->

# Demonstration 

<!--- [Restate the motivation, summarize what was covered, suggest next steps.] -->

# Summary 
