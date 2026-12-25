# Kiểm tệp sạch — LILY Repository Sync Governor

## Kiểm tệp cài trước khi giải nén
Mỗi gói đi kèm tệp `.sha256`. Trong PowerShell:

```powershell
Get-FileHash .\AGT_032_LILY_Repository_Sync_Governor_TM_v3.3.0.zip -Algorithm SHA256
```

So số in ra với số trong tệp `.sha256`. Khác nhau → không dùng, báo nhà phát hành.

Sau khi giải nén, có thể kiểm toàn bộ gói (mỗi tệp đều có mã băm trong `LILY_PACKAGE_MANIFEST.json`):

```text
python scripts/package032.py verify <tệp zip>
```

## Báo lỗ hổng bảo mật
Báo riêng qua kênh trong [SUPPORT.md](SUPPORT.md), không đăng công khai trên Issues.

---

# Verify your download (English)
Compare `Get-FileHash <zip> -Algorithm SHA256` with the `.sha256` file, then optionally run `python scripts/package032.py verify <zip>`. Report vulnerabilities privately via the channel in SUPPORT.md.
