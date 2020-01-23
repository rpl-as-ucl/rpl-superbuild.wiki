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

6. Add the following to your ~/.baschrc:
```bash
parse_git_branch() {
     git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
export PS1="\u@\h \[\033[32m\]\w\[\033[33m\]\$(parse_git_branch)\[\033[00m\] $ "
```

## RPL Superbuild Download
1. Clone RPL superbuild<br>
`git clone git@github.com:rpl-as-ucl/rpl-superbuild.git`

2. Install the basic dependencies
`cd rpl-superbuild`<br>
`./scripts/basic_setup.sh`

3. Add those, after adding your ROS version (kinetic,melodic) and the exact path to the robotology-setup.bash, into your **.bashrc** file (thus updating your ENV variables) and restart the terminal (or `source ~/.bashrc`):<br>
```bash
. /opt/ros/ROS_VERSION/setup.bash
. /PATH/TO/robotology-setup.bash
```

4. Build the superbuild:
`mkdir -p build`<br>
`cd build`<br>
`ccmake ..`

5. Press 'c' (cmake configuration), put ON the projects that you would like to build, press 'c', 'c', 'g'

## Building Superbuild and Projects
1. Build the whole superbuild and install it if needed:<br>
`cd $ROBOTOLOGY_ROOT`<br>
`cd build`<br>
`make`<br>
`make install`

2. Build a sub-project in the superbuild and install it if needed:<br>
`cd $ROBOTOLOGY_ROOT`<br>
`cd build`<br>
`make SUB_PROJECT_NAME`<br>
`cd $ROBOTOLOGY_ROOT/build/modules/module_a`<br>
`make install`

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