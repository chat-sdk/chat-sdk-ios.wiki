On iOS, XMPPFramework [has support for the OMEMO](https://github.com/robbiehanson/XMPPFramework/tree/master/Extensions/OMEMO), but the extension itself depends on [SignalProtocol-ObjC](https://github.com/ChatSecure/SignalProtocol-ObjC) for the encryption, which in turn is an Objective-C wrapper for [libsignal-protocol-c](https://github.com/WhisperSystems/libsignal-protocol-c)
For more info see the [pull request](https://github.com/robbiehanson/XMPPFramework/pull/865) that added the code for it and [this issue](https://github.com/robbiehanson/XMPPFramework/issues/858)

On Android, Smack has [OMEMO support but is still in development](https://github.com/igniterealtime/Smack/pull/117), and in order for it to work one needs [smack-omemo](https://github.com/vanitasvitae/smack-omemo) and for the actual encryption you need [smack-omemo-signal](https://github.com/vanitasvitae/smack-omemo-signal) which is just a wrapper around [libsignal-java](https://github.com/WhisperSystems/libsignal-protocol-java)

Because both libraries depend on libsignal which is licensed under GPLv3 and there is no other implementation for the Signal protocol one cannot use it in closed source mobile applications.

An alternative is to use [Olm](https://matrix.org/docs/spec/olm.html) and Megolm [https://matrix.org/git/olm/tree/](https://matrix.org/git/olm/tree/), which is licensed under Apache 2.0, and which is implemented in C and has Java and Objective-C wrappers (SDK/libraries) , which can be used by Smakc and XMPPFramework

However, there is still ongoing discussion on the XMPP mailing list about the OMEMO spec itself and how to bundle the encryption library (Olm or Signal) output inside it: 
1. [https://github.com/xsf/xeps/pull/460](https://github.com/xsf/xeps/pull/460)
2. [https://mail.jabber.org/pipermail/standards/2017-March/](https://mail.jabber.org/pipermail/standards/2017-March/)
3. [https://mail.jabber.org/pipermail/standards/2017-April/](https://mail.jabber.org/pipermail/standards/2017-April/)

(search for "omemo" or "OMEMO (XEP-0384) use of X3DH / XEdDSA")