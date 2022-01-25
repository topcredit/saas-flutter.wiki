## Clone 代码


### Git（Fork）

```
https://fork.dev/
```

### 配置 拷贝 ssh 到 ~/.ssh/
ssh.zip 
解压密码：chenyue

### 配置 ssh config
code ~/.ssh/config
```
Host code.aliyun.com
IdentityFile ~/.ssh/id_rsa_new
```

### clone 下面代码
```
git@code.aliyun.com:Mexico2/mf_mexico.git
```

## 3、获取签名

证书指纹
```
keytool -v -list -keystore sign/keystore.jks -storepass $KEY_PASSWORD
```

密钥散列
```
keytool -exportcert -alias keystore -keystore sign/keystore.jks -storepass $KEY_PASSWORD | openssl sha1 -binary | openssl base64
```

## 4、Windows 特供

- 环境变量

```
C:\Python27\;C:\Python27\Scripts;%JAVA_HOME%\bin;.;C:\Program Files\ImageMagick-7.1.0-Q16-HDRI;%SystemRoot%\system32;%SystemRoot%;%SystemRoot%\System32\Wbem;%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\;C:\Program Files\Microsoft VS Code\bin;C:\Program Files\Git\cmd;%ANDROID_SDK_ROOT%\cmdline-tools\latest\bin;%FLUTTER%\bin;C:\Users\Administrator\AppData\Local\Fork\gitInstance\2.30.2\mingw64\bin;%FLUTTER%\bin\cache\dart-sdk\bin

ANDROID_SDK_ROOT=C:\sdk

FLUTTER=C:\flutter\flutter_windows_2.5.3-stable

```
- openjdk 11
```
https://adoptium.net/?variant=openjdk11
```
- magick
```
https://imagemagick.org/index.php
```