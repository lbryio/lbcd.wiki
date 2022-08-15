# RPC availability

We're in the process of retiring **lbrycrd** with **lbcd** and **lbcwallet**.
So the current priority are the APIs in use by existing users (software, service
, partners) that integrate with lbrycrd. Each user will have an epic issue
tracking the readiness of APIs they use.

Markers:

* 'x': supported
* '*': partially supported, or issues pending
* '-': won't support

## Claimtrie (lbry only APIs)

| Method                                                                                                            | Server | Client | Notes or Issues
|-------------------------------------------------------------------------------------------------------------------|--------|--------|----------------
| claimname                                                                                                         | -      | -      |        | Obsoleted.
| getclaimbyid                                                                                                      | x      | x      |        |
| getclaimsforname                                                                                                  | x      | x      |        |
| getclaimsfornamebyid                                                                                              | x      | x      |        |
| getclaimsfornamebyseq                                                                                             | x      | x      |        |
| getclaimsfortx                                                                                                    | -      | -      |        | Obsoleted.
| getnameproof                                                                                                      |        |        |        |
| getnamesintrie                                                                                                    | -      | -      |        | Obsoleted.
| getvalueforname                                                                                                   | -      | -      |        | Obsoleted.

## Blockchain

| Method                                                                                                            | Server | Client | Notes or Issues
|-------------------------------------------------------------------------------------------------------------------|--------|--------|----------------
| [getbestblockhash](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getbestblockhash/)                        | x      | x      |
| [getblock](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getblock/)                                        | x      | x      | [~#52~](https://github.com/lbryio/lbcd/issues/52)
| [getblockchaininfo](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getblockchaininfo/)                      | x      | x      |
| [getblockcount](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getblockcount/)                              | x      | x      |
| [getblockfilter](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getblockfilter/)                            |        |        |
| [getblockhash](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getblockhash/)                                | x      | x      |
| [getblockheader](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getblockheader/)                            | x      | x      | [#58](https://github.com/lbryio/lbcd/issues/58)
| [getblockstats](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getblockstats/)                              |        | x      |
| [getchaintips](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getchaintips/)                                | x      | x      |
| [getchaintxstats](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getchaintxstats/)                          |        |        |
| [getdifficulty](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getdifficulty/)                              | x      | x      |
| [getmempoolancestors](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getmempoolancestors/)                  |        |        |
| [getmempooldescendants](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getmempooldescendants/)              |        |        |
| [getmempoolentry](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getmempoolentry/)                          | *      | x      | [#59](https://github.com/lbryio/lbcd/issues/59)
| [getmempoolinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getmempoolinfo/)                            | *      | x      | [#60](https://github.com/lbryio/lbcd/issues/60)
| [getrawmempool](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/getrawmempool/)                              | x      | x      | [#22](https://github.com/lbryio/lbcd/issues/22)
| [gettxout](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/gettxout/)                                        | x      | x      |
| [gettxoutproof](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/gettxoutproof/)                              |        |        |
| [gettxoutsetinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/gettxoutsetinfo/)                          |        | x      |
| [preciousblock](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/preciousblock/)                              |        | x      |
| [pruneblockchain](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/pruneblockchain/)                          | -      | -      | Won't support.
| [savemempool](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/savemempool/)                                  |        |        |
| [scantxoutset](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/scantxoutset/)                                |        |        |
| [verifychain](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/verifychain/)                                  | x      | x      |
| [verifytxoutproof](https://bitcoincore.org/en/doc/22.0.0/rpc/blockchain/verifytxoutproof/)                        |        | x      |

## Control

| Method                                                                                                            | Server | Client | Notes or Issues
|-------------------------------------------------------------------------------------------------------------------|--------|--------|----------------
| [getmemoryinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/control/getmemoryinfo/)                                 |        |        |        |
| [getrpcinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/control/getrpcinfo/)                                       |        |        |        |
| [help](https://bitcoincore.org/en/doc/22.0.0/rpc/control/help/)                                                   | x      | x      |        |
| [logging](https://bitcoincore.org/en/doc/22.0.0/rpc/control/logging/)                                             |        |        |        |
| [stop](https://bitcoincore.org/en/doc/22.0.0/rpc/control/stop/)                                                   | x      | x      |        |
| [uptime](https://bitcoincore.org/en/doc/22.0.0/rpc/control/uptime/)                                               | x      | x      |        |

## Generating

| Method                                                                                                            | Server | Client | Notes or Issues
|-------------------------------------------------------------------------------------------------------------------|--------|--------|----------------
| [generateblock](https://bitcoincore.org/en/doc/22.0.0/rpc/generating/generateblock/)                              |        |        |        |
| [generatetoaddress](https://bitcoincore.org/en/doc/22.0.0/rpc/generating/generatetoaddress/)                      | x      | x      |        |
| [generatetodescriptor](https://bitcoincore.org/en/doc/22.0.0/rpc/generating/generatetodescriptor/)                |        |        |        |
| [generate](https://bitcoincore.org/en/doc/22.0.0/rpc/generating/generatetodescriptor/)                            | x      | x      |        | lbcd only

## Mining

| Method                                                                                                            | Server | Client | Notes or Issues
|-------------------------------------------------------------------------------------------------------------------|--------|--------|----------------
| [getblocktemplate](https://bitcoincore.org/en/doc/22.0.0/rpc/mining/getblocktemplate/)                            | x      | x      |
| [getmininginfo](https://bitcoincore.org/en/doc/22.0.0/rpc/mining/getmininginfo/)                                  | x      | x      | [#64](https://github.com/lbryio/lbcd/issues/64)
| [getnetworkhashps](https://bitcoincore.org/en/doc/22.0.0/rpc/mining/getnetworkhashps/)                            | x      | x      |
| [prioritisetransaction](https://bitcoincore.org/en/doc/22.0.0/rpc/mining/prioritisetransaction/)                  |        |        |
| [submitblock](https://bitcoincore.org/en/doc/22.0.0/rpc/mining/submitblock/)                                      | x      | x      |
| [submitheader](https://bitcoincore.org/en/doc/22.0.0/rpc/mining/submitheader/)                                    |        |        |

## Network

| Method                                                                                                            | Server | Client | Notes or Issues
|-------------------------------------------------------------------------------------------------------------------|--------|--------|----------------
| [addnode](https://bitcoincore.org/en/doc/22.0.0/rpc/network/addnode/)                                             | x      | x      |
| [clearbanned](https://bitcoincore.org/en/doc/22.0.0/rpc/network/clearbanned/)                                     | x      | x      | [~#85~](https://github.com/lbryio/lbcd/issues/85)
| [disconnectnode](https://bitcoincore.org/en/doc/22.0.0/rpc/network/disconnectnode/)                               |        |        |
| [getaddednodeinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/network/getaddednodeinfo/)                           | x      | x      |
| [getconnectioncount](https://bitcoincore.org/en/doc/22.0.0/rpc/network/getconnectioncount/)                       | x      | x      |
| [getnettotals](https://bitcoincore.org/en/doc/22.0.0/rpc/network/getnettotals/)                                   | *      | *      |
| [getnetworkinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/network/getnetworkinfo/)                               | x      | x      |
| [getnodeaddresses](https://bitcoincore.org/en/doc/22.0.0/rpc/network/getnodeaddresses/)                           |        |        |
| [getpeerinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/network/getpeerinfo/)                                     | x      | x      | [#65](https://github.com/lbryio/lbcd/issues/65)
| [listbanned](https://bitcoincore.org/en/doc/22.0.0/rpc/network/listbanned/)                                       | x      | x      | [~#85~](https://github.com/lbryio/lbcd/issues/85)
| [ping](https://bitcoincore.org/en/doc/22.0.0/rpc/network/ping/)                                                   | x      | x      |
| [setban](https://bitcoincore.org/en/doc/22.0.0/rpc/network/setban/)                                               | x      | x      | [~#85~](https://github.com/lbryio/lbcd/issues/85)
| [setnetworkactive](https://bitcoincore.org/en/doc/22.0.0/rpc/network/setnetworkactive/)                           |        |        |

## Raw Transactions

| Method                                                                                                            | Server | Client | Notes or Issues
|-------------------------------------------------------------------------------------------------------------------|--------|--------|----------------
| [analyzepsbt](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/analyzepsbt/)                             |        |        |
| [combinepsbt](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/combinepsbt/)                             |        |        |
| [combinerawtransaction](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/combinerawtransaction/)         |        |        |
| [converttopsbt](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/converttopsbt/)                         |        |        |
| [createpsbt](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/createpsbt/)                               |        |        |
| [createrawtransaction](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/createrawtransaction/)           | *      | x      | [#35](https://github.com/lbryio/lbcd/issues/35)
| [decodepsbt](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/decodepsbt/)                               |        |        |
| [decoderawtransaction](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/decoderawtransaction/)           | x      | x      |
| [decodescript](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/decodescript/)                           | x      | x      |
| [finalizepsbt](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/finalizepsbt/)                           |        |        |
| [fundrawtransaction](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/fundrawtransaction/)               |        | x      |
| [getrawtransaction](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/getrawtransaction/)                 | x      | x      |
| [joinpsbts](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/joinpsbts/)                                 |        |        |
| [sendrawtransaction](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/sendrawtransaction/)               | x      | x      |
| [signrawtransactionwithkey](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/signrawtransactionwithkey/) |        |        | [#63](https://github.com/lbryio/lbcd/issues/63)
| [testmempoolaccept](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/testmempoolaccept/)                 |        |        |
| [utxoupdatepsbt](https://bitcoincore.org/en/doc/22.0.0/rpc/rawtransactions/utxoupdatepsbt/)                       |        |        |

## Util

| Method                                                                                                            | Server | Client | Notes or Issues
|-------------------------------------------------------------------------------------------------------------------|--------|--------|----------------
| [createmultisig](https://bitcoincore.org/en/doc/22.0.0/rpc/util/createmultisig/)                                  | x      | x      |
| [deriveaddresses](https://bitcoincore.org/en/doc/22.0.0/rpc/util/deriveaddresses/)                                |        | x      |
| [estimatesmartfee](https://bitcoincore.org/en/doc/22.0.0/rpc/util/estimatesmartfee/)                              |        | x      |
| [getdescriptorinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/util/getdescriptorinfo/)                            |        |        |
| [getindexinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/util/getindexinfo/)                                      |        |        |
| [signmessagewithprivkey](https://bitcoincore.org/en/doc/22.0.0/rpc/util/signmessagewithprivkey/)                  |        |        |
| [validateaddress](https://bitcoincore.org/en/doc/22.0.0/rpc/util/validateaddress/)                                | x      | x      |
| [verifymessage](https://bitcoincore.org/en/doc/22.0.0/rpc/util/verifymessage/)                                    | x      | x      |

## Wallet

### Accounts vs labels

lbcwallet implement HD wallets related BIPs (39, 43, 44, 84) while bitcoin-core only implements BIP-39.
So lbcwallet provides the "account" concept, which maps to the account in BIP 44 *hdpath* (m/purpose'/coin'/account'/branch/index).
This is a good design feature.

On the other hand, lbcwallet doesn't implement transaction label, and address label.
In those RPC that leverage either of these labels, lbcwallet use account to mimic it.
This doesn't work in all cases though.

We should implement both labels, and restore the "label" semantic in those RPC for compatibility. 

| Method                                                                                                            | Server | Client | Notes or Issues
|-------------------------------------------------------------------------------------------------------------------|--------|--------|----------------
| [abandontransaction](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/abandontransaction/)                        |        |        |
| [abortrescan](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/abortrescan/)                                      |        |        |
| [addmultisigaddress](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/addmultisigaddress/)                        | x      | x      |
| [backupwallet](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/backupwallet/)                                    |        | x      |
| [bumpfee](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/bumpfee/)                                              |        |        |
| [createwallet](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/createwallet/)                                    |        |        |
| [dumpprivkey](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/dumpprivkey/)                                      | x      | x      |
| [dumpwallet](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/dumpwallet/)                                        |        | x      |
| [encryptwallet](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/encryptwallet/)                                  |        | x      |
| [getaddressesbylabel](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getaddressesbylabel/)                      |        |        |
| [getaddressinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getaddressinfo/)                                | x      | x      |
| [getbalance](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getbalance/)                                        | x      | x      |
| [getbalances](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getbalances/)                                      |        | x      |
| [getnewaddress](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getnewaddress/)                                  | x      | x      |
| [getrawchangeaddress](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getrawchangeaddress/)                      | x      | x      |
| [getreceivedbyaddress](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getreceivedbyaddress/)                    | x      | x      |
| getreceivedbyaccount(lbcwallet extension)                                                                         | x      | x      |
| [getreceivedbylabel](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getreceivedbylabel/)                        |        |        |
| [gettransaction](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/gettransaction/)                                | x      | x      |
| [getunconfirmedbalance](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getunconfirmedbalance/)                  |        | x      | Only supported via websocket
| [getwalletinfo](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/getwalletinfo/)                                  |        | x      | [#55](https://github.com/lbryio/lbcd/issues/55)
| [importaddress](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/importaddress/)                                  |        | x      |
| [importdescriptors](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/importdescriptors/)                          |        |        |
| [importmulti](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/importmulti/)                                      |        | x      |
| [importprivkey](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/importprivkey/)                                  | x      | x      |
| [importprunedfunds](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/importprunedfunds/)                          |        |        |
| [importpubkey](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/importpubkey/)                                    |        | x      |
| [importwallet](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/importwallet/)                                    |        | x      |
| [keypoolrefill](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/keypoolrefill/)                                  | -      | -      | Won't support
| [listaddressgroupings](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listaddressgroupings/)                    |        | x      |
| [listlabels](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listlabels/)                                        |        |        |
| [listlockunspent](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listlockunspent/)                              | x      | x      |
| [listreceivedbyaddress](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listreceivedbyaddress/)                  | x      | x      |
| listreceivedbyaccount(lbcwallet extension)                                                                        | x      | x      |
| [listreceivedbylabel](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listreceivedbylabel/)                      |        | x      |
| [listsinceblock](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listsinceblock/)                                | x      | x      |
| [listtransactions](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listtransactions/)                            | *      | x      | labels / accounts issue
| [listunspent](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listunspent/)                                      | *      | x      | [#61](https://github.com/lbryio/lbcd/issues/61)
| [listwalletdir](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listwalletdir/)                                  |        |        |
| [listwallets](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/listwallets/)                                      |        |        |
| [loadwallet](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/loadwallet/)                                        |        |        |
| [lockunspent](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/lockunspent/)                                      | x      | x      |
| [psbtbumpfee](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/psbtbumpfee/)                                      |        |        |
| [removeprunedfunds](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/removeprunedfunds/)                          |        |        |
| [rescanblockchain](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/rescanblockchain/)                            |        |        |
| [send](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/send/)                                                    |        |        |
| sendfrom (lbcwallet extension)                                                                                    | x      | x      |
| [sendmany](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/sendmany/)                                            | *      | x      |
| [sendtoaddress](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/sendtoaddress/)                                  | *      | x      | Only works with "default account". If you're sending from non-default account, use `sendfrom` instead.
| [sethdseed](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/sethdseed/)                                          |        |        |
| [setlabel](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/setlabel/)                                            |        |        |
| [settxfee](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/settxfee/)                                            | *      | x      | Currently mocked with a no-op handler.
| [setwalletflag](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/setwalletflag/)                                  |        |        |
| [signmessage](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/signmessage/)                                      | x      | x      |
| [signrawtransaction](https://bitcoincore.org/en/doc/0.18.0/rpc/wallet/signrawtransaction/)                        | x      | x      | Will be obsoleted by `signrawtransactionwithwallet` and `signrawtransaction withkey`
| [signrawtransactionwithwallet](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/signrawtransactionwithwallet/)    |        |        | [#62](https://github.com/lbryio/lbcd/issues/62)
| [unloadwallet](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/unloadwallet/)                                    |        | x      |
| [upgradewallet](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/upgradewallet/)                                  |        |        |
| [walletcreatefundedpsbt](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/walletcreatefundedpsbt/)                |        |        |
| [walletlock](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/walletlock/)                                        | x      | x      |
| [walletpassphrase](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/walletpassphrase/)                            | x      | x      |
| [walletpassphrasechange](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/walletpassphrasechange/)                | x      | x      |
| [walletprocesspsbt](https://bitcoincore.org/en/doc/22.0.0/rpc/wallet/walletprocesspsbt/)                          |        |        |
