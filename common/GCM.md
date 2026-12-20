---
tags: [ae, aead, bcm, encryption, gcm, security, skc]
---

# GCM

## What's GCM

暗号化にCTRモードを・認証にGHASHを採用した暗号利用モード(block cipher mode)の一種。
NIST SP 800-38Dで定義されている。

[AEAD](./AE_AEAD.md)の一種。
対称鍵暗号の一種。



## Definitions

### Terms

- $K$: 秘密鍵。一様にランダムないし擬似的にランダムに生成された128ビット以上の値でなければならない。ブロック暗号でのGCM以外の用途に使ってはならない。
- $IV$: AEADにおけるナンス $N$ 。同一 $K$ で暗号化を行う都度に固有な値。 $1 \le \mathrm{len}(IV) \le 2^{64}-1$ [bit]。 $\mathrm{len}(IV)$ は8の倍数でなければならない。さらに言えば、96bit (=12byte)であることが望ましい。
- $P$: 暗号化及び認証されるデータを含む平文。 $\mathrm{len}(P) \le 2^{39}-256$ [bit]。 $\mathrm{len}(P)$ は8の倍数でなければならない。
- $A$: 暗号化されないが認証されるデータを含む平文。 $\mathrm{len}(A) \le 2^{64}-1$ [bit]。 $\mathrm{len}(A)$ は8の倍数でなければならない。
- $C$: 暗号文。 $\mathrm{len}(C)=\mathrm{len}(P)$ [bit]。
- $T$: 認証タグ。
- $t$: 認証タグのbit長。一般的に $128, 120, 112, 104, 96$ bitあるいは特別な事情があるならば $64, 32$ bitのいずれかでなければならない。 $K$ ごとに唯一つに固定されなければならない。
- $\mathrm{CIPH}_K(X)$: 128bitのブロック $X$ を引数に取る $K$ を鍵とする順方向ブロック暗号関数。
- $H$: ハッシュ部分鍵。 $H := \mathrm{CIPH}_K(\mathtt{0}^{128})$ 。 $K$ が $H$ の決定に寄与しているため、暗号関数が安全である限り、 $K$ を知らなければ $H$ も知らない。
- $\mathrm{FAIL}$: 組 $(IV, C, A, T)$ が不正あるいは $K$ での正規の暗号化によって生成されたものではないことを示す特別なシンボル。

> [!WARNING]
> $\mathrm{len}(P)$ が $2^{39}-256 = 128(2^{32} - 2)$ に制限されている理由は不明。
> 恐らく、カウンタが一周しない前提で、使われない0と事前カウンタブロックのカウンタ1を除いた数だと思われる。

> [!TIP]
> $\mathrm{CIPH}_K(X)$ にAESの関数を採用すると、AES-GCMとして実際に暗号化・復号できるようになる。

### Operation and Functions

$\mathrm{MSB}_s(X)$: bit列 $X$ の上位 $s$ bitを取得する関数。

```rs
fn msb(s: usize, x: &[u8]) -> Vec<u8> {
    x[..s / 8].to_vec()
}
```

$\mathrm{inc}_{32}(X)$: 128bitのブロックの右32bitを繰り上がらないようにインクリメントする関数。

```rs
fn inc32(x: u128) -> u128 {
    (x & !0xffff_ffff) | ((x as u32).wrapping_add(1) as u128)
}
```

$X \cdot Y$: 128bitのブロック同士の乗算。

```rs
fn mul(x: u128, y: u128) -> u128 {
    const R: u128 = 0b11100001 << 120;
    let mut z = 0;
    let mut v = y;
    for i in 0..128 {
        // xの左からi番目のbitが立っていたら
        if (x >> (127 - i)) & 1 == 1 {
            // 暫定結果とvをXOR
            z ^= v;
        }
        // vの一番右のbitが立っていたらvを右にシフトしてRをXOR
        // 立っていなければvを右にシフト
        v = if v & 1 == 1 { (v >> 1) ^ R } else { v >> 1 };
    }
    z
}
```

$\mathrm{GHASH}_H(X)$: 各ブロック128bitのブロック列を128bitのブロックにハッシュ化する関数。

```rs
fn ghash(h: u128, xs: &[u128]) -> u128 {
    // ブロック列を順に走査し、暫定結果とXORしてからhと乗算していく
    xs.iter().fold(0, |y, &x| mul(y ^ x, h))
}
```

$\mathrm{GCTR}_K(ICB, X)$: カウンタブロックをブロック暗号で暗号化した値を鍵ストリームとしてデータにXORする関数。即ち、カウンタモードの暗号化。

```rs
// fn ciph_k(u128) -> u128が定義されていること
fn gctr(icb: u128, x: &[u8]) -> Vec<u8> {
    let mut cb = icb;
    let mut y = Vec::with_capacity(x.len());
    // xを128bitずつ読み込む
    for chunk in x.chunks(16) {
        // cbを暗号化
        let ks = ciph_k(cb).to_be_bytes();
        // チャンクと↑をXORして結果に追記
        // 最後のチャンクが128bitに満たない場合はそのチャンクの長さだけ↑を使う
        y.extend(chunk.iter().zip(ks).map(|(a, b)| a ^ b));
        // cbの右32bitをインクリメント
        cb = inc32(cb);
    }
    y
}
```

