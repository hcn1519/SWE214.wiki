## Install Java

We need Java 8 for this project. Unfortunately, `Openjdk 8` installed by home brew does not support arm64. So, we need to install it through different [source](https://stackoverflow.com/a/73843488/5130783).

```shell
brew tap homebrew/cask-versions
brew install --cask zulu8
```

You should add `JAVA_HOME` environment variable in `~/.zshrc`

```
export JAVA_HOME=`/usr/libexec/java_home -v 1.8`
source ~/.zshrc
```

Check everything works.

```
echo $JAVA_HOME # /Library/Java/JavaVirtualMachines/temurin-8.jdk/Contents/Home
java -version # openjdk version "1.8.0_372"
```

## Install maven

In the project `pom.yml` it specifies version of maven to `3.6.1`, but it is fine to use latest mvn 3(`3.9.5`). Maven does not keep all old version, so it is not easy to install `3.6.1`.

```shell
brew install mvn
```

## Install project dependency through maven

```shell
cd /DECALab1-Soot
mvn clean install
```

## IDE Setup

If you are using IntelliJ IDEA, go to the Project Structure(`cmd + ;`) and change both SDK and Language Level to Java 8
<img width="1136" alt="Screenshot 2023-10-15 at 9 10 49 PM" src="https://github.com/hcn1519/SWE214/assets/13018877/6ba3ae8d-83ea-4bcb-84e5-4c342f00f308">

