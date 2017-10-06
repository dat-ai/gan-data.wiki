This notes will go through steps to install react native for Android phone.

System Requirement(s):
* Ubuntu 16.04

### Install Node.js

```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

```
# To compile and install native addons from npm you may also need to install build tools:
sudo apt-get install -y build-essential
```

### Install React Native
```
sudo npm install -g create-react-native-app
```

Test your installation
```
npm -v
node -v
```

### Create your first React Native App for Android on Linux


#### Install Java SDK 8.0 or newer
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get install openjdk-8-jdk
```

#### Install Android Studio with Custom Setup
https://facebook.github.io/react-native/releases/next/docs/getting-started.html#content

* Install SDK Manager Android 6.0
* Update `$HOME/.bashrc`
```
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/platform-tools
```
* Create new AVD device with Android 23 (follow tutorial on website)
If KVM is supported, run:
```
sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils
```

* Launch Virtual Android Emulator

* From terminal:
```
cd /path/to/store/your/projects/
react-native init AwesomeProject
cd AwesomeProject
react-native run-android
```

