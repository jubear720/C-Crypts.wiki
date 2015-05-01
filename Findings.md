#Project findings
This will explore the findings of our Cyber-security project

##Encrypted QR Code
The encrypted QR code was useless provided that you didn't have the key, so if a company wanted they could easily encode a temporary key for a symmetric or asymmetric algorithm for the QR code with the sensitive information on it using a RSA algorithm that could only be unlocked using the NFC card carrying the companies well know public key. This wold allow a very secure two step authentication method for ensuring that you haven't purchased a counterfeit product from an unreliable source.

##NFC Card
The NFC card works wonderfully as a method of passing a public key from one location to another, so if we needed to use this it would work great. One concern we had was the fact that there really is no way to make the card stop broadcasting but ultimately we decided that since it would be carrying data that was already public it shouldn't make a big difference. Ultimately this adds to the security of the system since nobody really looks for a key and this would be one of the last things to go so the QR code on the product would never match a public key.