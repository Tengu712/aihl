---
tags: [ae, aead, aes, encryption, gcm, security, symmetric-key]
---

# AES-GCM

## What's AES-GCM

AES-GCMはブロック暗号としてAESを・暗号利用モードとしてGCMを採用した暗号化アルゴリズム。
正式にはRFC 5116でAEAD\_AES\_128\_GCMおよびAEAD\_AES\_256\_GCMとして定義されている。

想定された者にのみ内容が分かり(秘匿性, Confidentiality)、想定された者によって作られたことが分かり(認証性, Authenticity)、欠損や改竄がないことが分かる(完全性, Data Integrity)、関連データ付き認証暗号(Authenticated Encryption with Associated Data, AEAD)の一種。
暗号側・復号側が同じ鍵を用いる対称鍵暗号の一種。
一般に普及した技術であり、ハードウェアレベルの助けもあって、大きなデータに対しても多くの環境で高速に動作する。

詳しい理論は主にGCMを参照。



## Quick Start

以下、Swift+CryptoKitにおけるAES-128-GCMの例。

```swift
import CryptoKit
import Foundation

/// 128bit値の16進数表記文字列から対称鍵を作成する関数
///
/// Parameters:
///   - hex: 128bit値の16進数表記文字列。例えばopenssl rand -hex 16で作る。
/// Returns: CryptoKitで使う対称鍵。
func create128BitSymmetricKey(from hex: String) -> SymmetricKey {
    return SymmetricKey(data: (0 ..< 16).map { UInt8(hex.dropFirst($0 * 2).prefix(2), radix: 16)! })
}

/// AES-128-GCMでデータを暗号化する関数
///
/// Parameters:
///   - data: 暗号化するデータ。
///   - key: 対称鍵。
/// Returns: nonce (12byte)・暗号文・認証タグ (16byte)を順に連結したデータ。
func encryptAES128GCM(_ data: Data, using key: SymmetricKey) throws -> Data {
    precondition(key.bitCount == 128)
    return try AES.GCM.seal(data, using: key).combined!
}

/// AES-128-GCMでデータを復号する関数
///
/// Parameters:
///   - data: `key`と同等の鍵で暗号化されたnonce (12byte)・暗号文・認証タグ (16byte)を順に連結したデータ。
///   - key: 対称鍵。
/// Returns: 復号したデータ。
func decryptAES128GCM(_ data: Data, using key: SymmetricKey) throws -> Data {
    precondition(key.bitCount == 128)
    return try AES.GCM.open(AES.GCM.SealedBox(combined: data), using: key)
}
````



## Usecases

- TLS 1.3やSSHの通信路において、鍵交換以降のデータ暗号化にAES-GCMを用いることがある。
- サーバの運営者や・サーバの侵入に成功した攻撃者に情報を閲覧されないようにするため、Google Cloud StorageやAWS Encryption SDK等、クライアント側でのみ暗号化・復号を行う(Client-Side Encryption, CSE)際、AES-GCMを用いることがある。
- QUICにおいて、壊れたRetryパケットや・Initialパケット(正確にはそこに平文で入っているODCID)を知らない攻撃者によって偽造されたRetryパケットに従わないようにするため、公開された鍵・公開されたnonce・空の平文・ODCID・Retryパケット(正確にはそこから認証タグを除いた部分)を入力にAES-128-GCMを計算して生成される認証タグをRetryパケットに載せ、クライアント側で認証タグが正しいことを検証する。



## References

- [RFC EDITOR. RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/info/rfc5116/)
- [NIST. SP 800-38D, Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC](https://csrc.nist.gov/pubs/sp/800/38/d/final)
- [NIST. FIPS 197, Advanced Encryption Standard (AES)](https://csrc.nist.gov/pubs/fips/197/final)
- [RFC EDITOR. RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/info/rfc8446/)
- [RFC EDITOR. RFC 5647: AES Galois Counter Mode for the Secure Shell Transport Layer Protocol](https://www.rfc-editor.org/info/rfc5647/)
- [Google Cloud. Client-side encryption keys](https://docs.cloud.google.com/storage/docs/encryption/client-side-keys)
- [Google Cloud. Client-side encryption with Tink and Cloud KMS](https://docs.cloud.google.com/kms/docs/client-side-encryption)
- [AWS. Supported algorithm suites in the AWS Encryption SDK](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/supported-algorithms.html)
- [RFC EDITOR. RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/info/rfc9000/)
- [RFC EDITOR. RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/info/rfc9001/)
