### Install docker
Mac: [https://docs.docker.com/desktop/install/mac-install/](https://docs.docker.com/desktop/install/mac-install/)

### Install Git and OpenSSL 
Ref: [https://mac.install.guide/homebrew/index.html](https://mac.install.guide/homebrew/index.html)


Open Terminal.app:<br>
- Applications > Utilities > Terminal

Copy & Paste the following commands into the _Terminal_ application<br>

``` 

# Install Homebrew. This may take 15 minute
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
(echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> ~/.bash_profile
eval "$(/opt/homebrew/bin/brew shellenv)"
  
# Install OpenSSL
brew install openssl@1.1
brew link --force openssl@1.1
echo 'export PATH="/opt/homebrew/opt/openssl@1.1/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Install Git
brew install git

# Install wget
brew install wget
```

### Grant Privileges
Apple requires that you give both _Terminal_ and _Docker_ privileges to run.

System Preference > Privacy & Security > Files & Folders <br>

Grant both _Terminal_ and _Docker_ access. 

***You may have to run the program once to have these options become available.<br>


Most errors in installation are predominantly derived from permission errors. 
<img width="717" alt="security" src="https://user-images.githubusercontent.com/8246436/222874431-d45e214d-b06a-4f21-848c-aaa55ba3a5bc.png">


# Start Clinical Document
<span style="color:red">Initialization may take an additional 30 minutes as we need to install the images from docker hub.docker.com</span>

start.command > Right Click > Open 
<img width="1149" alt="start" src="https://user-images.githubusercontent.com/8246436/222874447-ea7b76fe-5f46-4263-a805-7f12c52c9a90.png">


The computer's password is required to install dependencies, and for https. 
```commandline
The computer's password is required for OpenSSL Installation:
==> Checking for `sudo` access (which may request your password)...
Password:
...
```

A 256-bit encryption key is required to start the database. This is a 64 hexadecimal character string comprised of numbers and lowercase letters (a-f).<br>
<p>Save the encryption key as this cannot be restored, and is required to access the database</p>

```commandline
Randomly Generated (256-bit) Encryption Keys:
3ae85b65fec77544fc6d8ce901b1afeb5f033b7380a3f61b6690f6adaefeaaff
68fc768343dca7b19a9c50679386ae9a8d2243caf751866686a561d49455a80a
746aac782a070ad0d9bf9b2f58e51e4381450b5196641e60b7c8668023a121ac
eddbd0f75f74b6bb7380903dcdd7ffca75587db539609b4442d798d2b0076d26

Enter Encryption Key: (64 Hexadecimal; lower case letters [a-f] and numbers allowed):
```
<span style="color:red">Wait an additional 30 minutes. The program will download from docker hub https://hub.docker.com/repositories/andrewlimmer. </span>
