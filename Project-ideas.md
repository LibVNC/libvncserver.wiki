# VeNCrypt support

There has been [some work](https://github.com/LibVNC/libvncserver/compare/master...dscho:vencrypt) to support encryption via VeNCrypt on the server side (LibVNCClient already has support for that for some time), but it was never finished. Tasks to be done:

- [ ] verify that OpenSSL-based LibVNCServer supports VeNCrypt alright
- [ ] test GNU TLS-based LibVNCServer support
- [ ] add tests using our very own LibVNCClient's VeNCrypt support
- [ ] verify that other VNC clients can communicate with the server via VeNCrypt (and possibly fix)