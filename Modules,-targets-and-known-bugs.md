The goal of this page is to track our targets and which ones are expected to crash since there are yet known bugs.

| Target                      | Modules        | Known bugs                                                  |
| --------------------------- | -------------- | ----------------------------------------------------------- |
| miniscript_parse            | rust-miniscript       | https://github.com/rust-bitcoin/rust-miniscript/issues/785           |
| miniscript_parse            | rust-miniscript       | https://github.com/bitcoinfuzz/bitcoinfuzz/issues/286            |
| miniscript_parse            | NBitcoin       | https://github.com/MetacoSA/NBitcoin/issues/1283            |
| miniscript_parse            | tinyminiscript | https://github.com/denmeh/tinyminiscript/issues/54
| deserialize_invoice         | LDK            | https://github.com/bitcoinfuzz/bitcoinfuzz/pull/233         |
| deserialize_offer           | core lightning | https://github.com/lightning/bolts/pull/1279                |
| deserialize_offer           | LDK            | https://github.com/lightningdevkit/rust-lightning/pull/3814 |
| parse_p2p_lightning_message | LND            | https://github.com/lightningnetwork/lnd/pull/10249          |
| deserialize_invoice         | core lightning | https://github.com/lightning/bolts/issues/1260              |
| deserialize_offer           | core lightning | https://github.com/lightning/bolts/issues/1260              |