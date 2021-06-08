Welcome to the android_recovery_realme_RMX2185 wiki!

```bash
# For this you need need at least 60 GB storage
# You need to download ~35GB of sources
# Downloading time depends on your Internet speed
# Compiling needs ~10GB and it may take 1 hour for somewhat powerful PC

# Setup build environment
sudo apt install aria2 bc bison build-essential clang curl flex gcc git libstdc++6 libssl-dev python rsync wget zip
sudo curl --create-dirs -L -o /usr/local/bin/repo -O -L https://storage.googleapis.com/git-repo-downloads/repo
sudo chmod a+rx /usr/local/bin/repo

mkdir ~/work
cd ~/work

# Sync sources
repo init --depth=1 -u git://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git -b twrp-10.0 -g default,-device,-mips,-darwin,-notdefault 
repo sync -j$(nproc --all)
git clone --depth=1 https://github.com/HemanthJabalpuri/android_recovery_realme_RMX2185 device/realme/RMX2185

# Building
source build/envsetup.sh
export ALLOW_MISSING_DEPENDENCIES=true
export LC_ALL="C"
lunch omni_${DEVICE}-eng
mka recoveryimage

# Get final img file
out/target/product/RMX2185/recovery.img
```