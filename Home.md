Download Go at https://golang.org/dl/ and install.

$ sudo vim /etc/profile
// Add
export PATH=$PATH:/usr/local/go/bin

// Confirm go version:
$go version
go version go1.14.3 darwin/amd64

$ brew --version
Homebrew 2.2.9
Homebrew/homebrew-core (git revision 00f1f; last commit 2020-03-09)
Homebrew/homebrew-cask (git revision 6e969; last commit 2020-03-09)
$ brew update

$ brew tap ethereum/ethereum
$ brew install ethereum

$ geth version
Geth
Version: 1.9.14-stable
Architecture: amd64
Protocol Versions: [65 64 63]
Go Version: go1.14.2
Operating System: darwin
GOPATH=
GOROOT=/usr/local/Cellar/go/1.14.2_1/libexec
