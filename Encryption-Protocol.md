# Encryption Protocol

Tempora implements a robust encryption protocol to ensure secure communication between the C2 server and clients. This document details the encryption mechanisms and protocols used.

## Key Exchange Protocol

1. **Server Key Generation**
   - Server generates an RSA key pair (2048-bit) at startup
   - Public key is shared with clients during initial connection
   - Private key remains securely stored on the server

2. **Client Key Generation**
   - Client generates symmetric encryption key (Fernet)
   - Client generates HMAC key for message authentication
   - Both keys are encrypted with server's public key

3. **Key Exchange Process**
   ```
   Server                     Client
   ------                     ------
   Generate RSA Keys
   Send Public Key  --------->
                           Generate Symmetric Keys
                           Encrypt with Public Key
   <---------  Send Encrypted Keys
   Decrypt with Private Key
   ```

## Message Encryption

### Symmetric Encryption (Fernet)

- Uses Fernet (AES-128-CBC with PKCS7 padding)
- Each message is encrypted with a unique IV
- Messages include timestamp to prevent replay attacks

### Message Structure

```
+----------------+----------------+----------------+
|   HMAC (32B)   |  Timestamp (8B)|  Encrypted Data|
+----------------+----------------+----------------+
```

1. **HMAC**: SHA-256 HMAC of the entire message
2. **Timestamp**: Unix timestamp in milliseconds
3. **Encrypted Data**: Fernet-encrypted payload

## Security Features

### Message Authentication

- HMAC-SHA256 for message integrity
- Timestamp validation to prevent replay attacks
- Message sequence numbers for ordering

### Key Management

- Regular key rotation (configurable interval)
- Secure key storage using system keyring
- Key backup and recovery procedures

### Transport Security

- TLS 1.3 for Redis communications
- Certificate pinning for server verification
- Perfect forward secrecy

## Implementation Details

### Server-side

```python
class EncryptionManager:
    def __init__(self):
        self.rsa_key = RSA.generate(2048)
        self.fernet_key = Fernet.generate_key()
        self.hmac_key = os.urandom(32)

    def encrypt_message(self, data):
        timestamp = int(time.time() * 1000)
        encrypted = self.fernet.encrypt(data)
        message = timestamp.to_bytes(8, 'big') + encrypted
        hmac = hmac.new(self.hmac_key, message, 'sha256').digest()
        return hmac + message
```

### Client-side

```python
class ClientEncryption:
    def __init__(self, server_public_key):
        self.server_key = server_public_key
        self.fernet_key = Fernet.generate_key()
        self.hmac_key = os.urandom(32)

    def encrypt_keys(self):
        keys = self.fernet_key + self.hmac_key
        return self.server_key.encrypt(keys, padding.OAEP(
            mgf=padding.MGF1(algorithm=hashes.SHA256()),
            algorithm=hashes.SHA256(),
            label=None
        ))
```

## Best Practices

1. **Key Security**
   - Never store keys in plaintext
   - Use system keyring for key storage
   - Implement key rotation policies

2. **Message Handling**
   - Validate message timestamps
   - Check HMAC before processing
   - Implement rate limiting

3. **Transport Security**
   - Use TLS for all communications
   - Implement certificate pinning
   - Monitor for unusual patterns

## Troubleshooting

Common encryption-related issues:

1. **Key Exchange Failures**
   - Verify RSA key pair generation
   - Check network connectivity
   - Validate certificate chain

2. **Message Decryption Errors**
   - Check key synchronization
   - Verify HMAC validation
   - Validate timestamp ranges

## Next Steps

- [Authentication Guide](../security/authentication.md)
- [Security Best Practices](../security/best-practices.md)
- [Troubleshooting Guide](../troubleshooting/common-issues.md) 