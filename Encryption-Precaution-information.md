# Encryption

## Master password:

All passwords are encrypted using standard secure encryption. Your stored master password is encrypted with two million passes of Pythons built in [`PBKDF2-HMAC-SHA-256`](https://en.wikipedia.org/wiki/PBKDF2) encryption technique, the 1.5 million passes will help cut down on bruteforce attempts by slowing down the hashing, the hashing takes around 1.5 seconds before the hashed value of the password is stored. An example of the stored master password looks like so:

```
��nT���ڋW�=1GHfgjmeb4RVC0rnBtLbeDdkEDEgShjCO5NKlDXF-85wY=�WC`����G�zS:44
```

## Master key:

A master key is generated when you first initialize the program. The master key is used to encrypt the stored passwords in the database, without the master key, nobody can decrypt the passwords in the database. 

The master key is between 100-500 characters long, is salted with a unique salt and encrypted using [`AES-256-CBC`](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard).

An example of your generated master key, looks like so:

```
XX1RDtOboCkxL/SfG1dxtgnJv/tvFUAkcGaTG2mLpxe8fm6BgGoaFwX5RmAcTtJQ9zTt+OfGr/Esul//9RLH4545E/DspYCgmIfjjBtdmIAWwI8JKby6E6x1nSO04Pwily3GB8N+ude+dOVXvV42/aEt9c2ml+Xw+7RvRSR2yuZuE3lXYn7KIKCcMLOxJtEeYp1fmiDQVre4FMeuLVAbMQB+X4Eeh1M1sP7OiWoZAhl18zqQYAtbAxz1X0bcAWQ+kSU9LmmaldETWx46HXDZXkWU4MAzG2VlyFZmesMFqde6iUUaxmYWmcuzycsc7YtIdFABx5pD8Blxwr4AqkFE4SR1PiQSJNTXN1harrjo/JBw3zLEl044N7aQLpO8fv7EuKtP3bc8vzjNReoKcnnI3qR+2cHvLviDvswbbqpBMKdJe8GmQ4tstYm/I8BmXoyJvl2GgXuE6xahtGTH92+nWmD5rEAAo2KI4q9uHjvSm9LamjNn42qR2ZAVTwo2I8JZlpv6qn8E48p91wcFiKCokxZGrmQxw8rJ4MImvDhgjBSERsu+8vYQh5N2m30jrbWMRBbnTpHuKiMpvhrQIcO4ZOjMXk++/PqFN2uUvxSDSrU+UadZ4uc+H4bfQNlNUspR17kVmNZ9RmivN3HkuBCe2Erdhyk12N5IbhaT+8HebwmJzX9mJaomsSu2besMzzfUhYr1hRJW0/F/OZZ1muehFejudTTC47H3zyKiJRzc3CuZI0MGwMCnsWHzBwAZmuG0VGEDshhlEmnwvck4JxKRrj+A3x1/nHHpoVAtBRbGheCqB2YQXtZwLuo96wBs1Csh8mZyaNB0I8iNlH1uAhX0Fvk1GSPeQtbZb8hFy/oXR8Y62f/VjgrcwnA+B4R7qCCornV/dClLtrXa/9YxadnWPn9RILtk6rSs5sXdp1hZQYALYEfjJ2105HYcSF3nVL8oL7J7pfqTiI2rRqeR9f5U+m26K1dZsK9vHtAWnJtrWYg3ruB7e7cYbDia5JvQA0sz2MFl3zmbocqVdWoalPZ6sw==
```

## Database file:

All passwords that are stored in the database file are encrypted, the master key will be used to encrypt the password. An example of what the database looks like after encryption, would look like this:
<img width="1571" alt="exampleencryption" src="https://user-images.githubusercontent.com/14183473/42181278-f4a177d0-7dff-11e8-8afa-90b76353259c.png">

As you can see each password is heavily encrypted.

----

# Precautions taken

 - During the first run of the program, the important stored information is checked for a creation time. This creation time is stored in file. If this file does not exist, the program will not run. If the stored last edited times in the file do not match the last edited times on the files the program will assume your system has been compromised and delete all the data in the main directory.
 - With each deleted file, the file is deleted much like how the `shred` command works. It is run through a filling of random data, and then it is run through a filling of NULL bytes, after which it is deleted from the system. This, in theory, makes it practically impossible for the data to be recovered.
 - Each password is encrypted using a key instead of a password. The key is generated from your first initialized password, and will be between 100-500 characters long with 78 bytes of random unique salt.
 - If your entered password hash fails to match the correct password hash three times in a row, all data in the home directory will be deleted with the aforementioned method.
 - Bruteforcing is possible, however with the time it takes to run through the hashing it is not feasible (theoretically).

# Misc information

Letmein uses a cache system that will cache the master password into memory when in use. The cache will only live for 1 0seconds and once the TTL is finished it will recache itself.