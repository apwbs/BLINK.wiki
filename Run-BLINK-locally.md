- [Set the environment](#set-the-environment)
- [Initialize the BLINK application](#initialize-the-blink-demo-application)
- [Document ciphering](#document-ciphering)
- [Access to data](#access-to-data)

## Set the environment
After deploying the contract, move to the `BLINK/src` folder and open the .env file with a text editor as follows
```terminal
edo@docker-container:/BLINK/src#:~$ nano .env
```
(The container comes endowed with `nano`, but feel free to install alternative IDEs of your choice).
Below, you can find a default example of which entries the file must contain:
```python
# Smart Contract Address
CONTRACT_ADDRESS_BLINK="<smart_contract_address>"

# Environment variables
HEADER=64
SERVER_SNI_HOSTNAME="<common_name>"

# Fill in the following names, addresses and keys
AUTHORITY1_NAME="<name1>"
AUTHORITY1_ADDRESS="<address1>"
AUTHORITY1_PRIVATEKEY="<key1>"

AUTHORITY2_NAME="<name2>"
AUTHORITY2_ADDRESS="<address2>"
AUTHORITY2_PRIVATEKEY="<key2>"

AUTHORITY3_NAME="<name3>"
AUTHORITY3_ADDRESS="<address3>"
AUTHORITY3_PRIVATEKEY="<key3>"

AUTHORITY4_NAME="<name4>"
AUTHORITY4_ADDRESS="<address4>"
AUTHORITY4_PRIVATEKEY="<key4>"

CERTIFIER_ADDRESS="<address5>"
CERTIFIER_PRIVATEKEY="<key5>"

# Add addresses and private keys of the actors involved in your run below (change the actor names, if need be)
MANUFACTURER_ADDRESS="<address6>"
MANUFACTURER_PRIVATEKEY="<key6>"

INTERNATIONAL_SUPPLIER_ADDRESS="<address7>"
INTERNATIONAL_SUPPLIER_PRIVATEKEY="<key7>"

NATIONAL_CUSTOMS_ADDRESS="<address8>"
NATIONAL_CUSTOMS_PRIVATEKEY="<key8>"

INTERNATIONAL_CUSTOMS_ADDRESS="<address9>"
INTERNATIONAL_CUSTOMS_PRIVATEKEY="<key9>"

INTERNATIONAL_CARRIER_ADDRESS="<address10>"
INTERNATIONAL_CARRIER_PRIVATEKEY="<key10>"
```
Here we have the association between private keys and addresses to the core components of BLINK and its actors (please find more information about their functionalities on the [MARTSIA conference paper](https://arxiv.org/abs/2303.17977), on the [MARTSIA extended paper](https://arxiv.org/abs/2308.03791)), and on the [BLINK journal article](https://doi.org/10.1186/s40854-025-00880-y).

The constants associated with the actors are all in the form `<ACTOR>_ADDRESS` and `<ACTOR>_PRIVATEKEY`.

**Notice** that the private keys are _not_ supposed to be stored in a file in-clear in production environments. We do so in this demo for the sake of simplicity.

By default, the file should appear as follows
```python
# Smart Contract Address
CONTRACT_ADDRESS_BLINK="0x15F41243778fD566483284bF5303c618d1005557"

# Environment variables
HEADER=64
SERVER_SNI_HOSTNAME="DI-Sapienza"

# Names, addresses and keys
AUTHORITY1_NAME="AUTH1"
AUTHORITY1_ADDRESS="0x34dD69FD8922D3DA1FF0F0fdfEd1f59dc0d0A053"
AUTHORITY1_PRIVATEKEY="0x3cebcf17c5578bc885f60248c893f720873718bf3e8e635f4cb470eb128c21f1"

AUTHORITY2_NAME="AUTH2"
AUTHORITY2_ADDRESS="0x7905929b52E9b8d8a4B7F31eB626061C88F400D1"
AUTHORITY2_PRIVATEKEY="0xad0d43f9300b71477fb59e7e1259f02d66ecc3aa8d4cec7178a893ce3f141168"
 
AUTHORITY3_NAME="AUTH3"
AUTHORITY3_ADDRESS="0x82FD54e34481C83471A28272879FcB7466975a9D"
AUTHORITY3_PRIVATEKEY="0xb2cad10e8cfea10656f6fad388ff9504094c08c2b5613cf957b928d76c6cfa4c"

AUTHORITY4_NAME="AUTH4"
AUTHORITY4_ADDRESS="0x4B1B5f44b6079CC8d59620E335df20b12f6bC836"
AUTHORITY4_PRIVATEKEY="0x3a22a67130a476a7db600dd53ea5f506120d51a0097de26268a272d695e940fd"

CERTIFIER_ADDRESS="0x4ddAc18d07A5722D21623af09d199DfEcbf33b72"
CERTIFIER_PRIVATEKEY="0xa8e33c07bcaa004464915144e59f43ed34c11781d46ecd825fed506c822ec081"

# Addresses and private keys of the actors involved in your run below (change the actor names, if need be)
CUSTOMER1_ADDRESS="0x542b0a8e863b1C620b542D76Fa1040b6cdeE3E8C"
CUSTOMER1_PRIVATEKEY="0xbd0be924ea68687b0ffffcfeba2a08c0dd12cb66e249aa6f444b8f32886fee93"

CGI_ADDRESS="0x743fa1F4eA620202Cddfcd36626C737b92cbF7e9"
CGI_PRIVATEKEY="0x2b5b5d65de4f06d9107df9e23754f58d795949eb87703f9bd680055dc88b2df9"

BANK_ADDRESS="0xD065041E2920cfe1Cd613C612Fa4a75a01EeFfa5"
BANK_PRIVATEKEY="0x337c1a882f67c14f09ae75bd0b9d79a6940defb7af91d3b4294cbe11ac98254b"

CUSTOMER2_ADDRESS="0x18F0614bA164754F0e1e97f5CA0D888a484a7a89"
CUSTOMER2_PRIVATEKEY="0x9ca466ab1a53522a5469cca74366ec33f226fc893980424475bdd15eb9a921a1"

CUSTOMER3_ADDRESS="0x12637DDF7c681084a29186A26c31a28e9f3511e8"
CUSTOMER3_PRIVATEKEY="0x4f072cfb054f4a1ce5bd2d70681a8a7f40bbf38c913d4f839f4707a1dfbf5423"
PROCESS_INSTANCE_ID=17193858980415092403
SERVER_ADDRESS=10.183.122.1

```
These pre-built addresses and private keys are from the accounts generated within the Ganache workspace from the Mnemonic of the [simplified start-up](https://github.com/apwbs/BLINK/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache).

If you choose the [simplified start-up](https://github.com/apwbs/BLINK/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache), it should already be ready to run with the right accounts from Ganache. The only difference should be the value of the parameter "CONTRACT_ADDRESS_BLINK". 

On the other hand, if you choose the [standard start-up](https://github.com/apwbs/BLINK/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache), you need to modify the file and provide for each role a configuration address/key pair from Ganache. In Ganache, the addresses are in clear and the associated private keys can be found by clicking on the key icons to the right. This procedure may require a few copy-paste rounds. Please make sure to put the right values in the right spots!

Here, if you want, you can customize the system, for example change the number of Authorities or the actors.

If you chose another "Common Name" during the [generation of the SSL Certificates for the server](https://github.com/apwbs/BLINK/wiki/Requirements,-installation-and-preliminary-operations#generate-the-ssl-certificates), you need to change the value of the "SERVER_SNI_HOSTNAME" parameter.

To conclude, move to the `BLINK/sh_files` within your container and run
```terminal
edo@docker-container:/BLINK/sh_files#:~$ sh db_and_IPFS.sh
``` 
In this manner, we create the auxiliary relational tables to store temporary data (yellow pages, seeds, RSA private keys, etc.) and we start IPFS.

Let this service instance run on its own.

If you ever wish to reset all the auxiliary relational tables to start from scratch you can run the following command
```terminal
edo@docker-container:/BLINK/sh_files#:~$ sh reset_db.sh
```

## Initialize the BLINK application

Every time you wish to play with BLINK, a terminal with the container instance up and running is necessary.
If you do not have any opened container, neither IPFS, execute this command and **perform the actions above**:
```terminal
edo@ubuntu-home:~$ docker start blink_container && docker attach blink_container
```
If you encounter a permission error, re-run
```terminal
edo@ubuntu-home:~$ sudo chmod 666 /var/run/docker.sock
```
or create a Docker group to solve the problem once and for all following [this Docker documentation](https://docs.docker.com/engine/install/linux-postinstall/).

**NOTE**: If you closed Ganache, you also need to restart it and keep the Ganache console and its GUI open. Within a default terminal, navigate to the Ganache folder and run
```terminal
edo@ubuntu-home:~$ ./$GANACHE_FILE
```
where `$GANACHE_FILE` is the AppImage file you [installed](https://github.com/apwbs/BLINK/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-smart-contract) and open the [previously created workspace](https://github.com/apwbs/BLINK/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache).

Then, run a new Docker instance with
```terminal
edo@ubuntu-home:~$ docker exec -it blink_container bash
```

You can find the following set of default roles in `BLINK/json_files/roles.json`:
```json
{
    "CUSTOMER1": ["CUSTOMER1@AUTH1"],
    "CGI": ["CGI@AUTH2"],
    "BANK": ["BANK@AUTH4"],
    "CUSTOMER2": ["CUSTOMER2@AUTH1"],
    "CUSTOMER3": ["CUSTOMER3@AUTH3"]
}

```
If you defined in the `.env` file different actors or you want to change these attributes, feel free to edit this file.

To initialize BLINK using a custom metadata file (say, `$CUSTOM_FILE`), within the Docker container, run the following command from the `BLINK/sh_files` folder

```terminal
edo@docker-container:/BLINK/sh_files#:~$ sh certifications.sh --input $CUSTOM_FILE
```

For example, we initialize BLINK using the `roles.json` file in the `BLINK/json_files` folder

```terminal
edo@docker-container:/BLINK/sh_files#:~$ sh certifications.sh --input ../json_files/roles.json
```

This command stores on chain the necessary metadata about all the Readers, including their attributes and blockchain addresses.

The registration of the actors’ metadata triggers the start of a new process instance. You should read among the output lines something like the following
```
process instance id: 17337256698876041781
```
The process instance identifier will be automatically added to the `BLINK/src/.env` file.

## Initializing Authorities

### Method 1: Multiple Consoles

To initialize the Authorities, move to `BLINK/sh_files` from a regular console (not inside the container) and execute the following command:

```terminal
edo@ubuntu-home/BLINK/sh_files:~$ bash authorities.sh
```

This script will start "n" consoles, depending on how many Authorities there are. At the end of this operation, all the Authorities will be initialized and ready to answer requests for partial decryption keys from the actors.

You should see the Authority servers up and running, listening for partial decryption key requests like this (the IP could be different):

```
[STARTING] server is starting...
[LISTENING] Server is listening on 192.168.1.21
```
You should leave the consoles in IDLE.


### Method 2: Single Console

Alternatively, you can start all Authorities within a single console:

1. Open a new Docker instance:
   ```terminal
   edo@ubuntu-home:~$ docker exec -it blink_container bash
   ```
2. Change directory:
   ```terminal
   edo@docker-container:#:~$ cd /BLINK/sh_files
   ```
3. Run the alternative script:
   ```terminal
   edo@docker-container:/BLINK/sh_files#:~$ sh authorities_Single_Console.sh
   ```

This method keeps all Authority processes within a single console instead of opening multiple terminal instances. Also in this case, you should leave the console in IDLE.

## Document encryption
The text documents or binary files to be encrypted must be saved into a folder (from now on, `$PATH_TO_INPUTFILES_FOLDER`). In this example, we use the `BLINK/input_files` folder, where four example items are preloaded (`/cgi/2_Modulo_richiesta_attivazione_garanzia_(enforcement).pdf`, `/customer/1_Modello_di_richiesta_adesione.docx`, `/customer/second_step/4_dichiarazione_iscrizione_CCAA.pdf`, `/enforcement/bank1/1_Modello_di_richiesta_adesione.docx`, `/enforcement/cgi1/3_Modulo_autocertificazione_per_antimafia.pdf`, `/enforcement/cgi2/7a_Modulo_richiesta_attivazione_garanzia_(enforcement).pdf` and `/enforcement/cgi3/8_Proposta_transattiva.pdf`).

For example, a set of default policies to access the items is saved in the `BLINK/json_files/cgi/policies.json` file:
```json
{
    "1_Modello_di_richiesta_adesione.docx": "(CUSTOMER1@AUTH1 or CGI@AUTH2)"
}

```
You can write your own policies, but they must be in a `.json` format, structured like the lines above (one policy per filename, which we assume to be unique). More details about the syntax can be found in [this paper](https://arxiv.org/abs/2303.17977). We shall refer to the policy file as `$POLICIES_FILE`.

The `$FUNCTION` field is necessary to specify which smart contract function to invoke. The code of the smart contract can be found here [smart contract code](https://github.com/apwbs/BLINK/blob/main/blockchain/contracts/CGSContract.sol). The functions inside the smart contract represent the function present in Table 7 of the [BLINK: Blockchain-Linked Network for Credit Guarantee Institutions](https://doi.org/10.1186/s40854-025-00880-y) paper. Each function has a `set` and a `get`. The former is for the encryption phase, while the latter for the decryption. For example, the `Send application form` function inside Table 7 of the paper has a correspoding `setApplicationForm` and `getApplicationForm` inside the smart contract. 


In the following table, you can find all the correspondences between the functions inside Table 7 of the paper [BLINK: Blockchain-Linked Network for Credit Guarantee Institutions](https://doi.org/10.1186/s40854-025-00880-y) and the functions implemented inside the [smart contract](https://github.com/apwbs/BLINK/blob/main/blockchain/contracts/CGSContract.sol).

| Table 7 function          	| Smart contract set function 	| Smart contract get function 	|
|---------------------------	|-----------------------------	|-----------------------------	|
| Send application form     	| setApplicationForm          	| getApplicationForm          	|
| Guarantee confirmation    	| setGuaranteeConfirmation    	| getGuaranteeConfirmation    	|
| Loan request              	| setLoanRequest              	| getLoanRequest              	|
| Claim guarantee           	| setGuaranteeClaim           	| getGuaranteeClaim           	|
| Allow payment to bank     	| setAllowPayment             	| getAllowPayment             	|
| Claim guarantee guarantor 	| setGuaranteeClaimGuarantor  	| getGuaranteeClaimGuarantor  	|
| Reject Payment            	| setRejectPayment            	| getRejectPayment            	|

To retrieve the necessary public parameters for the encryption phase and to encrypt the files, run the following command from a Docker instance within `BLINK/sh_files`
```terminal
edo@docker-container:/BLINK/sh_files#:~$ sh cipher.sh --sender_name $SENDER_NAME --input $PATH_TO_INPUTFILES_FOLDER --policies $POLICIES_FILE --function $FUNCTION
``` 
For example, we make the "CUSTOMER1" actor request the encryption of the first step files in `../input_files/customer/` with the `../json_files/customer/first_step/policies.json` policies with the following command 
```terminal
edo@docker-container:/BLINK/sh_files#:~$ sh cipher.sh --sender_name CUSTOMER1 --input ../input_files/customer/ --policies ../json_files/customer/first_step/policies.json --function setApplicationForm
```
In the terminal where the "CUSTOMER1" is running you can see the id's associated to every file (in the BLINK context, _slices_), along with the message id, the IPFS hash and the transaction hash. For example:
```
message id: 10132561049322976754
ipfs hash: Qmbandtuhw1gMXu9AaEci4V3hAJuyBH3W7RTfAYgP8ekEh
tx_hash: 0xf297fbb8c5774312aa299c34ab51020029d000d3f4c2edaf87af7ebf4622bd52
```
If you wish, you can keep somewhere the message ID (henceforth, `$MESSAGE_ID`) to decrypt the documents later. Alternatively, a simpler method for decrypting will be explained later.

If you want to see the encrypted document stored on IPFS, from within a terminal that has an open container, run the following command
```terminal
edo@docker-container:~$ ipfs cat $IPFS_HASH
```
Where `$IPFS_HASH` is the value ipfs hash from the last script.
For example: `ipfs cat Qmbandtuhw1gMXu9AaEci4V3hAJuyBH3W7RTfAYgP8ekEh`.

It is absolutely incomprehensible, isn't it?


## Access to data
This last step can be seen as two separated phases. First, the Reader asks each Authority for the portion of the final decryption key (partial decryption key) that they are responsible for generating. In the second phase, the Reader merges all the partial keys to create the final decryption key, enabling access to the documents. To simplify these steps we merged them together in a single command.

 To read the decrypted data, if needed, open a new Docker instance with 
```terminal
edo@ubuntu-home:~$ docker exec -it blink_container bash
```

Move to `BLINK/sh_files` and run
```terminal
edo@docker-container:/BLINK/sh_files#:~$ sh decipher.sh --message_id $MESSAGE_ID --requester_name $READER_NAME --output_folder $PATH_TO_OUTPUT_FOLDER --function $FUNCTION
```
`$MESSAGE_ID` is the identifier of the message. As mentioned earlier, for simplicity, in this demo, the `$MESSAGE_ID` can be specified either with the numeric identifier itself or directly as the string "last_message_id". `$READER_NAME` instead is the name of the Reader who is performing the action.

For example 
```terminal
edo@docker-container:/BLINK/sh_files#:~$ sh decipher.sh --message_id 10132561049322976754 --requester_name CGI --output_folder ../output_files/cgi/ --function getApplicationForm
```
If the policy allows it, you will see the requested item in clear in the output folder you specified. 

That’s it. Have fun!