Welcome to the go-php wiki!

Ubuntu
apt-get install -yy php7* libphp7*

add to each go file:
```
// #cgo CFLAGS: -I/usr/include/php/20151012 -Iinclude/php7 -Isrc/php7
// #cgo CFLAGS: -I/usr/include/php/20151012/main -I/usr/include/php/20151012/Zend
// #cgo CFLAGS: -I/usr/include/php/20151012/TSRM -I/usr/include/php/20151012/ext -I/usr/include/php/20151012/ext/date/lib
// #cgo LDFLAGS: -lphp7.0
```