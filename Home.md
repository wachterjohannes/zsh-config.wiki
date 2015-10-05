`brew list`

```
ant		ditaa		go		openssl		spidermonkey
autoconf	erlang		graphviz	pandoc		swig
automake	fcgi		htop-osx	pandoc-citeproc	tree
awk		fcgiwrap	icu4c		pcre		unixodbc
bash-completion	fish		jpeg		php56		unrar
bazaar		flow		libffi		php56-xdebug	v8
bibtexconv	fontconfig	libgit2		php56-zmq	wget
boost		fortune		libpng		phpmyadmin	wxkicad
brew-cask	freetype	libtiff		phpunit		wxmac
bsdmake		gdbm		mackup		pixman		z
cabextract	gettext		mongodb		pkg-config	zeromq
cairo		git		mysql		postgresql	zlib
cmake		glew		nginx		rar		zsh
couchdb		glib		node		readline
cowsay		gmp		nspr		sl
```

`cat .zshrc`

```
ZSHCONFIG_PATH=~/Development/private/zsh-config/

# export DYLD_INSERT_LIBRARIES=/usr/local/lib/librsync.dylib:$DYLD_INSERT_LIBRARIES

. `brew --prefix`/etc/profile.d/z.sh

export GOPATH=$HOME/Go

PATH="/usr/local/sbin:/usr/texbin:$GOPATH/bin:$PATH"
source ~/Development/private/zsh-config/zshrc.zsh
export PATH="$(brew --prefix homebrew/php/php56)/sbin:$PATH"
PHP_AUTOCONF="/usr/local/bin/autoconf"
source ~/.bash_aliases

export EDITOR=nano

# riak needs big ulimit
# sudo launchctl limit maxfiles 400000 unlimited
# ulimit -n 65000


# added by travis gem
[ -f /Users/johannes/.travis/travis.sh ] && source /Users/johannes/.travis/travis.sh
```
