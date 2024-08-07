## Install Flutter
```
wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.24.0-stable.tar.xz
sudo tar xf flutter_linux_3.24.0-stable.tar.xz -C /usr/local

echo 'export PATH="$PATH:/usr/local/flutter/bin"' >> ~/.bashrc
source ~/.bashrc

flutter doctor
```

## Install Android Studio
```
sudo apt-get update
sudo apt-get install -y wget unzip openjdk-11-jdk

wget https://redirector.gvt1.com/edgedl/android/studio/ide-zips/2023.1.1.19/android-studio-2023.1.1.19-linux.tar.gz
sudo tar -xzf android-studio-2023.1.1.19-linux.tar.gz -C /usr/local
sudo ln -s /usr/local/android-studio/bin/studio.sh /usr/local/bin/android-studio
```

## Android SD CLI Tools
```
wget https://dl.google.com/android/repository/commandlinetools-linux-9477386_latest.zip

mkdir -p ~/Android/Sdk/cmdline-tools
unzip commandlinetools-linux-9477386_latest.zip -d ~/Android/Sdk/cmdline-tools
mv ~/Android/Sdk/cmdline-tools/cmdline-tools ~/Android/Sdk/cmdline-tools/latest

echo 'export ANDROID_SDK_ROOT=$HOME/Android/Sdk/cmdline-tools/latest' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_SDK_ROOT/bin' >> ~/.bashrc
source ~/.bashrc
```

## Install and accept Android stuff
```
yes | sdkmanager --licenses
sdkmanager "platform-tools" "platforms;android-34" "build-tools;34.0.0"

yes | sdkmanager --licenses
```

## Verify installation
```
flutter doctor
```