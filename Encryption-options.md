When using the Kount SDK all credit card information, by default, uses the KHASH encryption method
where the credit card information is irreversibly hashed prior to transmission from the merchant to Kount.

### The following encryption options are available.

**KHASH** Kount proprietary hash used to hash the credit card number before passing it to Kount. The
hashing algorithm source code can be found in each one of the SDKs or can be requested from Kount.

PTYP=CARD PENC=KHASH.  
Output - BIN + 14 alpha-numeric characters.  
Example - 123456A12C34E56G7DFG