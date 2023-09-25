### Readings: Data file encryption

***

1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?

For confidentiality, I would implement encryption on file transfers for date-at-rest and data-in-transit. For integrity, I would use hash functions and digital signatures and a secure file transfer protocol like HTTPS. For availability, set up a server fail-over (High Availability cluster) such as active-passover in case the main server were to go down.    

***

2. Explain how hashing verifies data integrity using non-technical terms.

I would explain it as like having an important package being delivered, the sender would have the ability to know if the package was altered in any way by having a magical device in the box. With this hash thats attached, a person will know it any content was altered. 

***

3. How is hashing and encryption different?

Hashing is primarily used to protect the integrity of data that it's not tampered with, while encryption is used to make sure that data is protected confidentiality. This process will involve scrambling the data into a different format to become unscrambled once the receiver gets the data safely. 
