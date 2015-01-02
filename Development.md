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