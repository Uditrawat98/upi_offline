# UPI Offline Mesh — Demo
😀 😊 
A Spring Boot backend that demonstrates **offline UPI payments routed through a Bluetooth-style mesh network**. You're in a basement with zero connectivity. You send your friend Rs. 500. Your phone encrypts the payment, broadcasts it to nearby phones, and the packet hops device-to-device until *some* phone walks outside, gets minimum internet(4G/5G), and silently uploads it to this backend. The backend decrypts, deduplicates, and settles.

I will be creating the **server side** of that system, plus a software simulator of the mesh to see whole flow on a single laptop without any real Bluetooth hardware.

---
