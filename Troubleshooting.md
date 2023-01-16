Getting mongoose server connection errors?
make sure you've:
* configured your .env file to properly contain your URI
* white-listed your IP on the mongo atlas platform

On ubuntu and libcrypto-1.1 missing?
```
wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/libss1.1_1.1f-1ubuntu2_amd64.deb
dpkg -i libssl1.1_1.1.1f-1ubuntu2_amd64.deb
sh -c "echo '/usr/local/lib64' >> /etc/ld.so.conf.d/openssl.conf"
ldconfig
```

Issue with .env file?
Sometimes dotenv package doesn't properly install.
To rectify this just move to `livesubtitleweb\livesubtitles_fullstack-MERN\LiveSubtitleServer` in terminal and `npm i dotenv` 