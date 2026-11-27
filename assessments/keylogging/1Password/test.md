1. Start the test environment
2. Start the keylogger
3. Add the extension https://chromewebstore.google.com/detail/aeblfdkhhhdcdjpifhhbdiojplfjncoa
4. Open the extension
5. Login to a test account
6. Observe how the keylogger captured all important information:
   1. Email
   2. Secret Key
   3. Password

Assuming the attacker has remote access, the attacker can:
- Unlock the vault using the keylogged password.

Hardware Security:
- 1Password seems to have hardware security features, but it seems to only be for initial login.
  - Once logged in, with additional malware such as a RAT, the attacker can access the vault by just entering the keylogged password.

Ability to separate vaults:
- Once logged in, you can seem to just switch to and access any vault on your account.
    - There seems to be no way to secure one vault from another once logged in.