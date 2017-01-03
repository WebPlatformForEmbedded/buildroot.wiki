# Checkout
Make sure the following packages are installed:  

    sudo apt-get install build-essential git subversion cvs unzip whois ncurses-dev bc mercurial.  

Make sure you have access to all required repositories:
- buildroot-wpe
- web bridge
- cppsdk
- lib provision
- Netflix (if needed, we will use Netflix in this case)

Generate a public / private key pair, and copy the contents of the public key into GitHub. In your account menu (top right) select **Settings** and the SSH and GPG keys. Click on **New SSH key**, and paste the public key there. Click **Add SSH key**.  

Checkout the main repository:  

    git clone git://github.com/metrological/buildroot-wpe.git

Enter the repository directory, and show the configurations:  

    cd buildroot-wpe
    ls configs

Select a configuration to build:  

    make raspberrypi2_wpe_nf_yt_ml_defconfig

If needed, you can change the buildroot configuration:  

    make menuconfig

Build the code:  

    make