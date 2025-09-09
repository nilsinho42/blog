# Seeting Up Snowflake Key Pair Authentication with DBT
- I am taking the [dbt fundamentals](https://learn.getdbt.com) course from dbt labs
- But the course uses username and password authentication to connect to Snowflake, which is not the best practice and not the standard for production environments
- How to set up key pair authentication with dbt? This is what I am going to show you here
- My first approach was to follow the [official documentation](https://docs.snowflake.com/en/user-guide/key-pair-auth) from Snowflake.
    - Although the documentation is good, it was not straightforward working with dbt
    - For example, after attempting to connect with dbt, it was failing with the error: 
    ```
    1 check failed: dbt was unable to connect to the specified database. 
    The database returned the following error: 
    >Database Error ('Could not deserialize key data. The data may be in an incorrect format, the provided password may be incorrect, it may be encrypted with an unsupported algorithm, or it may be an unsupported key type (e.g. EC curves with explicit parameters).', 
    
    [<OpenSSLError(code=503841036, lib=60, reason=524556, reason_text=unsupported)>]) 
    
    Check your database credentials and try again. For more information, visit: https://docs.getdbt.com/docs/configure-your-profile.
    ```
    - Initially, I thought the problem was with the private key format, so I tried different formats, but it did not work
- After some research, *I found out that the problem was* not with the private key format, not with the encryption, but **with the account name in the Snowflake account that is used by dbt to connect**
- In the dbt tutorial, the account name it tells you to use is different from the actual account name you should use
    - NOTE: I have tested for Azure and AWS Snowflake accounts
    - NOTE: The connection also fails with username and password authentication if you use the wrong account name!
- Let's cut to the chase, here is how to set up key pair authentication with dbt for Snowflake
## Step 1: Create the public and private keys
- You can use OpenSSL to create the public and private keys, but you need to have OpenSSL installed in your machine
    - if you don't have it installed, you can follow the instructions in the [official OpenSSL website](https://www.openssl.org/source/)
    - if you are using mac OS, you can install it using Homebrew: `brew install openssl@3`
- After having OpenSSL installed, you can create the keys, but there are two options:
    1. create the private key with a passphrase (more secure, but you need to provide the passphrase when connecting with dbt)
    2. create the private key without a passphrase (less secure, but you don't need to provide the passphrase when connecting with dbt)
- Option 1: create the private key WITH a passphrase
```bash
# create the private key WITH passphrase
openssl genrsa 2048 | openssl pkcs8 -topk8 -v2 des3 -inform PEM -out rsa_key.p8
# create the public key
openssl rsa -in rsa_key.p8 -pubout -out rsa_key.pub
# copy the content of the public key to use in Snowflake
cat rsa_key.pub | pbcopy  # macOS
cat rsa_key.p8 | pbcopy  # macOS
```
- Option 2: create the private key WITHOUT a passphrase
```bash
# create the private key WITHOUT passphrase
openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -out rsa_key.p8 -nocrypt
# create the public key
openssl rsa -in rsa_key.p8 -pubout -out rsa_key.pub
# copy the content of the public key to use in Snowflake
cat rsa_key.pub | pbcopy  # macOS
cat rsa_key.p8 | pbcopy  # macOS
```
## Step 2: Add the public key to the Snowflake user
- You need to add the public key to the Snowflake user that you will use to connect
- Access Snowflake using the web interface or any SQL client
- Run the following command to add the public key to the user (replace `<YOUR_PUBLIC_KEY>` with the content of the public key you created in step 1, and replace `<YOUR_USERNAME>` with your Snowflake username):
```sql
ALTER USER example_user SET RSA_PUBLIC_KEY='MIIBIjANBgkqh...';
```
![Adding public key to Snowflake](images/dbt-snowflake-credentials-8.png)
- NOTE: You don't need to add the `-----BEGIN PUBLIC KEY-----` and `-----END PUBLIC KEY-----` lines, just the content in between
## Step 3: Create a new dbt connection
- In dbt GUI, go to Settings and Connections to setup a new connection, as per the image below:
![Setting new connection with dbt](images/dbt-snowflake-credentials-6.png)
- In the connection type, select Snowflake
- Pick any name for the connection, e.g., `snowflake_kpa`:
![Filling connection type and connection name](images/dbt-snowflake-credentials-4.png)
- In the account field, you need to provide the correct account name, which is different from the one provided in the dbt tutorial
- **[WRONG!!!] In dbt tutorial, it tells you to use one of the options highlighted in the image below, but none of them worked for me**
![Wrong instruction in dbt tutorial](images/dbt-snowflake-credentials-5.png)
- **[CORRECT!!!] The correct account name is the one you can find in the Snowflake web interface, in account details**
- To find the Snowflake account details, follow this:
![Finding the Account Details in Snowflake](images/dbt-snowflake-credentials-2.png)
- In the account details page, you will find the account identifier, which is the one you need to use in dbt
![Account Identifier for dbt connection in Snowflake](images/dbt-snowflake-credentials-3.png)
- After the connection is correctly set up, you should be able to connect to Snowflake using key pair authentication

## Step 4: Integrate the dbt connection using Snowflake key pair authentication
- Correctly pick the connection for which you want to use key pair authentication and input the correspoding username for the key pair created:
- Then copy the private key content (including the `-----BEGIN ENCRYPTED PRIVATE KEY-----` and `-----END ENCRYPTED PRIVATE KEY-----` lines) and paste it in the private key field
- If you created the private key with a passphrase, you need to provide the passphrase in the private key passphrase field
- Finally, test the connection, and if everything is correct, you should be able to connect to Snowflake using key pair authentication
![Provide the username, private key and passphrase, and test the connection](images/dbt-snowflake-credentials-7.png)