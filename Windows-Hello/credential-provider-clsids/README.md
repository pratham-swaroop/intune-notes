# Understanding Credential Provider CLSIDs in Windows

When configuring **Windows sign-in methods** through **Microsoft Intune**, **Group Policy**, or the **Windows Registry**, you may come across values such as:

```text
{60b78e88-ead8-445c-9cfd-0b87f74ea6cd}
```

These values are known as **CLSIDs (Class Identifiers)**.

---

## What is a CLSID?

A **CLSID (Class Identifier)** is a unique GUID (Globally Unique Identifier) used by Windows to identify a COM object.

In the context of Windows authentication, each **Credential Provider** is registered with its own CLSID.

Credential Providers determine which sign-in methods are available on the Windows logon screen, including:

- Password
- Windows Hello PIN
- Face Recognition
- FIDO2 Security Keys
- Smart Cards
- Third-party authentication providers (Duo, Okta, RSA, etc.)

### Common Credential Provider CLSIDs

| Sign-in Method | CLSID |
|---------------|--------|
| Password Provider | `{60b78e88-ead8-445c-9cfd-0b87f74ea6cd}` |
| Windows Hello PIN | `{D6886603-9D2F-4EB2-B667-1971041FA96B}` |
| FIDO2 Security Key | `{F8A1793B-7873-4046-B2A7-1F318747F427}` |

These CLSIDs can be used in **Intune Administrative Templates** under:

```text
Computer Configuration
 └ Administrative Templates
    └ System
       └ Logon
          └ Exclude credential providers
```

---

## How to View Registered Credential Providers

All Credential Providers registered on a Windows device can be found at:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers
```

### Steps

1. Open **Registry Editor (regedit.exe)**.
2. Navigate to:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers
```

3. Each subkey represents a Credential Provider CLSID.

Example:

```text
Credential Providers
├── {60b78e88-ead8-445c-9cfd-0b87f74ea6cd}
├── {D6886603-9D2F-4EB2-B667-1971041FA96B}
├── {F8A1793B-7873-4046-B2A7-1F318747F427}
```

---

## How to Identify Credential Provider Names Using PowerShell

Run the following PowerShell script to map CLSIDs to provider names:

```powershell
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers" |
ForEach-Object {
    $guid = $_.PSChildName

    $name = (Get-Item "Registry::HKEY_CLASSES_ROOT\CLSID\$guid" -ErrorAction SilentlyContinue).GetValue("")

    [PSCustomObject]@{
        GUID = $guid
        Name = $name
    }
} | Format-Table -AutoSize
```

### Example Output

```text
GUID                                     Name
----                                     ----
{60b78e88-ead8-445c-9cfd-0b87f74ea6cd}  PasswordProvider
{D6886603-9D2F-4EB2-B667-1971041FA96B}  NGC Credential Provider
{F8A1793B-7873-4046-B2A7-1F318747F427}  FIDO Credential Provider
{8AF662BF-65A0-4D0A-A540-A338A999D36F}  FaceCredentialProvider
```

---

## Sample Credential Providers Found on Windows 11

| Provider Name | Purpose |
|--------------|---------|
| PasswordProvider | Traditional username/password sign-in |
| NGC Credential Provider | Windows Hello PIN |
| FaceCredentialProvider | Windows Hello Face Recognition |
| FIDO Credential Provider | FIDO2 Security Key authentication |
| Smartcard Credential Provider | Smart Card authentication |
| Smartcard WinRT Provider | Modern Smart Card integration |
| PicturePasswordLogonProvider | Picture Password sign-in |
| Cloud Experience Credential Provider | Microsoft Account and OOBE experiences |
| WinBio Credential Provider | Windows Biometric Framework |
| TrustedSignal Credential Provider | Device trust and risk signals |
| Second Authentication Factor Credential Provider | Additional authentication factors |

---

## Intune Use Cases

If you need to disable a specific sign-in method, locate its CLSID and add it to the **Exclude credential providers** policy in Intune.

### Example: Disable Password Sign-in

```text
{60b78e88-ead8-445c-9cfd-0b87f74ea6cd}
```

### Example: Disable Windows Hello PIN

```text
{D6886603-9D2F-4EB2-B667-1971041FA96B}
```

> **Important:** Always test on pilot devices before deployment. Excluding all available credential providers can prevent users from signing in to Windows.

---

## Useful Registry Locations

### Credential Providers

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers
```

### CLSID Details

```text
HKCR\CLSID\<GUID>
```

### Credential Provider Filters

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Provider Filters
```

---

## Troubleshooting Tips

### List Registered Credential Providers

```powershell
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers"
```

### Check Credential Provider Filters

```powershell
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Provider Filters"
```

### Verify a Specific CLSID

```powershell
Get-Item "Registry::HKEY_CLASSES_ROOT\CLSID\{60b78e88-ead8-445c-9cfd-0b87f74ea6cd}"
```

---

## Summary

Credential Provider CLSIDs are the identifiers Windows uses to expose sign-in methods such as passwords, Windows Hello PIN, biometrics, smart cards, and FIDO2 security keys.

For Intune administrators, understanding these CLSIDs is essential when:

- Configuring authentication policies
- Restricting sign-in options
- Troubleshooting Windows logon issues
- Deploying secure authentication standards
- Managing passwordless authentication initiatives

Using the registry locations and PowerShell commands in this guide, administrators can quickly identify credential providers and determine which CLSIDs should be included or excluded in their Windows authentication policies.