### Encryption

1. $K$ を元に $H$ を生成 ( $\mathrm{CIPH}_K(\mathtt{0}^{128})$ )
1. $IV$ から $J_0$ を生成。 $\mathrm{len}(IV)=96$ [bit]であれば $IV$ に`0x00000001`を連結したもの。 $\mathrm{len}(IV) \neq 96$ [bit]であれば $IV$ を128の倍数長のbit列になるよう後ろに0を連結したもの、 $\mathtt{0}^{64}$ 、 $\mathrm{len}(IV)$ (64bit整数)を順に連結したものに $\mathrm{GHASH}_H$ を適用したもの
1.  $`\mathrm{GCTR}_K(\mathrm{inc}_{32}(J_0), P)`$ を計算。この結果が $C$ である
1. $A$ を128の倍数長のbit列になるよう後ろに0を連結したもの、 $C$ を128の倍数長のbit列になるよう後ろに0を連結したもの、 $\mathrm{len}(A)$ (64bit整数)、 $\mathrm{len}(C)$ (64bit整数)を順に連結したbit列を $\mathrm{GHASH}_H$ に適用。この結果を $S$ とする
1. $\mathrm{MSB}_t(\mathrm{GCTR}_K(J_0, S))$ を計算。この結果が $T$ である
1. 組 $(C, T)$ が暗号化結果である

> [!NOTE]
> 平文にXORされる値は $K$ から生成され、チャンクごとに変化し、 $K$ を元に暗号化されるカウンタブロックであるため、 $K$ を知らない攻撃者には $C$ はランダムな値と区別が付かない。
> また、 $IV$ が暗号化対象に対して固有であるかつカウンタが一周しないことが守られる限り、同一鍵におけるカウンタブロックの再利用が起こらないため、同一の $K$ に対して同じ鍵ストリームが使われない。
> つまり、 $P$ の秘匿性が保証される。

> [!TIP]
> $\mathrm{len}(P)=0$ で計算すると $\mathrm{len}(C)=0$ であり、出力は実質 $T$ だけとなる。
> この $T$ は $IV$ 及び $A$ に対するMACとして振る舞う。
> この性質に特殊化して、そもそも入力から $P$ を・出力から $C$ を省いた暗号利用モードをGMACと定めている。
> GMACは秘匿性を提供しないことからAE/AEADではない。

### Decryption

1. $\mathrm{len}(IV)$ ・ $\mathrm{len}(A)$ ・ $\mathrm{len}(C)$ が実装のサポート外であるか、 $\mathrm{len}(T) \neq t$ であれば、 $\mathrm{FAIL}$ を返す
1. $K$ を元に $H$ を生成 ( $\mathrm{CIPH}_K(\mathtt{0}^{128})$ )
1. $IV$ から $J_0$ を生成 (暗号化時と同様)
1. $`\mathrm{GCTR}_K(\mathrm{inc}_{32}(J_0), C)`$ を計算。この結果が $P$ である
1. $A$ ・ $C$ ・それらのbit長から $S$ を計算 (暗号化時と同様)
1. $\mathrm{MSB}_t(\mathrm{GCTR}_K(J_0, S))$ を計算。この結果を $T'$ とする
1. $T = T'$ であれば $P$ を、そうでなければ $\mathrm{FAIL}$ を返す

> [!NOTE]
> $T$ は $K$ を用いて $IV$ ・ $A$ ・ $C$ すべてを元に計算されるため、そのいずれかが欠損・改竄されると元の $T$ から $T'$ が変わる可能性が高く、これを検出できる。
> つまり、 $IV$ ・ $A$ ・ $C$ の認証性・完全性が保証される。



## Features

- 暗号学的でないチェックサムや誤り検出符号よりも強い認証性・完全性を保証する。
- 暗号化・復号どちらも効率が良く、並列化できるため、ハードウェア・ソフトウェアレベル両方で高スループットな実装が可能である。
- 順方向ブロック暗号関数のみを必要とする。



## Considerations

決して同一の $K$ における異なる暗号化対象に対して $IV$ を再利用してはならない。
$IV$ を再利用したときのリスクは次の通り:

- $J_0$ は $K$ と $IV$ (と厳密にはブロック暗号関数)から一意に定まるため、カウンタブロックの変化も全く同じになる。これにより、 $C_1 \oplus C_2 = P_1 \oplus P_2$ が成立し、仮に $P_1$ が判明していれば、 $P_2$ が導出されてしまう。つまり、秘匿性が破られる。
- $T$ は $\mathrm{MSB}_t(S \oplus \mathrm{CIPH}_K(J_0))$ から生成される。上記理由で $J_0$ が同一であるため、 $T_1 \oplus T_2 = \mathrm{MSB}_t(S_1 \oplus S_2)$ が成立し、未知数が $H$ だけになる。このことから $H$ の候補が絞られ、最終的に判明されると、観測した全てのメッセージに対して $T$ を計算できることになる。このことは $A$ や $C$ を改竄した上で正しい $T$ を生成できることを意味する。つまり、認証性・完全性が破られる。



## References

- [NIST. SP 800-38D, Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC](https://csrc.nist.gov/pubs/sp/800/38/d/final)
