Because of some specific bugs, I get this message when launcher

```
error while loading shared libraries: libudev.so.0: cannot open shared object file: No such file or directory
```

## Fedora, Red Hat, CentOS
`sudo ln -s /usr/lib64/libudev.so.1 /usr/lib64/libudev.so.0`

## Ubuntu

`sudo ln -s /lib/x86_64-linux-gnu/libdev.so.1 /lib/x86_64-linux-gnu/libdev.so.0`