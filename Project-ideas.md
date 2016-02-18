# How to apply for / propose a project
If you are interested in a project, please contact us on the mailing [mailing list](https://lists.sourceforge.net/lists/listinfo/libvncserver-common). Best would be to include a quick roundup of how familiar you already are with the topic.

If you have any new ideas not listed, please propose them on the aforementioned mailing list for discussion before adding them here. If finally doing so, please make sure to use the foobar template provided at the bottom of the page.

## Legal
All contributions must be available under GPLv2, the main LibVNC license.

## Comms and Hosting
We prefer to do development in the open, with communication happening on the [mailing list](https://lists.sourceforge.net/lists/listinfo/libvncserver-common) and code hosted here on GitHub, where the [main repository](https://github.com/LibVNC/libvncserver) is.

# Project Ideas
## VeNCrypt support

There has been [some work](https://github.com/LibVNC/libvncserver/compare/master...dscho:vencrypt) to support encryption via VeNCrypt on the server side (LibVNCClient already has support for that for some time), but it was never finished. Tasks to be done:

- [ ] verify that OpenSSL-based LibVNCServer supports VeNCrypt alright
- [ ] test GNU TLS-based LibVNCServer support
- [ ] add tests using our very own LibVNCClient's VeNCrypt support
- [ ] verify that other VNC clients can communicate with the server via VeNCrypt (and possibly fix)

<dl>
<dt>Difficulty</dt><dd>8 (of 10)</dd>
<dt>Importance</dt><dd>8 (of 10)</dd>
<dt>Potential mentors</dt><dd>@dscho</dd>
<dt>Experience needed</dt><dd>C, encryption, OpenSSL, GNU TLS</dd>
<dt>See also</dt><dd>https://sourceforge.net/projects/vencrypt/</dd>
</dl>

## Finalise MulticastVNC

A proof of concept implementation of [VNC-over-multicast](https://github.com/bk138/libvncserver/blob/multicastvnc/MulticastVNCProto.txt) [exists](https://github.com/bk138/libvncserver) and there is extensive benchmarking and documentation [available](http://edoc.hu-berlin.de/master/beier-christian-2011-07-19/PDF/beier.pdf). The implementation awaits integration into our upstream source tree since a while. Some things on the [TODO list](https://github.com/bk138/libvncserver/blob/multicastvnc/TODO.multicast) are:

- [ ] Implement Multicast vs Unicast statistics inside LibVNC
- [ ] Implement a server-push mechanism.
- [ ] Implement additional encodings.
- [ ] Inspect some possible error corner cases.

<dl>
<dt>Difficulty</dt><dd>8 (of 10)</dd>
<dt>Importance</dt><dd>5 (of 10)</dd>
<dt>Potential mentors</dt><dd>@bk138</dd>
<dt>Experience needed</dt><dd>some decent knowledge of C, Unix Network Programming</dd>
<dt>See also</dt><dd>https://github.com/bk138/libvncserver, http://edoc.hu-berlin.de/master/beier-christian-2011-07-19/PDF/beier.pdf</dd>
</dl>


## Java Bindings

A nice and straightforward project that would allow using LibVNC in Java/(Android!) applications much more easily. This includes reading up about the fundamentals of JNI, checking the automation utilities that exist out there, and finally creating Java bindings for LibVNC[Server|Client].

<dl>
<dt>Difficulty</dt><dd>4 (of 10)</dd>
<dt>Importance</dt><dd>6 (of 10)</dd>
<dt>Potential mentors</dt><dd>@bk138</dd>
<dt>Experience needed</dt><dd>Java, C, JNI</dd>
<dt>See also</dt><dd>https://en.wikipedia.org/wiki/Java_Native_Interface</dd>
</dl>


## Python Bindings

The LibVNC[Server|Client] Python bindings will allow writing VNC servers and clients in Python which currently does not have a complete library for the RFB protocol. The main target is Python 3. 

<dl>
<dt>Difficulty</dt><dd>4 (of 10)</dd>
<dt>Importance</dt><dd>6 (of 10)</dd>
<dt>Potential mentors</dt><dd>@bk138</dd>
<dt>Experience needed</dt><dd>Python, C</dd>
<dt>See also</dt><dd>https://wiki.python.org/moin/IntegratingPythonWithOtherLanguages</dd>
</dl>

# Project Idea Template
## foobar project
Summary
<dl>
<dt>Difficulty</dt><dd>1 (of 10)</dd>
<dt>Importance</dt><dd>1 (of 10)</dd>
<dt>Potential mentors</dt><dd>x@y.net</dd>
<dt>Experience needed</dt><dd>x86 assembler, C</dd>
<dt>See also</dt><dd></dd>
</dl>