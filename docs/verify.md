# 核对鲸鱼娘 1.2.1 下载文件

[返回首页](../README.md) · [下载 1.2.1 和校验文件](https://github.com/OjjYeyaolianqilai/mesugaki-whale-girl-deskpet/releases/tag/v1.2.1)

## 先核对下载包

- `WhaleMaid-1.2.1-Lite-Migration-Windows-x64.zip` 共 1,336,522,037 字节。
- `WhaleMaid-1.2.1-Windows-x64.zip` 共 1,336,912,401 字节。

在下载目录打开 PowerShell，运行下面的命令。只需核对自己下载的那一份，文件名与 SHA-256 都应匹配，字母大小写不影响比较。校验不一致时请停止安装并重新下载。

```powershell
Get-ChildItem -File -Filter 'WhaleMaid-1.2.1-*.zip' | Get-FileHash -Algorithm SHA256 | Format-List Path,Hash
```

```text
79c6418a68fdbbba6198e4fecb4e07b593ddb5dc826e941806f5585512fa8ac5  WhaleMaid-1.2.1-Lite-Migration-Windows-x64.zip
357032e1ee5e2b490beb982c49f0b2fb9c84f995aac12ea3b1835ed37d1fcc38  WhaleMaid-1.2.1-Windows-x64.zip
```

## 核对发布签名

本次发布沿用 1.2.0 的公钥。请通过可信渠道核对[发布公钥](../release-public.pem)的 SPKI DER SHA-256 指纹。

`92C73374280618F3DDC38336C4E20791EC8CB4D42132C650DCFD76C57ACB8AA9`

从同一个 Release 下载 `SHA256SUMS.txt`、`SHA256SUMS.sig` 和 `release-public.pem`，保持原始字节和换行。在带 OpenSSL 和 sha256sum 的终端中运行以下命令。

```sh
openssl pkey -pubin -in release-public.pem -outform DER | openssl dgst -sha256
openssl dgst -sha256 -verify release-public.pem -signature SHA256SUMS.sig SHA256SUMS.txt
sha256sum --ignore-missing -c SHA256SUMS.txt
```

第一行输出应与 1.2.1 指纹一致。第二行应显示 `Verified OK`。最后一行应为下载的每一份 ZIP 显示 `OK`。独立签名保护整个校验清单。程序没有 Windows 发布者证书，Windows 仍可能显示未知发布者。
