# fetch-void
Installing
----------
Create the file `/etc/xbps.d/30-DataDestroyer7.conf` with the following content:
`repository=https://github.com/DataDestroyer7/fetch-void/releases/latest/download`

Lastly, install with:
'$ xbps-install -Su fetch'

Building
--------
Clone `void-packages` and bootstrap:
`$ git clone https://github.com/void-linux/void-packages`
`$ cd void-packages`
`$ ./xbps-src binary-bootstrap`

Clone this repository and copy the `ThemeChanger-void/srcpkgs/fetch` folder
into `void-packages/srcpkgs`, then run:
`$ ./xbps-src pkg fetch`

Lastly, install with:
`$ xbps-install -R hostdir/binpkgs fetch`
