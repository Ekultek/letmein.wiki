# Should I use letmein?

Before we get into whether or not you should use letmein to store your passwords we need to first evaluate your needs. Answer the following questions on your own:

 - **_Am I comfortable with my hash master password being stored in my home directory?_**
 - **_Can I afford to lose all my passwords if letmein decides that my computer is compromised?_**
 - **_Am I a security expert who has assessed my computer system and am 100% sure that my system is not vulnerable?_**

If you answered `no` to any of those questions, then letmein is not for you. Letmein is a lightweight password manager that has a significant security issue in it, the master hash is stored in your home directory. It is possible, that someone can edit the master hash in order to decrypt all passwords in the database file. There are security measures taken to mitigate this possibility, and you can read them [here](https://github.com/Ekultek/letmein/wiki/Encryption-Precaution-information#precautions-taken), but the methods provided are not 100% fool proof. However, letmein does exactly what all other password managers do, it creates an encryption key from a provided master password, encrypts the provided passwords from that generated encryption key, stores the master password hash to identify against a provided password, and stores encrypted data.