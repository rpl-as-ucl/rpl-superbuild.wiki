# Support
- Ubuntu 16.04LTS and 18.04LTS
- ROS Kinetic and Melodic

# Installation Instructions
## Basic Setup: git, cmake

1. Install basic GIT and cmake packages:<br>
`sudo apt-get install git cmake cmake-curses-gui`

2. Configure GIT, with your own credentials:<br>
`git config --global user.name "Dimitrios Kanoulas"`<br>
`git config --global user.email "dimitrios.kanoulas@example.com"`<br>
`git config --global color.pager true`<br>
`git config --global color.ui auto`

3. Create new SSH key (public/private rsa key pair), with your own credentials:<br>
`ssh-keygen -t rsa -C "dimitrios.kanoulas@example.com`

4. Add RSA identity to the authentication agent:<br>
`ssh-add`<br>
`cat ~/.ssh/id_rsa.pub`

5. Add the extracted ssh-rsa key into your host ssh keys, e.g. for github in github-keys (https://github.com/settings/keys).

## RPL Superbuild Download