PEZ.local.dev.environment.setup.md

# PEZ local development environment setup (OSX)

[Install and Configure Golang (with Homebrew)](#install-golang) (if not already installed)  
[Install and configure Wercker](#install-wercker)  

## Install and Configure Wercker <a id="install-golang"></a>

__Create an account on Wercker__

__Install virtualbox__

__Install boo2docker image to support local dev builds__

__Install Wercker CLI__

__Create local password for CLI on Wercker (if using Github to login to wercker)__

__Clone repo__

__Build locally__

```
$ wercker build
```

__Install Vagrant (optionally instead of virtualbox)__  

## Install and Configure Golang (with Homebrew) <a id="install-wercker"></a>

This is a basic set of instruction to install Go in your local development environment. Refer to:  [The Go Programming Language](https://golang.org/doc/#articles) for additional information.

Assumes you already have homebrew installed.

__Install Golang__  
````
$ brew install go
```

__Set your GOPATH environment variable__  

The GOPATH environment variable specifies the location of your workspace. It is likely the only environment variable you'll need to set when developing Go code.

To get started, create a workspace directory and set GOPATH accordingly. Your workspace can be located wherever you like, but we'll use `$ ~/code/go` in this document. Note that this must not be the same path as your Go installation.

```
$ mkdir $HOME/code/go
```
Update your `.bash_profile` or `.zshenv` depending on the shell your are using, to include the go environment variables
```
# Golang environment variables
export GOPATH=$HOME/code/go
export PATH=$PATH:GOPATH/bin
```

__Test your installation__

Check that Go is installed correctly by building a simple program, as follows.

Create a file named hello.go and put the following program in it:

```
package main

import "fmt"

func main() {
    fmt.Printf("hello, world\n")
}
```

Then run it with the go tool:

```
$ go run hello.go
hello, world
```

If you see the "hello, world" message then your Go installation is working.
