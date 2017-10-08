# Welcome to the 276-Project wiki!

# Getting Started:

### Install Ubuntu >= 16.04.

### Setup .bashrc:

Open the file ~/.bashrc in your favorite editor (i.e. in terminal: sudo vim ~/.bashrc

At the bottom, append this:

    parse_git_branch() {

        git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'

    }

    function prompt {
      local GREEN="\[\033[0;32m\]"
      local PURPLE="\[\033[0;35m\]"
      local CYAN="\[\033[0;36m\]"
      local RESETCOLOR="\[\e[00m\]"

      export PS1="\n$CYAN\u $PURPLE@$GREEN\w$PURPLE\$(parse_git_branch)$GREEN\$ $RESETCOLOR"
      export PS2=" | → $RESETCOLOR"
    }

    prompt

### Install Ruby!

    sudo apt-get update
    sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev nodejs
    cd
    git clone https://github.com/rbenv/rbenv.git ~/.rbenv
    echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
    echo 'eval "$(rbenv init -)"' >> ~/.bashrc
    exec $SHELL

    git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
    echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
    exec $SHELL

    rbenv install 2.4.0
    rbenv global 2.4.0
    ruby -v


### Install Bundler

    gem install bundler

### Set up git

    git config --global color.ui true
    git config --global user.name "GITHUB USERNAME"
    git config --global user.email "THE_EMAIL_USED@GITHUB.com"
    ssh-keygen -t rsa -b 4096 -C "THE_EMAIL_USED@GITHUB.com"



