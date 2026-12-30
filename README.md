# Sweep for Windows

Sweep helps you review cleanup candidates, manage startup items and schedule app updates. Task Center shows what is running. You choose which apps may update automatically.

**[Download the latest release for Windows x64](https://github.com/DylanWeagant/sweep-releases/releases/latest)**

Choose the file ending in `x64-setup.exe`. The other two files are for the updater. This repository contains downloads and instructions. The source is maintained privately.

## Before you install

**Windows does not trust the Sweep Local publisher by default.** The installer is self-signed. You may see an unknown publisher or SmartScreen warning. The name alone does not prove who signed a file. If you cannot verify the download, stop. Keep Windows security protections on.

1. Open the release page and note the installer’s SHA-256 checksum.
2. In PowerShell, open the folder containing the download. Adjust the filename below to match the release.
3. Compare the first hash with the release checksum and the second with the certificate fingerprint below. If either differs, the signature is missing, or Windows reports a hash mismatch, do not run the file.

```powershell
$file = '.\Sweep_0.4.5_x64-setup.exe'
(Get-FileHash -Algorithm SHA256 -LiteralPath $file).Hash
$signature = Get-AuthenticodeSignature -LiteralPath $file
$signature.Status
$certificate = $signature.SignerCertificate
if (-not $certificate) { throw 'Missing signing certificate' }
$certificate.Subject
$sha = [Security.Cryptography.SHA256]::Create()
try {
    [BitConverter]::ToString($sha.ComputeHash($certificate.RawData)).Replace('-', '')
} finally {
    $sha.Dispose()
}
```

The publisher is **Sweep Local**. Its SHA-256 certificate fingerprint for v0.4.4 and v0.4.5 is

`0BCC7709DE31161756CAC35648815F36D0DCB0B4E77F598284051A724B9EAB50`

A matching checksum helps detect a changed download. A checksum and certificate posted on the same site cannot independently establish publisher identity.

## Optional local trust

The installer is already signed. Re-signing it would change its checksum and break Sweep’s separate update signature. Sweep does not add certificates to your PC.

If you administer a test PC and choose to trust this signer, confirm the fingerprint with the maintainer through a separate trusted channel first. **Trust can apply to every program signed by this key.** Skip this step if you cannot verify the key or do not accept that risk.

1. In the installer’s **Properties → Digital Signatures**, select **Sweep Local → Details → View Certificate**. Under **Details → Copy to File**, export only the public certificate as a DER-encoded `.cer` file. Never request or install a private key.
2. Check that `Get-FileHash -Algorithm SHA256 -LiteralPath .\SweepLocal.cer` matches the independently verified fingerprint. Check that the certificate is an end entity restricted to code signing. Never trust a certificate authority for this purpose.
3. On a PC you manage, an administrator can use **Manage computer certificates** to import that exact public certificate into **Trusted Root Certification Authorities → Certificates**. Only proceed after understanding the Windows warning. Recheck the installer with `Get-AuthenticodeSignature` and confirm its status is **Valid**.
4. To reverse this, remove only the matching **Sweep Local** certificate from that store. Corporate users should contact their IT team.

Local trust does not guarantee that [SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) or administrator prompts will disappear. It does not authorize installers from other publishers.

## Automatic updates

Install Sweep in the default Program Files folder. To opt in, open Sweep as administrator with your own account and go to **Settings → Sweep updates → Install signed updates when Sweep is closed**. Windows checks ten minutes after sign-in and every six hours while you are signed in. Updates wait if Sweep is open or maintenance is busy. Turn off the same setting to return to manual installation.

Sweep checks downloads against a separate update key embedded in the app. The automatic task installs only newer, verified Sweep releases. Auto Care controls third-party app updates separately. Checking for updates contacts GitHub, which receives normal network request information.

If you have v0.4.3 or earlier, install this release manually once to switch to the new update feed.
