Here we will explain the configuration file created by Enquiry.

### Creating
Enquiry will by create the configuration (`./config/enquiry.conf`) file after being launched for the first time. 

### Loading
Everytime Enquiry loads, it will validate the configuration file to validate that every node it needs is there. Any nodes that it does not need will be removed. This ensures that only what it needs exists.

This has the added benefit of not requiring you to delete your configuration file if you inadvertently removed a single key or node as it will be regenerated the next time you launch your server.

### Default File
Here is the default configuration output for reference...

```
engines {
    bing {
        auth {
            account-key=""
        }
        options {
            aliases=[
                bing,
                b
            ]
        }
    }
    google {
        auth {
            api-key=""
            search-id=""
        }
        options {
            aliases=[
                google,
                g
            ]
        }
    }
}
```