#Implementation
Despite having an initial idea of how we wanted to make this application work we have had some revisions to the project from the original implementation plan.

##Original Plan
Use a PCDuino to read an write the NFC cards using the PCDuino NFC Board. We would then use the NFC card to communicate with the QR code reader to start the scan and read the QR code and receive the result back from the reader. The Android application would act as the user interface for this entire system.
###Problems
The issue we had here was deprecated build libraries for the NFC Board, so when we found the new libraries we tried to build on the PCDuino but we soon discovered that the PCDuino we had didn't want to work with the new libraries and in fact we couldn't even build the new libraries on board the PCDuino. We decided at this point that we could read and write a NFC card using an Android Phone so we switched entirely over to that. 
##Implemented Design