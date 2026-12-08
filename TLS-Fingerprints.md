This page describes some of the TLS fingerprints that have been seen on the Nintendo Switch. This page is based on firmware version 23.5.0.

## General
Most applications on the Nintendo Switch and Nintendo Switch 2 use [`nn::ssl`](https://switchbrew.org/wiki/SSL_services) for TLS communication. Internally, `nn::ssl` uses [Mozilla NSS](https://source.firefox.dev/docs/security/nss/index.html) on the Nintendo Switch, and [OpenSSL](https://www.openssl.org) on the Nintendo Switch 2.

The TLS fingerprint depends on the [version](https://switchbrew.org/wiki/SSL_services#SslVersion) that the SSL context is initialized with, and on options that are configured on the SSL connection such as the [session cache mode](https://switchbrew.org/wiki/SSL_services#SetSessionCacheMode).

> **Note:** Web browsers and the NPLN library use OpenSSL instead of `nn::ssl` and therefore have a different fingerprint.

## Fingerprints
### System Services
On almost all system services, the following JA3 fingerprint is observed:
* `771,4865-4867-4866-49195-49199-52393-52392-49196-49200-49162-49161-49171-49187-49191-49172-49188-49192-158-52394-159-51-103-57-107-156-157-47-60-53-61,0-23-65281-10-11-51-43-13-45-28-21,29-23-24-25-256-257-258-259-260,0`

In some cases, when a new connection is established to a server shortly after a prior connection, the following fingerprint is observed instead:
* `771,4865-4867-4866-49195-49199-52393-52392-49196-49200-49162-49161-49171-49187-49191-49172-49188-49192-158-52394-159-51-103-57-107-156-157-47-60-53-61,0-23-65281-10-11-51-43-13-45-28-41,29-23-24-25-256-257-258-259-260,0`

The difference is that the second fingerprint contains a pre-shared key extension, while the first fingerprint does not. This happens when the client uses TLS session resumption, which reuses key material from a previous connection for performance.

This fingerprints was seen on at least the following servers:
* `accounts.nintendo.com`
* `api.accounts.nintendo.com`
* `m-lp1.baas.nintendo.com`
* `e0d67c509fb203858ebcb2fe3f88c2aa.baas.nintendo.com`
* `atum.hac.lp1.d4c.nintendo.net`
* `receive.hac.lp1.er.srv.nintendo.net`
* `receive-lp1.dg.srv.nintendo.net`
* `api.hac.lp1.tabiji.srv.nintendo.net`
* `bcat-topics-lp1.cdn.nintendo.net`
* `capi.lp1.op2.nintendo.net`
* `beach.hac.lp1.eshop.nintendo.net`
* `dragons.hac.lp1.dragons.nintendo.net`
* `tigers.hac.lp1.dragons.nintendo.net`
* `fw-api.lp1.nso.nintendo.net`
* `aauth.hac.lp1.ndas.srv.nintendo.net`
* `dauth-lp1.ndas.srv.nintendo.net`
* `pegasus.hac.lp1.pegasus.srv.nintendo.net`
* `gw.hac.lp1.vermillion.srv.nintendo.net`

### Friends Services
On requests that are sent by the `friends` process, the following fingerprint was observed:

* `771,4865-4867-4866-49195-49199-52393-52392-49196-49200-49162-49161-49171-49187-49191-49172-49188-49192-158-52394-159-51-103-57-107-156-157-47-60-53-61,0-23-65281-10-11-35-51-43-13-45-28-21,29-23-24-25-256-257-258-259-260,0`

The difference is that this fingerprint contains a `session_ticket` extension. This is likely related to the [session cache mode](https://switchbrew.org/wiki/SSL_services#SetSessionCacheMode) that is configured on the SSL connection.

### Game Servers (NEX)
In Super Mario Maker 2, the following fingerprint was observed in the connection with the game server:

* `771,49195-49199-52393-52392-49196-49200-49162-49161-49171-49187-49191-49172-158-52394-159-51-50-103-57-56-107-22-19-156-157-47-60-53-61-10,0-23-65281-10-11-13-28,29-23-24-25,0`

The NEX client likely has a different fingerprint than system services because it selects an old [interface version](https://switchbrew.org/wiki/SSL_services#SslVersion) on the SSL context.