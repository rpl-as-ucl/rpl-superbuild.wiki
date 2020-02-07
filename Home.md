# Support
- Ubuntu 16.04LTS and 18.04LTS
- ROS Kinetic and Melodic

# Installation Instructions
## Basic Setup: git, cmake

1. Install basic GIT and cmake packages:
```bash
sudo apt-get install git cmake cmake-curses-gui
```

2. Configure GIT, with your own credentials:
```bash
git config --global user.name "Dimitrios Kanoulas"
git config --global user.email "dimitrios.kanoulas@example.com"
git config --global color.pager true
git config --global color.ui auto
```

3. Create new SSH key (public/private rsa key pair), with your own credentials:
```bash
ssh-keygen -t rsa -C "dimitrios.kanoulas@example.com"
```

4. Add RSA identity to the authentication agent:
```bash
ssh-add
cat ~/.ssh/id_rsa.pub
```

5. Add the extracted ssh-rsa key into your host ssh keys, e.g. for github in github-keys (https://github.com/settings/keys).

6. Add the following to your ~/.baschrc:
```bash
parse_git_branch() {
     git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
export PS1="\u@\h \[\033[32m\]\w\[\033[33m\]\$(parse_git_branch)\[\033[00m\] $ "
```

## RPL Superbuild Download
1. Clone RPL superbuild:
```bash
git clone git@github.com:rpl-as-ucl/rpl-superbuild.git
```

2. Install the basic dependencies
```bash
cd rpl-superbuild
./scripts/basic_setup.sh
```

3. Add those, after adding your ROS version (kinetic,melodic) and the exact path to the robotology-setup.bash, into your **.bashrc** file (thus updating your ENV variables) and restart the terminal (or `source ~/.bashrc`):
```bash
. /opt/ros/ROS_VERSION/setup.bash
. /PATH/TO/robotology-setup.bash
```

4. Build the superbuild:
```bash
mkdir -p build
cd build
ccmake ..
```

5. Press 'c' (cmake configuration), put ON the projects that you would like to build, press 'c', 'c', 'g'

## Building Superbuild and Projects
1. Build the whole superbuild and install it if needed:
```bash
cd $ROBOTOLOGY_ROOT
cd build
make
make install
```

2. Build a sub-project in the superbuild and install it if needed:
```bash
cd $ROBOTOLOGY_ROOT
cd build
make SUB_PROJECT_NAME
cd $ROBOTOLOGY_ROOT/build/modules/module_a
make install
```
## Create New Project
When a new project is created:
1. A [new REPO](https://github.com/new) needs to be created, let's call it project_new.

2. Create a new file inside (use examples already there): rpl-superbuild/cmake folder named Buildproject_new.cmake

3. Modify the project CMakeLists.txt file in the superbuild projects folder by adding the line:<br>
```bash
# Compile project_x
find_or_build_package_with_tag(project_X OFF)
```

4. Add the required hashtag for dependency or modules in the cmake/ProjectsTags.cmake file for the build.

5. Commit the changes:
```bash
git add cmake/Buildproject_new.cmake
git add projects/project_new_PROJECT_NAME/CMakeLists.txt
git commit -m "Added project_new to the project_new_PROJECT_NAME"
git push origin master
```
# Key update (sudo apt-get update)
If you get any:
```bash
W: GPG error: http://packages.ros.org/ros/ubuntu xenial InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY F42ED6FBAB17C654
W: The repository 'http://packages.ros.org/ros/ubuntu xenial InRelease' is not signed.
N: Data from such a repository can't be authenticated and is therefore potentially dangerous to use.
N: See apt-secure(8) manpage for repository creation and user configuration details.
```
then
```bash
sudo -E apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key F42ED6FBAB17C654
```

# Install NVIDIA drivers on Ubuntu 16.04LTS
1. Open the Software Updater and enable Canonical Partners and Canonical Partners (Source Code)
2. In the Software Updater, go to Additional Driver and select the 384.130 driver