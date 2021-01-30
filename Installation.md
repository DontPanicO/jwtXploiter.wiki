### Introduction
Cloning the repository using git should be done only for developements purposes.
For everything else than contirbutions, you should download the release source code,
or the rpm package provided below.
N.B. A deb package is going to be released soon. Stay tuned for updates

### Install with rpm

- Download the rpm package:
  - wget http://andreatedeschi.uno/jwtxploiter/jwtxploiter-1.0-1.noarch.rpm

- Install the package:
  - sudo rpm --install jwtxploiter-1.0-1.noarch.rpm

### Install with dpkg

DEBIAN PACKAGE WILL BE RELEASED SOON.
IT WILL BE HOSTED ON THE SAME LOCATION OF THE RPM ONE.

### Clone the repo
THIS OPTION SHOULD BE AVOIDED IF YOU ARE NOT A CONTRIBUTOR!

- Clone:
  - git clone https://github.com/DontPanicO/jwtXploiter.git

- Run the installation script:
  - ./install.sh      (Install the script only for you user in $HOME/.local/bin)
  - ./install.sh all  (Install the script for all users in /usr/local/bin , requires root.)

Installation may miss requirements.txt step. After install.sh has run, check that.

### Windows Users

jwtXploiter is intended to run on linux machines, tests has been performed on debian and centOS. Since I have
no knowledge of windows operative system, the script has no windows "support". Anyway collaboration to debug
the script on windows systems are welcome.



