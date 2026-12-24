# 核对鲸鱼娘 1.2.0 下载文件

[返回首页](../README.md) · [下载 1.2.0 和校验文件](https://github.com/OjjYeyaolianqilai/mesugaki-whale-girl-deskpet/releases/tag/v1.2.0)

## 先核对下载包

- `WhaleMaid-1.2.0-Lite-Migration-Windows-x64.zip` 共 1,191,975,449 字节。
- `WhaleMaid-1.2.0-Windows-x64.zip` 共 1,192,364,505 字节。

在下载目录打开 PowerShell，运行下面的命令。只需核对自己下载的那一份，文件名与 SHA-256 都应匹配，字母大小写不影响比较。校验不一致时请停止安装并重新下载。

```powershell
Get-ChildItem -File -Filter 'WhaleMaid-1.2.0-*.zip' | Get-FileHash -Algorithm SHA256 | Format-List Path,Hash
```

```text
83c067295c7e9290307adb5d3b5eed6d6cc4afa4b18889f7e36a381203f7bf6e  WhaleMaid-1.2.0-Lite-Migration-Windows-x64.zip
2fb4890ea3c7687d0936b3f589866c08dacce6096a6070502df15a40b10f357b  WhaleMaid-1.2.0-Windows-x64.zip
```

## 核对发布签名

本次 1.2.0 公开包更新了内附说明，校验值以本页和同次下载的清单为准。已安装同版本的用户无需重装。请通过可信渠道核对[发布公钥](../release-public.pem)的 SPKI DER SHA-256 指纹。

`92C73374280618F3DDC38336C4E20791EC8CB4D42132C650DCFD76C57ACB8AA9`

从同一个 Release 下载 `SHA256SUMS.txt`、`SHA256SUMS.sig` 和 `release-public.pem`，保持原始字节和换行。在带 OpenSSL 和 sha256sum 的终端中运行以下命令。

```sh
openssl pkey -pubin -in release-public.pem -outform DER | openssl dgst -sha256
openssl dgst -sha256 -verify release-public.pem -signature SHA256SUMS.sig SHA256SUMS.txt
sha256sum --ignore-missing -c SHA256SUMS.txt
```

第一行输出应与 1.2.0 指纹一致。第二行应显示 `Verified OK`。最后一行应为下载的每一份 ZIP 显示 `OK`。独立签名保护整个校验清单。程序没有 Windows 发布者证书，Windows 仍可能显示未知发布者。
