---
tags: [authentication, mtls, network, pki, security, tls]
---

# mTLS

## What's mTLS

mTLS (Mutual TLS)は相互認証方式のTLS通信。
無印のTLSに加え、クライアントも証明書を持ち、クライアント・サーバの双方が互いの認証を行う。
TLSの規格であるRFC 9846にmTLSに相当する「certificate-based client authentication」が・OAuth 2.0のクライアント認証に関する規格であるRFC 8705にmTLSの語義が定められている。



## Quick Start

クライアントデバイスでTLS向け鍵を作成する。
次はP-256楕円曲線暗号を用いた秘密鍵とX.509証明書のPEMを生成するopensslコマンドの例:

```sh
openssl req \
	-x509 \
	-newkey ec \
	-pkeyopt ec_paramgen_curve:P-256 \
	-noenc \
	-addext basicConstraints=critical,CA:FALSE \
	-keyout $PRIVATE_KEY_OUTPUT_PATH \
	-out $PUBLIC_KEY_CERTIFICATE_OUTPUT_PATH \
	-subj /CN=$SUBJECT \
	-days $EXPIRATION_DAYS
```

上記で作成した証明書をサーバに登録する。
次はnginxをリバースプロキシとして利用している場合の例:

```nginx
# クライアント証明書(PEM)をauthorized_certs.pemに列記する
ssl_client_certificate /etc/nginx/authorized_certs.pem;
ssl_verify_client on;
```

作成した秘密鍵と証明書を用いて通信する。
次はcurlコマンドの例:

```sh
curl \
	--key $PRIVATE_KEY_OUTPUT_PATH \
	--cert $PUBLIC_KEY_CERTIFICATE_OUTPUT_PATH \
	$URL
```

> [!TIP]
> 本節はCAを介さずにクライアント証明書を発行している。
> より頑健にするためには、サーバにCAを作成し、クライアントのCSRをCAで署名し、認証にはCA証明書のみを指定する。



## Security Considerations

### MITM

mTLSは基本的にTLSのsuper setであるため、中間攻撃者の証明書を受け入れない限り、攻撃は成立しない。
サーバはクライアントの認証を行うため、クライアントが中間攻撃者の証明書を受け入れたとしても、通常のTLSと違い、攻撃者-サーバ間の通信は成立しない。
逆に言えば、クライアント-攻撃者間の通信の脅威についてはTLSと同様である。
また、例えば通常のTLS通信でクライアント証明書登録を行う場合、その登録以前から継続して中間者攻撃が成立していれば、中間攻撃者はクライアントの証明書を自分の証明書とすり替えて証明書登録を通すことで、以後mTLS上の通信を傍受できてしまう。

### Client Impersonation

通常のTLSはなりすましへの防御をアプリケーションに委ねる。
つまり、何らかの要因で漏洩した認証情報・トークンの悪用や・アカウント認証における総当たり攻撃等の防御には寄与しない。
一方、mTLSは通信の確立時点で秘密情報を必要とするため、許可されたクライアントがこれら攻撃を行わないことを前提に、秘密鍵が流出しない限り攻撃者はこれら攻撃を行えない。
また、クライアントの秘密鍵は通信内容に乗らないため、仮にフィッシングでアカウント認証情報を盗まれても、その攻撃者が許可されたクライアントでないことを前提に、少なくとも当該サーバに対して悪用できない。

通常のTLS上のアプリケーションでは、しばしば、毎リクエスト認証を行わないよう一定期間認証通過済みであることを示すために、クライアントにBearerトークンを発行する。
MITMの成立やトークン発行ログの漏洩等何らかの要因によってそのトークンが流出した場合、攻撃者はトークン発行先クライアントをなりすませる。
一方、mTLSでは登録されたクライアント証明書に対応する秘密鍵を持つクライアントのみ接続が確立する特性を利用して、アクセストークンにクライアント証明書のハッシュを用いることで、仮にトークン・クライアント証明書・ハッシュアルゴリズムを知っていても対応する秘密鍵を持っていない限りなりすましに使えないようにできる。

### Untrusted Input

通常のTLSは全てのクライアントの接続を確立する。
従って、アプリケーションに脆弱性がある場合、攻撃者はそれを悪用するリクエストを送って様々な攻撃に繋げられる。
一方、mTLSは許可されたクライアントのみ接続を確立する・即ち許可されたクライアントからのリクエストのみアプリケーションに送られるため、許可されたクライアントから悪意あるリクエストが送られないことを前提に、悪意あるリクエストに対する防御となる。

### Others

上記以外はTLSの恩恵を受ける。
逆に言えば、上記以外にTLSからの追加のアドバンテージは考えにくい。
当然ながら、サーバ・クライアントの侵害があれば、mTLSによるセキュリティは全く役に立たない。



## Reference

- [Cloudflare. Transport Layer Security（TLS）とは？](https://www.cloudflare.com/ja-jp/learning/ssl/transport-layer-security-tls/)
- [Cloudflare. 相互TLS認証（mTLS）とは？](https://www.cloudflare.com/ja-jp/learning/access-management/what-is-mutual-tls/)
- [RFC EDITOR. RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/info/rfc9846/)
- [RFC EDITOR. RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/info/rfc8705/)
