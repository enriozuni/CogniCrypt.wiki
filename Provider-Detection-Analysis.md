The static code analysis of CogniCrypt, now supports the detection of the provider used in cryptographic APIs. The moment a provider is detected, the rules for that provider will be fetched and used. If the rules of the detected provider are not present, then the JCA default rules will be used in turn. So far, only the BouncyCastle (BC) provider rules are supported. Additional rulesets from other 3rd party providers will be added in the future.

## What is a provider?

The Java Cryptography Architecture (JCA) has many classes that can be used for adding security features into your code.
Among all these classes, are the ones like _Cipher_, _MessageDigest_, _SecureRandom_ and more which are very important and used for main cryptographic tasks like encryption/decryption, calculating the hash óf a data and so on.
These classes are also known as _engine_ ones. JCA only specifies the interface of these engine classes and their methods, and in turn, providers have to specify the implementation for these classes. JCA also comes with its built-in providers, but this is good for 3rd party providers like BouncyCastle who want to supply their own implementation.

## How is a provider specified?

When creating an object from an engine class, there is no need for calling a constructor like: <br> 
`Object object = new Object();` <br>
Instead, for creating the _Cipher_ object, the statement should be: <br>
`Cipher cipher = Cipher.getInstance(algorithm, provider)`. <br>
The second argument of the method `getInstance()` is for specifying the provider that will be used for constructing this Cipher object. <br>
We can also specify no provider and in turn, JCA will supply a Cipher object implemented from one of their built-in providers. The provider argument can be of type **java.lang.String** or **java.security.Provider**.

More information regarding what a provider is and how to specify it can be found under the following [link](https://docs.oracle.com/javase/8/docs/technotes/guides/security/crypto/CryptoSpec.htmlhttps://docs.oracle.com/javase/8/docs/technotes/guides/security/crypto/CryptoSpec.html#Architecture).

## How to use the provider detection option in CogniCrypt?

In the Eclipse IDE, go to **Window** > **Preferences**. The _Preferences_ dialog box will appear and we then need to go to the CogniCrypt section. A bunch of options will appear and
all we need to do is to tick the `Enable provider detection analysis` checkbox. Hit **Apply** and the next static analysis in CogniCrypt will also check for the provider used.

## How to use a 3rd party provider?

We will take as an example the BouncyCastle (BC) provider since all its rules are implemented. Firstly, we need to add the BC provider at the beginning of the codebase. This is done through the statement: `Security.addProvider(new BouncyCastleProvider());`. <br>
The BC jar has to be downloaded as well. The BC provider jar includes the implementation for all JCA classes such as Cipher, Mac, MessageDigest and so on. Then the BC provider is used in the following way: `Cipher cipher = Cipher.getInstance(algorithm, "BC");`. <br>
The algorithm parameter can be any of the supported algorithms by BC provider who implements the Cipher object.
Different providers support a various number of cryptographic algorithms. One provider can support 10 algorithms for a given crypto object and another provider can support 20 algorithms. <br>
BC provider also gives support for Post-Quantum Computing (PQC) algorithms. For using the PQC algorithms, the following statement should be added at the beginning of the codebase: `Security.addProvider(new BouncyCastlePQCProvider());`. <br>
There is no need to download a separate BCPQC jar since all the algorithms are in the same BC jar. For using the PQC algorithms in BC provider, a similar statement should be typed: <br>
`Cipher cipher = Cipher.getInstance(algorithm, "BCPQC");`. <br>
BouncyCastle also provides implementation regarding the Java Secure Socket Extension (JSSE). JSSE provides a set of packages that enable secure Internet communications.  For using the JSSE provider of BouncyCastle, a separate BC_TLS jar must be downloaded. In here, the following statement should be added at the beginning of the codebase as well: <br>
`Security.addProvider(new BouncyCastleJsseProvider());`. <br>
Then, for using the JSSE implementation of BouncyCastle, the provider is called in the following statement: `SSLContext clientContext = SSLContext.getInstance("TLS", “BCJSSE”);`.

More information on how to install a 3rd party provider (or BouncyCastle in this case) can be found in the following [link](https://justrocketscience.com/post/install-bouncy-castle/).

More information regarding the JSSE BouncyCastle provider can be found in the following [documentation](https://downloads.bouncycastle.org/fips-java/BC-FJA-(D)TLSUserGuide-1.0.3.pdf).
