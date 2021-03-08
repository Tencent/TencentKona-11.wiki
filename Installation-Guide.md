## Installation Tencent Kona

Get Tencent Kona binary from [Releases](https://github.com/Tencent/TencentKona-11/releases), e.g. TencentKona11.0.9.1.b1.tgz
```
cd <Install_Path>
tar -zxvf TencentKona11.0.9.1.b1.tgz
export JAVA_HOME=<Install_Path>/TencentKona11.0.9.1.b1
export PATH=${JAVA_HOME}/bin:$PATH
```

### Verify Tencent Kona Version
The output of java -version should like:
```
bash#> java -version
openjdk version "11.0.9.1-ga" 2020-11-04
OpenJDK Runtime Environment TencentKonaJDK (build 11.0.9.1-ga+1)
OpenJDK 64-Bit Server VM TencentKonaJDK (build 11.0.9.1-ga+1, mixed mode)
```