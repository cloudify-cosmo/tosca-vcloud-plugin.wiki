# Create wagon file

### Prepare vitualenv
>virtualenv tosca

>source tosca/bin/activate

### Install wagon tool
> pip install wagon

### Update pip
> pip install pip --upgrade

### clone repo
>git clone  https://github.com/cloudify-cosmo/tosca-vcloud-plugin

### Create wagon file
> wagon create -s tosca-vcloud-plugin

The wagon file with extension *.wgn will be created.

**The wagon file is suitable for Ubuntu and Centos.**

# Install wagon file

### Copy wagon file to destination machine and install it:
> wagon install -s mywagon.wgn
