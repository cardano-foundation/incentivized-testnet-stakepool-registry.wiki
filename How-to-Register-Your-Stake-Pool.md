## Pre-Requisites

- Install `jormungandr` & `jcli` (see <https://github.com/input-output-hk/jormungandr>)

_optional: if you want to be able to track your rewards from Daedalus/Yoroi and derive your owner public key from your mnemonic_ 

- Install `cardano-wallet` (see <https://github.com/input-output-hk/cardano-wallet>)

- Have your Daedalus wallet 15-word mnemonic ready. Only _migrated_ wallets can be used
  in the steps described below. Old Byron wallets need to be migrated first.

## Step 1: Start jormungandr

- Start a passive node for Jörmungandr using your weapon of choice:

  - <details><summary>Using <code>cardano-wallet</code></summary>

    ```
    $ cardano-wallet launch --genesis-block-hash $GENESIS_HASH -- --config config.yaml
    ```
    </details>

  - <details><summary>Using <code>jormungandr</code></summary>

    ```
    $ jormungandr --genesis-block-hash $GENESIS_HASH --config config.yaml
    ```
    </details>

  - <details><summary>Using <code>nix</code></summary>
      
    ```
    TODO
    ```
    </details>

## Step 2: Get your reward credentials

#### Option A: deriving your key from your mnemonic

- <details><summary><strong>Option A</strong>: Using <code>cardano-wallet</code> and your mnemonic sentence</summary>

  - Extract your owner account private key from your mnemonic sentence:

  ```
  $ cardano-wallet mnemonic reward-credentials 
  Please enter your 15-word mnemonic sentence: perfect canvas ...

  (Enter a blank line if you didn't use a second factor.)
  Please enter your 9–12 word mnemonic second factor: 

  Here's your reward account private key:

      ed25519e_sk17zph7f___wrwlv2

  Keep it safe!
  ```
  > :warning: This command is currently only available on the development branch of `cardano-wallet` and will be made available through an imminent new release.
  

  - Save it to disk 

  ```
  $ echo ed25519e_sk17zph7f___wrwlv2 > owner.prv
  ```

  - Extract the corresponding public key using `jcli`

  ```
  $ jcli key to-public < owner.prv > owner.pub
  ```

  - Generate its corresponding account address

  ```
  $ jcli address account --testing --prefix addr $(cat owner.pub) > owner.addr
  ```
  </details>


- <details><summary><strong>Option B</strong>: generate arbitrary new credentials</summary>

  - Generate a new key pair using `jcli`

  ```
  $ jcli key generate --type ed25519 | tee owner.prv | jcli key to-public > owner.pub
  ```

  - Generate its corresponding account address

  ```
  $ jcli address account --testing --prefix addr $(cat owner.pub) > owner.addr
  ```
  </details>

## Step 3: Fund your account 

- <details><summary><strong>Option A</strong>: Using Daedalus</summary>

  - Using Daedalus, send an initial pledge to your reward account using the address stored in `owner.addr`

  ```
  $ cat owner.addr
  addr1.....
  ```

  - (optional) At this stage, you can either wait for the transaction to be inserted and your _reward balance_ updated in Daedalus (or the `cardano-wallet` web server). Or, you may proceed with `Step 4` and `Step 5` in the meantime. 
  </details>

- <details><summary><strong>Option B</strong>: Using <code>cardano-wallet</code></summary>

  - Start by creating a wallet using your mnemonic sentence

  ```
  $ cardano-wallet wallet create MyWallet 
  Please enter a 15–24 word mnemonic sentence: perfect canvas ...

  (Enter a blank line if you didn't use a second factor.)
  Please enter your 9–12 word mnemonic second factor: 

  Please enter a passphrase: **********
  Enter the passphrase a second time: **********
  Ok.
  {
  ...
  "id": "2d4cc31a4b3116ab86bfe529d30d9c362acd0b44",
  ...
  }
  ```

  - Pay attention to the `"id"` field in the response from the previous command. And use it to fund your reward account:

  ```
  $ cardano-wallet transaction create 2d4cc31a4b3116ab86bfe529d30d9c362acd0b44 \
    --payment $PLEDGE_AMOUNT@$(cat owner.addr)
  Ok.
  {
  ...
  }
  ```

  - (optional) Inspect the wallet and wait for the `"balance" > "reward"` field to match your reward account balance. You may also simply proceed with the next steps while the transaction is being inserted.

  ```
  $ cardano-wallet wallet get 2d4cc31a4b3116ab86bfe529d30d9c362acd0b44
  Ok.
  {
  ...
  "balance": {
      ...
      "reward": {
          "quantity": 10000000000,
          "unit": "lovelace"
      }
      ...
  }
  ...
  }
  ```


## Step 4: Generate your pools credentials

- Generate your KES/VRF key pair

```
$ jcli key generate --type=SumEd25519_12 > kes.prv
$ jcli key to-public < kes.prv > kes.pub
$ jcli key generate --type=Curve25519_2HashDH > vrf.prv
$ jcli key to-public < vrf.prv > vrf.pub
```

> :information_source: You may also have a look at https://input-output-hk.github.io/jormungandr/stake_pool/registering_stake_pool.html#the-primitives for more details.

## Step 5: Generate your registration certificate

- Choose carefully values for `--tax-limit`, `--tax-ratio` and `--tax-fixed`. Their semantic is defined as:

```
--tax-limit <TAX_LIMIT>                   
    The maximum tax value the stake pool will take.
    This will set the maximum the stake pool value will reserve for themselves.
    Including both the `--tax-fixed` and the `--tax-ratio`.

--tax-ratio <TAX_RATIO>                   
    The percentage take of the stake pool.
    Once the `tax-fixed` has been take, this is the percentage the stake pool will take for themselves. 
    [default: 0/1]

--tax-fixed <TAX_VALUE>                   
    set the fixed value tax the stake pool will reserve from the reward
```

> :information_source: You may also have a look at https://input-output-hk.github.io/jormungandr/stake_pool/registering_stake_pool.html#choosing-the-tax-parameters for more details.

- Generate your pool registration certificate

```
$ jcli certificate new stake-pool-registration \
    --kes-key $(cat kes.pub) \
    --vrf-key $(cat vrf.pub) \
    --owner $(cat owner.pub) \
    --management-threshold 1 \
    --tax-limit $TAX_LIMIT \
    --tax-ratio $TAX_RATIO \
    --tax-fixed $TAX_FIXED \
    --start-validity 0 \
    > stake-pool-registration.cert
```

> :information_source: Note that the `--tax-limit` is totally optional and can
> be left out if you do not wish to impose a limit.

> :bulb: From there, you can view your pool id by doing:
>
> ```
> jcli certificate get-stake-pool-id < stake-pool-registration.cert
> ```

## Step 6: Prepare your transaction

- Make sure your transaction from [Step 3](#step-3-fund-your-account) has been inserted into the ledger.

- Prepare a transaction to carry your registration certificate using `jcli`

```
$ jcli transaction new | \
  jcli transaction add-account $(cat owner.addr) $PLEDGE_AMOUNT  | \
  jcli transaction add-certificate $(cat stake-pool-registration.cert) | \
  jcli transaction finalize $(cat owner.addr) \
    --fee-constant $FEE_CONSTANT \
    --fee-coefficient $FEE_COEFFICIENT \
    --fee-pool-registration $FEE_POOL_REGISTRATION \
  > transaction.tmp
```

- Create a witness for your account public key

```
$ jcli transaction make-witness \
  $(jcli transaction data-for-witness < transaction.tmp) \
  --genesis-block-hash $GENESIS_HASH \
  --type account \
  --account-spending-counter 0 \
  owner.witness \
  owner.prv
```

- Finalize the transaction

```
$ jcli transaction add-witness owner.witness < transaction.tmp \
  | jcli transaction seal \
  | jcli transaction auth -k owner.prv \
  | jcli transaction to-message \
  > transaction.bin
```

## Step 7: Submit your transaction

- Make sure you have Jörmungandr running and the rest API enabled. We'll assume the
  default port present in the configuration from the annex: tcp/3100.

- Submit your transaction 

```
$ jcli rest v0 message post \
  --host http://localhost:3100/api \
  --file transaction.bin
```

- Monitor your transaction in the log and wait for it to be `inABlock`

```
$ jcli rest v0 message logs --host http://127.0.0.1:3100/api
```

## Step 8: Register your metadata

- Follow the steps indicated here <https://github.com/cardano-foundation/incentivized-testnet-stakepool-registry#step-by-step-example-linux--mac-os>

## Annex

#### Protocol Parameters

```bash
GENESIS_HASH=65a9b15f82619fffd5a7571fdbf973a18480e9acf1d2fddeb606ebb53ecca839
FEE_CONSTANT=200000
FEE_COEFFICIENT=100000
FEE_POOL_REGISTRATION=500000000
```

#### Example Pool Configuration

- No taxes, minimal pledge (only sufficient to pay for the registration)

```bash
# --tax-limit not provided when creating the certificate
TAX_RATIO="0/1"
TAX_FIXED=0
PLEDGE_AMOUNT=5003000000
```

#### `config.yaml`

```json
{
  "log": [
    {
      "format": "plain",
      "level": "info",
      "output": "stderr"
    }
  ],
  "p2p": {
    "topics_of_interest": {
      "blocks": "normal",
      "messages": "low"
    },
    "trusted_peers": [
      {
        "address": "/ip4/13.230.137.72/tcp/3000",
        "id": "fe3332044877b2034c8632a08f08ee47f3fbea6c64165b3b"
      },
      {
        "address": "/ip4/13.230.48.191/tcp/3000",
        "id": "c38aabb936944776ef15bbe4b5b02454c46a8a80d871f873"
      },
      {
        "address": "/ip4/18.196.168.220/tcp/3000",
        "id": "7e2222179e4f3622b31037ede70949d232536fdc244ca3d9"
      },
      {
        "address": "/ip4/3.124.132.123/tcp/3000",
        "id": "9085fa5caeb39eace748a7613438bd2a62c8c8ee00040b71"
      },
      {
        "address": "/ip4/18.184.181.30/tcp/3000",
        "id": "f131b71d65c49116f3c23c8f1dd7ceaa98f5962979133404"
      },
      {
        "address": "/ip4/184.169.162.15/tcp/3000",
        "id": "fdb88d08c7c759b5d30e854492cb96f8203c2d875f6f3e00"
      },
      {
        "address": "/ip4/52.52.67.33/tcp/3000",
        "id": "3d1f8891bf53eb2946a18fb46cf99309649f0163b4f71b34"
      }
    ]
  },
  "rest": {
    "listen": "127.0.0.1:3100"
  }
}
```

See also: https://hydra.iohk.io/job/Cardano/iohk-nix/jormungandr-deployment/latest-finished/download/1/index.html