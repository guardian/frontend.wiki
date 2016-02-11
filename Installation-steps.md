# Manual Installation

Install each of the things listed below:

## Configuration files

You need 4 files on your machine.

* `/etc/gu/install_vars`
```
STAGE=DEV
```

* `~/.gu/frontend.properties`

	[frontend.properties](https://drive.google.com/a/guardian.co.uk/#search/frontend.properties) contains the content.

    Ask your team mates to share it with you if you don't get any results.

* `~/.aws/config`

```
[profile nextgen]
region = eu-west-1
```

* `~/.aws/credentials`

	Ask your team mate to create an account for you and securely send you the access key. For security, you must enable MFA - ask if you're not sure what this means.
```
[nextgen]
aws_access_key_id=[YOUR_AWS_ACCESS_KEY]
aws_secret_access_key=[YOUR_AWS_SECRET_ACCESS_KEY]
```

## [Homebrew](http://brew.sh/)

This is needed on Mac only:
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
## A JDK

Ubuntu: Java 8 is required, but only OpenJDK 7 is available in the official Ubuntu repo. Install Java 8 as below.

```bash
sudo apt-get purge openjdk*
sudo add-apt-repository -y ppa:webupd8team/java
sudo apt-get update
echo oracle-java8-installer shared/accepted-oracle-license-v1-1 select true | sudo /usr/bin/debconf-set-selections
sudo apt-get -y install oracle-java8-installer
```

Mac: Install from [Oracle web site](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## [Node.js](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)

Ubuntu:
```bash
curl -sL https://deb.nodesource.com/setup | sudo bash -
sudo apt-get install -y nodejs
```
Mac:
```bash
brew install node
```

## Grunt (build tool)

Ubuntu/Mac:
```
sudo npm -g install grunt-cli
```

## Ruby >= v1.9.x (use `ruby -v` to check if you have it installed)

Ubuntu:
```
sudo apt-get install ruby ruby-dev
```
## [Bundler](http://gembundler.com/)

Ubuntu/Mac:
```
sudo gem install bundler
```

## Xcode (if on a Mac, one of the Node modules requires it)

This is needed on Mac only:
https://itunes.apple.com/gb/app/xcode/id497799835

Xcode installs an old version of git `1.9.3`. If you need a newer version, you can run
```
brew install git
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bash_profile
```
Quit Terminal, relaunch it and check that `git --version` outputs `2.1.3` or newer.

## [libpng](http://libpng.org/pub/png/libpng.html)

Ubuntu:
```
sudo apt-get install libpng-dev
```
Mac:
```
brew install libpng
```

## The frontend code
Note: Remember to see [Troubleshooting](#troubleshooting) below if you have any issues.

```
git clone git@github.com:guardian/frontend.git

cd frontend
```

Install node dependencies:
```
npm install
```

Install additional dependencies:
```
bundle
make install
```

npm and bundle are also run by `install-dependencies.sh`.

If you get an error related to `node` try using a version of `node` <= `4.xx`. You can use [`nvm`](https://github.com/creationix/nvm) to set a node version per project.
```
brew install nvm
```

After this, you can compile the assets:
```
make compile
```