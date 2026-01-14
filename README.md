
##  Secure TCP Client–Server Application with Hybrid Cryptography

###  Project Overview

This project implements a **secure TCP-based Client–Server application** that integrates **modern cryptographic techniques** to ensure safe communication between connected clients. The system supports **authenticated messaging**, **encrypted private communication**, and **secure file transfer** using a **hybrid encryption model (RSA + AES)**.

The architecture is designed to reflect **real-world secure communication systems**, combining performance, security, and modularity.

---

### System Architecture

The application is divided into two main components:

* **Server**

  * Manages client connections using `TcpListener`
  * Stores client IDs and their RSA public keys
  * Routes broadcast and private messages
  * Encrypts and distributes files securely

* **Client**

  * Connects to the server via `TcpClient`
  * Generates a unique client ID and a **2048-bit RSA key pair**
  * Sends its public key to the server upon connection
  * Verifies digital signatures and decrypts received data

A shared helper class, **`CryptoHelper`**, encapsulates all cryptographic operations, improving code clarity and reusability.

---

### Cryptographic Implementation (Code Analysis)

####  RSA Key Exchange

Each client generates an RSA key pair at startup and sends the **public key** to the server:

```csharp
rsa = RSA.Create(2048);
clientId = Guid.NewGuid().ToString();
writer.WriteLine($"PUBKEY|{clientId}|{rsa.ToXmlString(false)}");
```

**Analysis:**
This approach enables secure identity representation and allows encrypted communication without exposing private keys. While simple, it effectively demonstrates asymmetric key distribution over TCP.

---

#### Digitally Signed Broadcast Messages

Broadcast messages are sent in plaintext but include a **digital signature** for integrity and authenticity:

```csharp
byte[] signature = rsa.SignData(
    msgBytes,
    HashAlgorithmName.SHA256,
    RSASignaturePadding.Pkcs1
);
```

On the client side, the signature is verified using the sender’s public key.

**Analysis:**
This ensures that messages are not altered in transit and confirms the sender’s identity. It mirrors real-world systems where integrity is required without full encryption.

---

####  Encrypted Private Messaging

Private messages are encrypted using the **receiver’s RSA public key** and include a digital signature:

```csharp
byte[] encrypted = CryptoHelper.EncryptRSA(msgBytes, receiverPublicKey);
```

The receiver decrypts the message using their private key.

**Analysis:**
This guarantees **confidentiality**, ensuring that only the intended recipient can read the message. RSA is used only for small payloads, respecting its computational limitations.

---

#### Secure File Transfer with AES

For large data transfers, the server:

1. Compresses the file using **GZip**
2. Encrypts the data using **AES**
3. Encrypts the AES key with the client’s RSA public key
4. Sends both to the client

**Analysis:**
This hybrid approach reflects industry standards:

* **AES** provides speed and efficiency
* **RSA** securely exchanges the symmetric key
  Only the intended client can decrypt and access the file.

---

###  Client Management

Clients can request a list of connected users and their public keys:

```csharp
GETCLIENTS
```

**Analysis:**
This enables secure peer-to-peer encrypted communication while keeping key management centralized at the server.

---

### Security & Design Considerations

* Hybrid encryption improves scalability and performance
* Digital signatures provide message authenticity
* Modular design (`CryptoHelper`) improves maintainability
* TCP ensures reliable, ordered data transmission

---

### Conclusion

This project demonstrates a **practical and well-structured implementation of secure network communication**. By combining **RSA, AES, digital signatures, compression, and TCP networking**, it provides a realistic foundation for secure messaging and file-sharing systems used in modern applications.

---
<img width="975" height="419" alt="image" src="https://github.com/user-attachments/assets/5a7a7464-3059-4fb6-9cd2-ffbd9e45208f" />

