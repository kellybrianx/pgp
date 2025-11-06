# PGP Public Key for Brian Kelly

This repository contains my PGP public key for secure communication.

## Key Fingerprint

```
A071 2DC8 92F0 5D32 5355 CE9F 1A9F 0D4D 7E81 68F9
```

**Email:** kelly.brianx@gmail.com

## Verifying the Fingerprint

Before using this public key, you should verify that the fingerprint matches what you expect. This ensures you're using the correct key and haven't downloaded a tampered version.

### Method 1: Using GPG Command Line

1. Import the public key:
   ```bash
   gpg --import brian_public.asc
   ```

2. Display the fingerprint:
   ```bash
   gpg --fingerprint kelly.brianx@gmail.com
   ```

3. Verify the fingerprint matches:
   ```
   A071 2DC8 92F0 5D32 5355 CE9F 1A9F 0D4D 7E81 68F9
   ```

### Method 2: Direct Fingerprint Check

You can also check the fingerprint directly from the key file:
```bash
gpg --with-fingerprint --with-colons brian_public.asc | grep "^fpr:" | cut -d: -f10
```

This should output: `A0712DC892F05D325355CE9F1A9F0D4D7E8168F9`

### Method 3: Using Keybase or Other Key Servers

If this key is also published on key servers, you can verify the fingerprint matches across different sources.

## Encrypting Files for Me

Once you've verified the fingerprint, you can encrypt files that only I can decrypt using my public key.

### Step 1: Import the Public Key

```bash
gpg --import brian_public.asc
```

### Step 2: Encrypt a File

To encrypt a file for me, use one of these methods:

#### Encrypt a File (Binary Format)
```bash
gpg --encrypt --recipient kelly.brianx@gmail.com --output encrypted_file.gpg your_file.txt
```

#### Encrypt a File (ASCII Armored Format - Recommended)
```bash
gpg --encrypt --armor --recipient kelly.brianx@gmail.com --output encrypted_file.asc your_file.txt
```

The ASCII armored format (`.asc` extension) is recommended as it's text-based and easier to share via email or other text-based channels.

#### Encrypt Using Key ID
You can also use the key ID (last 16 characters of the fingerprint):
```bash
gpg --encrypt --armor --recipient 7E8168F9 --output encrypted_file.asc your_file.txt
```

### Step 3: Verify Encryption

After encryption, you can verify the file was encrypted correctly:
```bash
gpg --list-packets encrypted_file.asc
```

You should see information about the encrypted packet, including the recipient key ID.

## Additional Notes

- **Never share your private key** - Only the public key should be shared
- **Verify fingerprints** - Always verify the fingerprint matches before using a key
- **Key ID**: The short key ID is `7E8168F9` (last 8 characters of the fingerprint)
- **Long Key ID**: `1A9F0D4D7E8168F9` (last 16 characters of the fingerprint)

## Security Best Practices

1. Always verify the fingerprint through a secure channel (in person, phone call, etc.)
2. Check that the fingerprint matches across multiple sources if available
3. Use ASCII armored format (`.asc`) for easier sharing via email or messaging
4. Keep your private key secure and backed up

## Contact

If you need to verify this key or have questions, contact me at: kelly.brianx@gmail.com

