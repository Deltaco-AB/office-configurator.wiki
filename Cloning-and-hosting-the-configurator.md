*This guide will explain how to clone and host the DELTACO OFFICE Configurator on your own web server.*

----

### Technologies you need to host the configurator:
1. A web server. *Such as **NGINX**, **Apache**, **IIS** or other.*
2. **[web server]** Support for the [`.mjs` MIME type](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules).
> Servers that already serve `.mjs` files correctly include [GitHub Pages](https://pages.github.com/) and [http-server](https://github.com/http-party/http-server#readme) for Node.js
3. **Python 3**. *Written for- and tested on **Python 3.7.9**, but any version 3+ should work.*
> Python is only required if you plan to use the configurator with your own products (to generate sprite sheets)

----

### Hosting DELTACO OFFICE products

1. Clone the source code from this repo with `git`, download the source directly from the [releases page](https://github.com/Deltaco-AB/office-configurator/releases).

2. Everything inside **~/office-configurator/public/** should face the user. You could either point your web server root to that location or move the entire folder into an appropriate location.

3. That's it. Hosting all DELTACO OFFICE products with a [basic configurator](https://github.com/Deltaco-AB/office-configurator#basic-configurator) require no additional setup. See the [`config.json` guide](#) if you wish to host a [filtered configurator](https://github.com/Deltaco-AB/office-configurator#filtered-configurator).


### Hosting your own products

1. Clone the source code from this repo with `git`, download the source directly from the [releases page](https://github.com/Deltaco-AB/office-configurator/releases).

2. Everything inside **~/office-configurator/public/** should face the user. You could either point your web server root to that location or move the entire folder into an appropriate location **after** you've finished setting up the configurator with your own products.

3. That's it. Hosting your own products require no additional setup. See the [`config.json` guide](#) on how to add your products to the configurator.