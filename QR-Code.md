#QR Codes
One of the fundamental components of this project was the QR code that we would be storing a key value in (in this case we just used a simple string since QR codes require strings and we have code to take a key value to a string).

##About
QR codes were originally created by the Japanese automotive industry to store large amounts of data for their assembly line production. [(1)](https://github.com/jbrackins/C-Crypts/wiki/Sources#1-httpenwikipediaorgwikiqr_code) They are in essence a two-dimensional bar code, which means they can store a lot of data in a little space. They are only designed to carry string values such as a name, or a website address.

##Generating the QR Code
We used the ZXing libraries from their core directory which can be downloaded at <http://repo1.maven.org/maven2/com/google/zxing/android-core/3.2.0/> as the android-core-3.2.0.jar file. We also used a couple of their functions most notably their QRCodeEncoder which is found at <https://github.com/zxing/zxing/blob/master/android/src/com/google/zxing/client/android/encode/QRCodeEncoder.java>. This allowed us to generate our own QR codes inside our application instead of needing to generate it in another application. Due to the nature of the RSA algorithm we make the original text completely unreadable, this means that if anyone tries to decode what the QR code says they will fail simply because they don't have the public key to decode the message. Depending on the size of the RSA number used, we should have a secure message that can't be cracked too easily.

##Reading the QR Code
To read the QR code we felt that it would be best to use the ZXing application, so when the user wants to scan the QR code we launch their application and wait for a response back, when we get one we see if we have a public key from NFC and if we do we set to work decoding that QR code to display the message to the user, if we don't we simply display the encrypted message from the QR code.