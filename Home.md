## Download OpenJDK 15
https://jdk.java.net/15/

## Download IntelliJ Idea
https://www.jetbrains.com/idea/download/

## Setting JAVA_HOME
https://github.com/zhamri/STIA1113-Programming1/wiki/JAVA_HOME

## How to install Java on Mac-OSX
https://mkyong.com/java/how-to-install-java-on-mac-osx/
```
% brew install openjdk@8
% sudo ln -sfn /usr/local/opt/openjdk@8/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-8.jdk
% ls -lsah /Library/Java/JavaVirtualMachines/
% echo 'export PATH="/usr/local/opt/openjdk@8/bin:$PATH"' >> ~/.zshrc
% source ~/.zshrc
```

## Notes:

#### Where is Java in macOS?
```
/Library/Java/JavaVirtualMachines/jdk-14.0.2.jdk/Contents/Home/bin
```

```
% ls /Library/Java/JavaVirtualMachines 
adoptopenjdk-8.jdk	jdk-11.0.8.jdk
adoptopenjdk-8.jre	jdk-14.0.2.jdk

% /usr/libexec/java_home 
/Library/Java/JavaVirtualMachines/jdk-14.0.2.jdk/Contents/Home

% ls /usr/local/Cellar/openjdk@11  
ls: /usr/local/Cellar/openjdk@11: No such file or directory
```