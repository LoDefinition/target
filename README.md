# StartBooster Plugin (WIP)

StartBooster is a Minecraft server plugin designed to boost server boot time performance by delaying plugins from loading until players have joined. This allows ansynchronous loading operations, allowing servers to load instantly while still protecting builds features by disabling plugins and breaking blocks until relevant plugins have loaded. This plugin is easy to install and configure, making it ideal for both new and experienced server administrators.

## Features
- Custom block break and command listeners
- Easy-to-use configuration
- Lightweight and efficient

## Installation
1. Download the latest `StartBooster.jar` from the [Releases](https://github.com/LoDefinition/target/releases) page or build it yourself.
2. Place the `StartBooster.jar` file into your server's `plugins` directory.
3. Restart or reload your Minecraft server.

## Configuration
- Edit the `config.yml` file in the `plugins/StartBooster/` directory to customize the plugin's behavior.
- Refer to the comments in the config file for available options.

## Usage
- The plugin will automatically activate upon server start.
- Use the provided commands and enjoy the enhanced gameplay features.

## Support
If you encounter any issues or have suggestions, please open an issue on the [GitHub Issues](https://github.com/LoDefinition/target/issues) page.

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
