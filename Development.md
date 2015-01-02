# Overview

This document will outline how to setup a local development environment on OSX.  

## Software Dependencies

Homebrew is an easy way to install go on OSX.  Instructions on how to install Homebrew can be found at http://brew.sh/

Once you have homebrew installed, run the following to install go

```
brew install go
```

Add the following to your ~/.profile file.  GOPATH can be whatever folder you want to use for storing your go projects.  Make sure you create the directory also

```
export GOROOT=`go env GOROOT`
export GOPATH=/Users/jgarnett/Development/go
export PATH=$GOROOT/bin:$GOPATH/bin:$PATH
```

You also need to install mercurial so you can use go get.

```
brew install hg
```

## Install Go Dependencies

Be sure to open a new shell after setting up your ~/.profile

```
# Install godoc, which doesn't come with homebrew by default
go get golang.org/x/tools/cmd/godoc
go install golang.org/x/tools/cmd/godoc

# Install golint
go get github.com/golang/lint/golint

# Install godep
go get github.com/tools/godep
```

## Checkout and build project

This is assuming you are working directly against the main repository.  Please adjust for your own fork.

```
# Create directory for project
cd $GOPATH
mkdir -p src/github.com/joshgarnett

# Checkout project
git clone https://github.com/joshgarnett/sysminerd.git

# Install dependencies
cd sysminerd
godep restore

# Build
go build
```

## IDE Setup

SublimeText makes for an easy to use IDE.  The latest version can be downloaded at http://www.sublimetext.com/3 Afterwards follow the steps at https://packagecontrol.io/installation to install Package Control, an addon, which makes it easy to install additional packages for SublimeText.

Go to SublimeText -> Preferences -> Package Control and select Package Control: Install Package from the menu.  The following packages are recommended.

* GoSublime - enables basic code completion and will automatically run go fmt on save
  * See https://github.com/DisposaBoy/GoSublime for a full list of features
* SublimeLinter - general purpose package for managing linters
  * Tools -> SublimeLinter -> Lint Mode -> Load/save is recommended
* SublimeLinter-contrib-golint - automatically run golint on save
* SublimeLinter-contrib-govet - automatically run go vet on save

After installing the packages, you shouldn't need to restart SublimeText, but you may see some oddities until you do.

## Vagrant Testing

A Vagrantfile is including in the repository, which sets up a VM for testing sysminerd on Ubuntu 14.04.  For those who haven't used Vagrant before, it is a great tool for automating the setup of development environments.  The latest download can be found at https://www.vagrantup.com/downloads.html Vagrant also depends on VirtualBox, which can be found at https://www.virtualbox.org/wiki/Downloads

Starting up a VM for testing is as easy as running vagrant up in the project folder.  Full example:

```
# provision VM
vagrant up

# connect to VM
vagrant ssh

# build sysminerd
cd go/src/github.com/joshgarnett/sysminerd
go build
```

Note: Builds created from OSX will not run on Ubuntu.  You'll need to build it in the VM for testing.  

The VM should setup all of the dependencies needed and has graphite running for viewing collected metrics.  The VM graphite install can be accessed by opening http://192.168.33.50/ in your browser.
