# Strata

A portable archive extractor for Windows 11 x64. Drop several archives into one queue, test their integrity, then extract each into its own folder.

[**Download Strata 1.1.0**](https://github.com/shree23kadam/Strata/releases/download/v1.1.0/Strata-1.1.0.exe) · [7-Zip license](https://github.com/shree23kadam/Strata/releases/download/v1.1.0/7-Zip-License.txt) · [All releases](https://github.com/shree23kadam/Strata/releases) · [SHA-256 checksums](SHA256SUMS.txt)

## Get started

Open **Strata-1.1.0.exe**, add archives, choose a destination and extract. No Python or separate archive utility is needed. The executable is unsigned. Keep the license alongside the release when sharing it.

* For a split archive, keep every part together with the original names. Select one part from a .part01.rar, .rar + .r00 or .7z.001 set. Strata starts at the first part. Enter a password in the window for protected sets.
* **Test integrity** reads archive data without writing the contents to the destination. For a single compressed stream wrapped around another format, this checks the outer stream. Double-click a tested job before extracting to see the SHA-256 of its first volume. Compare against a trusted published digest when available. Checksums alone do not establish who created an archive.
* Extraction stages files in the destination and publishes a numbered copy if the name is already in use. Allow space for the full output. Avoid running files from untrusted archives.
* Strata checks the destination device's seek penalty. An SSD permits up to six workers and three queued archives at once. For HDDs, network paths and unknown devices the scheduler uses one lane. Available memory and CPU load limit concurrency. Additional ZIP workers can stop between entries under pressure. A running job cannot exceed its initial allocation.
* Parallel processing within a ZIP requires multiple eligible Stored or Deflate entries, at least 1 MiB and at most 60,000 entries. It verifies length and CRC-32 while writing. Other formats use Windows archive support or the embedded 7-Zip backend. A single compressed stream may still run serially. The Windows archive library and .NET Framework are required.

## Command line

Use a fresh terminal in the release folder. The exit code is 0 for success or 1 on failure. These switches are for unencrypted files.

~~~powershell
Start-Process -FilePath '.\Strata-1.1.0.exe' -ArgumentList '--test "C:\Archives\sample.zip"' -Wait -PassThru
Start-Process -FilePath '.\Strata-1.1.0.exe' -ArgumentList '--extract "C:\Archives\sample.zip" "C:\Output"' -Wait -PassThru
~~~

Includes unmodified 7-Zip 26.06 by Igor Pavlov. See 7-Zip-License.txt and [the corresponding source release](https://github.com/ip7z/7zip/releases/tag/26.06).


## Release history

- [1.1.0](https://github.com/shree23kadam/Strata/releases/tag/v1.1.0) adds multipart sets, password entry, integrity testing, adaptive ZIP workers and command-line controls.
- [1.0.0](https://github.com/shree23kadam/Strata/releases/tag/v1.0.0) introduced drag-and-drop batch extraction and numbered output folders.

Use PowerShell to check the executable with `Get-FileHash .\Strata-1.1.0.exe -Algorithm SHA256`. Compare the full result with the published checksums. This repository hosts documentation and releases. The application source is private.

[Report an issue](https://github.com/shree23kadam/Strata/issues/new) with your Windows build, Strata version and archive format. Omit passwords and private file paths.
