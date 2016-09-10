Recently a customer asked, 
>How do I write my C# application so that it will validate a MongoDB server certificate using the CA cert? I want the same validation like if I run the shell like this: `mongo --ssl --sslCAFile mongodb-cert.crt --host MacBook-Pro.local`

To perform this validation in our application code, we need to implement a ServerCertificateValidationCallback method and stick that into the SslSettings for our MongoClient.

(Note: this example was done using Mono 4.2.1 on OSX)





