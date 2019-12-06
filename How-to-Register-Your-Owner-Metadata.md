## Pre-requisites

- Install `jormungandr` & `jcli` (see <https://github.com/input-output-hk/jormungandr>)

## Step 1: Clone and fork the repository

```
$ git clone git@github.com:cardano-foundation/incentivized-testnet-stakepool-registry
$ cd incentivized-testnet-stakepool-registry
$ git remote add submission git@github.com:<your-github-username>/incentivized-testnet-stakepool-registry
```

## Step 2: Create a public/private key pair or use an existing one

- Follow the **Step 2** described in [[How-to-Register-Your-Stake-Pool]].

> :warning: If you want to be able to monitor your rewards inside Daedalus or Yoroi :warning: 
> 
> Make sure to derive your owner public key from your mnemonic sentence using `cardano-wallet` as described in , **Option A**. 


## Step 3: Create a minimal JSON file (`ed25519_pk1qpp...ru55mx.json`)

```json
{
  "owner": "ed25519_pk1qppzz38el9zxtgaw0ttmf6d6zytllfu3fnwcl5tlc3pp044artxqru55mx",
  "name": "My Stake Pool",
  "ticker": "ADA1",
  "homepage": "https://cardanofoundation.org",
  "pledge_address": "addr1s0nyt67uwcg7dahrxug698h5xfasnyd5qhnsd0h0peqlqvtfqf48ymz680l"
}
```

> :bulb: You can check that your JSON is valid by using the JSON-schema above and your metadata file in a tool like https://www.jsonschemavalidator.net/

> :question: The `pledge_address` can be any valid address you own. However, we recommend using the _account address_ corresponding to your Daedalus or Yoroi assigned reward account. This account may also be used to fund your registration certificate for your stake pool.

## Step 4: Sign it using your owner private key)

```
$ jcli key sign \
    --secret-key owner.prv \
    --output ed25519_pk1qppzz38el9zxtgaw0ttmf6d6zytllfu3fnwcl5tlc3pp044artxqru55mx.sig \
    ed25519_pk1qppzz38el9zxtgaw0ttmf6d6zytllfu3fnwcl5tlc3pp044artxqru55mx.json
```

## Step 5: Create a commit for the submission

```
$ git add ed25519_pk1qppzz38el9zxtgaw0ttmf6d6zytllfu3fnwcl5tlc3pp044artxqru55mx.{json,sig}
$ git commit -m "ADA1"
$ git push submission HEAD
```
## Step 6: Make a pull request :tada:!