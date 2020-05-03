## Now that you have a device tree for your device, it's time to build a TWRP recovery image

### Install Repo, a Python tool by Google
_Guide extracted from source.android.com_

* Make sure that you have a bin/ directory in your home directory and that it's included in your path:

`mkdir ~/bin`

`PATH=~/bin:$PATH`

* Download the Repo Launcher and ensure that it's executable:

`curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo`

`chmod a+x ~/bin/repo`

### Clone minimal TWRP environment
* Follow the instruction in this page

`https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni`

Remember to clone the correct version of TWRP based on what Android version your phone have! If you phone have Android 8.0, clone twrp-8.0 branch

### Move device tree to TWRP sources
* Copy `brand/` folder to `device/` folder in TWRP sources, so you will have `device/brand/codename`

### Building
* Open a terminal with the current dir pointing to TWRP sources root
* Then type `. build/envsetup.sh` to initialize the environment
* After that, type `lunch omni_codename-eng`, where codename is the codename of your phone
* If that is successful, type `mka recoveryimage` to build the recovery
* If also that is successful, congratulation!
* Go to `out/target/product/codename/` (codename is your device codename) and you will find your recovery.img

Go to Flashing the recovery