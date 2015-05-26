Enquiry [![Build Status](https://travis-ci.org/InspireNXE/Enquiry.svg?branch=master)](https://travis-ci.org/InspireNXE/Enquiry)
=======
A simple plugin that allows you to search the web within Minecraft. It is licensed under the [MIT License].

* [Discussion]
* [Source]
* [Issues]
* [Wiki]
* [Commands]
* [Configuration]
* [Donate]
* [Download]

### Prerequisites
* [Java] 8 (Running)
* [Gradle] 2.4+ (Building)

### Features
* Ability to search [Bing]
* Ability to search [Google]
* Click results and open them in the default web browser
* Add search engines through an API
* Specify aliases through the configuration file
* Fires events to allow other plugins to listen, modify and cancel results
* Send search results to another player

### Building
**Note:** If you do not have [Gradle] installed then use `./gradlew` for Unix systems or Git Bash and `gradlew.bat` for Windows systems in place of any `gradle` command.

To build Enquiry, simply run `gradle`. The compiled jar is located in `./libs/`.

[Bing]: https://www.bing.com
[Commands]: https://github.com/InspireNXE/Enquiry/wiki/Commands
[Configuration]: https://github.com/InspireNXE/Enquiry/wiki/Configuration
[Discussion]: https://forums.spongepowered.org/t/enquiry-search-to-your-hearts-content-v1-0/7332
[Donate]: https://www.patreon.com/Grinch
[Download]: http://assets.inspirenxe.org/files/enquiry/enquiry-latest.jar
[Google]: https://www.google.com
[Gradle]: http://www.gradle.org
[Issues]: https://github.com/InspireNXE/Enquiry/issues
[Java]: http://www.java.com
[MIT License]: http://www.tldrlegal.com/license/mit-license
[Source]: https://github.com/InspireNXE/Enquiry/
[Wiki]: https://github.com/InspireNXE/Enquiry/wiki

Here we will explain the configuration file created by Enquiry.

### Creating
Enquiry will by create the configuration (`./config/enquiry.conf`) file after being launched for the first time.

### Loading
Everytime Enquiry loads, it will validate the configuration file to validate that every node it needs is there. Any nodes that it does not need will be removed. This ensures that only what it needs exists.

This has the added benefit of not requiring you to delete your configuration file if you inadvertently removed a single key or node as it will be regenerated the next time you launch your server.

### Default File
Here is the default configuration output for reference...

```
# For details regarding this configuration file please refer to our wiki page <https://github.com/InspireNXE/Enquiry/wiki/>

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
            style {
                line-format="&1${resultNumber}. &4${resultTitle}"
            }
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
            style {
                line-format="&f${resultNumber}. &d${resultTitle}"
            }
        }
    }
}

```

### Breakdown
Below is a description of what each node option is for and what type of variable it is.

|              Node                | Description                                                                                                      | Type           |
|:--------------------------------:|:-----------------------------------------------------------------------------------------------------------------|:---------------|
| `engines.bing.auth.account-key`  | The account key used for Bing authorization. Refer to the [[wiki page|Bing (Setup)]] for details.                | String         |
| `engines.bing.options.aliases`   | The aliases to use when registering the commands for Bing's search engine.                                       | `List<String>` |
| `engines.google.auth.api-key`    | The api key used for Google authorization. Refer to the [[wiki page|Google (Setup)]] for details                 | String         |
| `engines.google.auth.search-id`  | The custom search engine id used for Google authorization. Refer to the [[wiki page|Google (Setup)]] for details | String         |
| `engines.google.options.aliases` | The aliases to use when registering the commands for Google's search engine.                                     | `List<String>` |
| `engines.google.options.styles.line-format` | The format to use when sending results. Supports legacy (& color codes) colors as well as `${resultTitle}` and `${resultNumber}` | String |
