Goal: To test cappuccino git master without install cappuccino tool chain and potentially breaking an existing installation of the tool chain. 

What has to happen is that narwhal and all required packages need to be installed in a separate directory, modify the PATH variable and then you can install cappuccino into that narwhal installation.

```bash
## create directory for a new installation of narwhal. This can be any new directory.
mkdir ~/.narwhal
cd ~/.narwhal
git clone git://github.com/280north/narwhal.git
cd narwhal/

## add the new narwhal bin to the front of the command path.
export PATH=$(pwd)/bin:$PATH

## if using bash, the various commands might still be hashed (e.g. which jake), reset the command hash
hash -r

## check that tusk is now coming from the local installation. Should be ~/.narwhal/narwhal/bin/tusk
which tusk

## install necessary tools for building cappuccino
tusk install jake
tusk install browserjs
tusk install shrinksafe

## clone cappuccino and install it into the local narwhal installation
cd ~/gitrepos
git clone https://github.com/280north/cappuccino.git
cd cappuccino

## install cappuccino as tusk package into the local directory.
jake install 

## OJTest to run the cappuccino tests. Needs to be installed after cappuccino (objective-j dependency)
tusk install https://github.com/280north/OJTest/zipball/latest

## run all the tests
jake test
```

Now you can modify the tests and the cappuccino codebase:

```bash
## make some modification
emacs AppKit/CoreGraphics/CGGradient.j

## reinstall the new code
jake install

## test the new code
ojtest Tests/AppKit/CGGradientTest.j
```

Rinse and repeat.
