# Welcome to the List.ly wiki!

This wiki provides an comprehensive overview of the REST API List.ly uses

## Authentication
The API requires JWT tokens, as indicated in .sample.env .
To generate a sample JWT Secret Key, run 
```
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```
and paste the generated key into your .env