JSON is more compact than XML(SAML)
JSON and SAML use the public/ private key where Simple Web Token(SWT) does not
JSON creates objects naturally whereas XML does not

When the user logs in a JSON web token will be returned


JWT can use signed and/or encrypted: Meaning if the private key is known it doesn't matter. It is not secure, if the private key is unknown then it is very secure. 

JWT doesn't care about encryption only authentication

JWT is not secure initially but there is built in features

How it works
1) A client sends an Oath request 
2) The OAuth sends a token to the app
3)The token is used to sign in 


To create a signature: encoded header + encoded payload + secret + an algorithm + sign

The header contains the type of token and algorithm