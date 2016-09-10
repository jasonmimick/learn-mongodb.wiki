Recently a customer asked, 
>How do I write my C# application so that it will validate a MongoDB server certificate using the CA cert? I want the same validation like if I run the shell like this: `mongo --ssl --sslCAFile mongodb-cert.crt --host MacBook-Pro.local`

To perform this validation in our application code, we need to implement a [ServerCertificateValidationCallback](https://msdn.microsoft.com/en-us/library/office/bb408523(v=exchg.140).aspx) method and stick that into the SslSettings for our MongoClient.

(Note: this example was done using Mono 4.2.1 on OSX)

Before getting to the code, let's first examine how we're running MongoDB. Here is the config file:

    $more mongod.conf
    storage:
       dbPath: /db/data
    net:
       port: 25000
    ssl:
       mode: requireSSL
       PEMKeyFile: /Users/jmimick/work/netbrain/ssl/mongodb.pem
       #CAFile: mongodb-cert.crt
    systemLog:
       destination: file
       path: /db/data/mongod.log
    processManagement:
      fork: true

We are only specifying a PEM file, not the CA file. This means the `mongod` won't be able to validate client certificates.

But, if we want our clients to validate the server, we need to install the CA file on the application server (since that CA file was used to generate the `mongod.pem`).
One the application server, since it's a C# app we use the Windows `certmgr` tool:

    $certmgr -add -c Trust mongodb-cert.crt
    $certmgr -list -c Trust
    Mono Certificate Manager - version 4.2.1.0
    Manage X.509 certificates and CRL from stores.
    Copyright 2002, 2003 Motus Technologies. Copyright 2004-2008 Novell. BSD licensed.

    Self-signed X.509 v3 Certificate
       Serial Number: 600163916B3906C600
       Issuer Name:   C=US, S=New York, L=Wilton, O=Internet Widgits Pty Ltd, CN=MacBook-Pro.local
       Subject Name:  C=US, S=New York, L=Wilton, O=Internet Widgits Pty Ltd, CN=MacBook-Pro.local
       Valid From:    8/31/2016 6:58:46 PM
       Valid Until:   8/31/2017 6:58:46 PM
       Unique Hash:   7123F2BBF0E298B3CD44F8567DCC175155DEE50A31B1DA93473BCCA8024D66B0

Now, for the application code. The snippet below shows a delegate implementation to handle the server certificate validation. 

```c#
clientSettings.SslSettings.ServerCertificateValidationCallback =
   delegate (object s, X509Certificate certificate, X509Chain chain, SslPolicyErrors sslPolicyErrors) {
      Console.WriteLine("ServerCertificationValidationCallback\n-------------------------------------");
      viewCertInfo(chain, certificate);

      if ( sslPolicyErrors != SslPolicyErrors.None ) {
          Console.WriteLine("Got SslPolicyError: " + sslPolicyErrors );
	  if ( sslPolicyErrors == SslPolicyErrors.RemoteCertificateNameMismatch ) {
	     // log this? but ok
	  } else {
	    return false;
	  }
     }
    try {
        var c2 = new X509Certificate2(certificate);
        var isValid = c2.Verify();
        Console.WriteLine("isValid = " + isValid);
        return isValid;
    } catch (Exception ve) {
        Console.WriteLine(ve);
        Console.WriteLine("Log this error so can be fixed!");
        return false;
    }
};
```

The complete sample [HelloSSL.cs](https://github.com/jasonmimick/learn-mongodb/blob/master/HelloMongoCSharp/HelloMongoCSharp/HelloSSL.cs) has couple of informational methods to dump out what's in the various Windows certificate stores as well as additional information about the server certificate which gets presented to our application. Finally, this sample code fetches a list of databases from MongoDB to prove that we are really connected.

Now, once we install our CA cert our program runs like this:

```
$mono bin/Debug/HelloMongoCSharp.exe mongodb://localhost:25000/foo?ssl=true

System Certificates
-------------------
Certs in store: AddressBook location: CurrentUser
Certs in store: AuthRoot location: CurrentUser
Certs in store: CertificateAuthority location: CurrentUser
Certs in store: Disallowed location: CurrentUser
Certs in store: My location: CurrentUser
Certs in store: Root location: CurrentUser
Found cert:
[Subject]
  CN=MacBook-Pro.local, O=Internet Widgits Pty Ltd, L=Wilton, S=New York, C=US

[Issuer]
  CN=MacBook-Pro.local, O=Internet Widgits Pty Ltd, L=Wilton, S=New York, C=US

[Not Before]
  8/31/2016 2:58:46 PM

[Not After]
  8/31/2017 2:58:46 PM

[Thumbprint]
  2F01DA0F320FA7CC87142CD4B6C48BC966804A52


Certs in store: TrustedPeople location: CurrentUser
Certs in store: TrustedPublisher location: CurrentUser
Certs in store: AddressBook location: LocalMachine
Certs in store: AuthRoot location: LocalMachine
Certs in store: CertificateAuthority location: LocalMachine
Certs in store: Disallowed location: LocalMachine
Certs in store: My location: LocalMachine
Certs in store: Root location: LocalMachine
Certs in store: TrustedPeople location: LocalMachine
Certs in store: TrustedPublisher location: LocalMachine
Attempting connection to: mongodb://localhost:25000/foo?ssl=true
ServerCertificationValidationCallback
-------------------------------------
Server Certificate Info
-----------------------
Publickey=3082010A0282010100DC9F5815BEE340122C51FC9666F6269E7D9758D7439E1641A7E97A7962739CFEF213C40D6FC980465D174B9E53397C1AA7EC31DD043C1F1314909D84FA7CAABEDAA08651A6BB336FACF95AB0661DD35B0DDF847A985FFB660E8FF956DF36DF8A2D334F00A97B572E840324E90EA1145BE60579C97C1DE59995DDCD052734F2E2833FAF3B1A810A3D967D5F12EA2C4F90AD3907C50F4DCD3B0DD2A66EDE1C1E62A505C47EE1DD33FCE616B1D87D22244D18A03D317141D4036F8545BEB4F61C5699E20801081FA38BCE005BB0D45EB1F34C2754B45C5D5C9CE2ABEB4441A97A8DE3281E763D7C507256AC352F25C6AA8A33C6E41842E3BFD480E63D0FF8ED1E590203010001
Cert Hash=2F01DA0F320FA7CC87142CD4B6C48BC966804A52
Got SslPolicyError: RemoteCertificateNameMismatch
isValid = True
Databases
---------
foo
local
test
Press <return> to exit.
```

Which looks good. But how can we be sure this is really working. Let's switch the `pem` file used by the MongoDB to another for which we have _not_ installed the CA certificate using `certmgr`.

```
$ps -ef | grep mongod
  502 81686     1   0  9:46AM ??         0:08.72 ./mongodb-osx-x86_64-3.2.9/bin/mongod -f mongod.conf
$kill 81686
$more mongod.conf
...
   ssl:
      mode: requireSSL
      PEMKeyFile: /Users/jmimick/work/netbrain/ssl/some-other.pem
...
$./mongodb-osx-x86_64-3.2.9/bin/mongod -f mongod.conf
2016-09-10T10:07:53.898-0400 W CONTROL  [main] No SSL certificate validation can be performed since no CA file has been provided; please specify an sslCAFile parameter
about to fork child process, waiting until server is ready for connections.
forked process: 82089
child process started successfully, parent exiting
```

And now when we run the application:

```
...
Server Certificate Info
-----------------------
CN=*, O=Internet Widgits Pty Ltd, L=Burlington, S=MA, C=US->UntrustedRoot
Publickey=3082010A0282010100927C243A8E99AFEB6540027E3B6F19EEE461401E14721B58C896386258CACF933C93117ABBC4AB24FA9E01727FEA02B5E028A1D65CC7E1B36F3790AF1976C348F19DCCCCFE129C7C0BE2FA574CC40EB4C1559658DB1AC1B8497004A6531CE0817A8309791AADEFC83DB36095E7492222FA84E6D2B15F946E514552FCBDA96F0FFA0A18A6E8C60E19F936A15D1D3E4EC1339AB3AE294077602E614DB0CAB0E8E77699959F90F8CD061E3A090A2B6D35D84C26C2C6321EF7AF180E3B7303E3C0F617A7F137AC8F851EB89FF52A98C5B4EABF3FC110897EDA53B1B999374F168648482538398CB14D707A10D4CD18D6A6A22FABEC3ED570F974698523E200CEABBB0203010001
Cert Hash=8E21BA47228B3CDD294CB8644D7A42FFD472800C
Got SslPolicyError: RemoteCertificateChainErrors
isValid = False
```

This concludes our example. 