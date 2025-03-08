# Product Description

_Current mobile ATM machines are difficult to install, heavy and immobile. We can streamline the design of an ATM terminal, by using an RFC scanner and enabling a user to scan their phone to act as an ATM terminal, this will be secured using biometrics or the pin from the phone._

# Interaction Flow

1. Users navigate to the Web App (JavaScript-based) on their phone.  
2. Users scan their phone (NFC) on the RFID scanner (connected to Arduino).  
3. The web app (on the phone) receives the UID from the laptop via the server.  
4. Web app prompts fingerprint authentication on the phone.  
5. If authentication is successful, the user is taken to the ATM screen within the web app.  
6. User interacts with the ATM UI (checks balance, withdraws cash, etc.).  
7. If the user withdraws cash, the web app notifies the laptop.  
8. Laptop sends a command to the Arduino to turn on a light (simulating cash dispensing).  
9. Transaction is logged, and the system resets for the next user.

# Breaking Down The Core Requirements

- Creating communication between the phone and RFID scanner.
- Authenticating the user via biometrics like face scanning, fingerprint or use pin.
- Creating the front-end interface for the ATM.
- Handling back-end processes regarding the users data and balance.
- Performing the requested operation based on the user’s output (e.g., giving cash, showing balance, depositing cash, etc.).
