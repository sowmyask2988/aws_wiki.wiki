* Types
  * AWS managed keys
    * aws/sns
    * aws/sqs
    * aws/secretsmanager
    * aws/ebs
    * aws/rds
  * Customer managed keys
    * Key rotation => Automatically rotate this CMK every year.
    * key specs for CMK
      * Symmetric CMKs (default; encryption and decryption)
        * SYMMETRIC_DEFAULT
      * RSA key specs (encryption and decryption -or- signing and verification)
        * RSA_2048
        * RSA_3072
        * RSA_4096
      * Elliptic curve key specs
        * Asymmetric NIST-recommended elliptic curve key pairs(signing and verification)
          * ECC_NIST_P256 (secp256r1)
          * ECC_NIST_P384 (secp384r1)
          * ECC_NIST_P521 (secp521r1)
        * Other asymmetric elliptic curve key pairs (signing and verification)
          * ECC_SECG_P256K1 (secp256k1), commonly used for cryptocurrency. 
 * Custom key stores
  * You can store your KMS customer master keys (CMKs) in a custom key store instead of the standard KMS key store.
  * Custom key stores are created using an AWS CloudHSM cluster that you own and manage.
  * This provides direct control of the hardware security modules (HSMs) that generate the key material for your CMKs and perform cryptographic operations with them. 