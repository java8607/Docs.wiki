## GENKEY
cd C:\Program Files\Java\jdk1.7.0_80\bin

keytool -genkey -alias autentiaCert -keypass claveDeAutentiaCert -validity 365 -storepass claveDeKeyStore

## LIST
keytool -list -storepass claveDeKeyStore
keytool -list -v -alias autentiaCert -storepass claveDeKeyStore

## CSR
keytool -certreq -alias autentiaCert -file autentia.csr -keypass claveDeAutentiaCert -storepass claveDeKeyStore

## Crear Private Root CA

cd  C:\OpenSSL-Win64\bin

openssl genrsa -des3 -out PrivateRootCA.key 4096

openssl req -new -x509 -days 365 -key PrivateRootCA.key -out PrivateRootCA.cer

1. Double Click on the certificate named RootCA.cer
2. Click on “Install Certificate” button at the bottom in the General Tab
3. You will get below screen and click on “Next”
4.Clicking on the next you will get below screen in this select “Place all certificate in the following store” and in the popup window select “Trusted Root certification Authorities” and click “Ok” and Finsh
5.Once you finish importing the new Trusted Root CA into the store you will get below warning appearing into the windows

## Certificado Autofirmado

keytool -genkey -alias server_cert -keyalg RSA -keypass privatepassword -keystore keystore.jks -storepass password ( create a key pair )

keytool -export -alias server_cert -file self-signed.cer -keystore keystore.jks ( export the certificate from keystore keystore into a file, say self-signed.cer

keytool -certreq -v -alias server_cert -file server.csr -keypass privatepassword -storepass password  -keystore keystore.jks

Now double click on the file named “self-signed.cer” and click on “Details” Tab inside details tab click on the “Serial number” on the lower box you will find a hex values something like “‎4f b9 da 8c “

openssl x509 -req -days 365 -in server.csr -CA PrivateRootCA.cer -CAkey PrivateRootCA.key -set_serial 0x4fb9da8c -out server.cer

## Importar certificados 

keytool -import -v -noprompt -trustcacerts -alias rootcacert -file PrivateRootCA.cer -keystore keystore.jks -storepass password

keytool -import -v -alias server_cert -file server.cer -keystore keystore.jks -keypass privatepassword -storepass password

## Modificar clave de la llave

keytool -keypasswd -keystore keystore.jks -alias server_cert
