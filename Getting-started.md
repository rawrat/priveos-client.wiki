# Installing the privEOS client
If you're adding privEOS to an existing npm project:
```
npm install priveos --save
```
or
```
yarn add priveos
```
If you want to use it in the browser, you can include from jsdelivr CDN like this:

```
<script src="https://cdn.jsdelivr.net/npm/priveos@0.1.5/dist/browser/priveos.js" integrity="sha256-yB7vK3yCyp3/+SnW7TMq+Z7KIMeV/PpEXnK/lCzzTa8=" crossorigin="anonymous"></script>
```

# Using privEOS
```
const Priveos = require('priveos')

const config = {
  dappContract: 'mydappcontract',
  priveosContract: 'priveosrules',
  httpEndpoint: "http://127.0.0.1:8888",
  chainId: 'cf057bbfb72640471fd910bcb67639c22df9f92470936cddc1ade0e2f2e7dc4f',
  brokerUrl: 'http://127.0.0.1:4401',
  privateKey: '5JqvAdD1vQG3MRAsC9RVzdPJxnUCBNVfvRhL7ZmQ7rCqUoMGrnw', # only for development
  publicKey: 'EOS87xyhE6czLCpuF8PaEGc3UiXHHyCMQB2zHygpEsXyDJHadHWFK', # only for development
  eos: eos_client_instance, # for production use
}
const priveos = new Priveos(config)
```

The parameter `dappContract` should be the EOS account where your application smart contract is deployed. `priveosContract` should always be `"priveosrules"` if you're using a public network like Jungle or the EOS mainnet. `httpEndpoint` is the EOSIO API endpoint that you want to use. If you're using a local testnet for development, it's normally `"http://127.0.0.1:8888"`. If you're using the EOS mainnet, you can use any public API endpoint that you would like. Under `chainId`, please specify the chain ID of the chain you're connecting to. If using a local testnet, you can get it by `cleos get info`. If you're using the EOS mainnet, it's always `"aca376f206b8fc25a6ed44dbdc66547c36c6c33e3a119ffbeaef943642f0e906"`. The `brokerURL` is the public privEOS endpoint that you're going to use to connect to the privEOS network. You can check the [privEOS Monitor](https://monitor.priveos.io/) to see a list of available endpoints. The `eos_client_instance` should be the EOS client instance returned by `scatter.eos(network, Eos)`. Please refer to the [scatter documentation](https://get-scatter.com/docs/getting-started) on how to integrate Scatter into your app.

Our instance of privEOS should now be configured and we are ready to use it now. You can generate an encryption key like this:
```
const message = "Secret message"
const keyUint8Array = Priveos.encryption.generateKey()
const messageUint8Array = (new TextEncoder()).encode(message)
const encryptedUint8Array = Priveos.encryption.encrypt(messageUint8Array, keyUint8Array)
```
The variable encryptedUint8Array now contains the encrypted bytes of your message. You can now save the encrypted message wherever you want (for example on IPFS or AWS). Once we have safely tucked away the encrypted data, we can submit the key to privEOS like this:
```
const user = "eos_account_name_of_user_who_owns_the_data"
const identifier = "file_identifier_unique_to_your_app"
priveos.store(user, identifier, key).then((tx) => {
  console.log("Success!")
})
```

## A note on String Encodings
Please note that `TextEncoder` is not available by default on Node.js or React Native. 

On Node.js, you can use:
```
const { TextEncoder, TextDecoder } = require('util')
```
And on React Native or if you would like to support older browsers:
```
const { TextEncoder, TextDecoder } = require('text-encoding')
```




