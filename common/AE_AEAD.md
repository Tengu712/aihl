---
tags: [ae, aead, encryption, security, skc]
---

# AE/AEAD

## What are AE and AEAD?

AE (認証付き暗号, Authenticated Encryption)は秘匿性(Confidentiality)・認証性(Authenticity)・完全性(Data Integrity)を満たす暗号方式。
特に、秘匿する必要のない関連データに関しても認証性と完全性が保証されるものをAEAD (関連データ付き認証暗号, Authenticated Encryption with Associated Data)と呼ぶ。
AEADはRFC 5116で定義されている。

ただし、

- 秘匿性: 認可された者にのみ情報が開示される性質
- 認証性: 認可された者によって作成されたことを検証できる性質
- 完全性: 損失・改竄があったことを検証できる性質

共通鍵暗号の一種。



## Definitions

### Terms

- $K$: 秘密鍵。一様にランダムないし擬似的にランダムに生成されなければならない。長さは1-255オクテットでなければならず、実際のAEADアルゴリズムで固定されていなければならない。 $N$ ・ $P$ ・ $A$ のいずれにも含めてはならない。
- $N$: ナンス (nonce)。同一 $K$ で暗号化を行う都度に固有な値。長さは実際のAEADアルゴリズムに従う。
- $P$: 暗号化及び認証されるデータを含む平文。
- $A$: 暗号化されないが認証されるデータを含む平文。
- $C$: 暗号文。

### Encryption

$K$ ・ $N$ ・ $P$ ・ $A$を 元に $C$ あるいはエラーの一方を出力する。
逆に言えば、 $C$ の計算には入力となる $K$ ・ $N$ ・ $P$ ・ $A$ すべてが寄与している。

> [!TIP]
> $P$ の長さが0である場合、 $C$ は $A$ の認証性・完全性を検証するためのMACとして振る舞うことになる。

### Decryption

$K$ ・ $N$ ・ $C$ ・ $A$ を元に $P$ あるいは`FAIL`の一方を出力する。
`FAIL`は組 $(N, C, A)$ が $K$ での正規の暗号化によって生成されたものではないことを示す特別なシンボルである。

AEADアルゴリズムが安全であり、かつ$N$が再利用されない前提において、 $K$ を知らない攻撃者によって作成された組 $(N, C, A)$ に対しては、復号時に高い確率で`FAIL`を出力する。
このことは、例えば、 $K$ を知らない攻撃者が $K$ を知る認可された者に $C$ を作らせて、 $N$ あるいは $A$ を改竄し、組 $(N, C, A)$ を偽造しても、それが偽造されたものであることが高確率で分かる・即ち認証性が保証されるということを意味する。



## References

- [RFC EDITOR. RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/info/rfc5116/)
