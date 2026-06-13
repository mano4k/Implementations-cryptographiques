Baccalauréat en informatique — UQAC | 2024
github.com/mano4k/Implementations-cryptographiques

Implémentation de primitives cryptographiques symétriques via l'API JCE (Java Cryptography Extension) :


Chiffrement DES en modes ECB et CBC, avec gestion manuelle et automatique de l'IV
Chiffrement basé sur mot de passe (PBE) avec dérivation de clés PBKDF2/HmacSHA1 et AES-128
Comparaison des modes sécurisés vs insécurisés (ECB vs CBC, MD5-DES vs AES-PBKDF2)


Stack : Java 8+, JCE (javax.crypto), SecureRandom, PBKDF2WithHmacSHA1
