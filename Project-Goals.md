#Project Goals
The major goal of this project was to find a way to make a sort of two-step verification process to reading the QR code that we might place on the product using NFC Tags, QR Codes and Android Phones.

##Project Benchmarks
* Be able to write a public key to a NFC card
* Be able to write an encrypted message to a QR Code
* Be able to run the encryption of the message on an Android Phone
* Be able to generate a QR Code.
* Be able to read a public key from an NFC card
* Be able to decrypt an encrypted QR code

##Project Success
All benchmarks met, QR code is unreadable to a standard QR code reader application. Without the QR code picking the public key from the NFC card is useless, without the NFC card you cannot decode the QR code rendering it useless. Meaning we have successfully created a secure QR code. With little modification this application would be ready to verify some products.