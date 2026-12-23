# nrpc_login

This NIP should append the nostr_rpc_nip and define the following commands.

## Commands

### `update_profile`

Description: Requests updating of a profile.

Request:
```yaml
{
    "method": "update_profile",
    "params": {
        "npub": "<hex of npub>",
        "event": "<Stringified Kind-0 event" // 
    }
}
```

Response:
```yaml
{
    "result_type": "update_profile",
    "result": {
        "ACK": "OK"
    }
}
```

Errors:
- `ERROR`: For all errors.
