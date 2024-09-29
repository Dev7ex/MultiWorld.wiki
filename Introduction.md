To get started with the MultiWorld API, you'll need to create a main class and a plugin.yml file. The plugin.yml file provides essential information about the plugin that is required for it to function within the Minecraft server environment.

# plugin.yml Attribute List (Alphabetical)

The `plugin.yml` file defines important attributes for your plugin. Below is an alphabetical list of the key attributes:

- **api-version**: The Minecraft API version your plugin is compatible with (e.g., `1.16`, `1.17`).

- **author**: The author(s) of the plugin.

- **commands**: Defines the commands your plugin provides, including command descriptions, usage, and permissions.

- **default-permission**: Defines the default permission level (`true`, `false`, `op`, `not op`).

- **depend**: A list of plugin names that your plugin depends on. These plugins must be loaded before your plugin.

- **description**: A brief description of what the plugin does.

- **libraries**: A list of external libraries the plugin depends on, which will be automatically downloaded by the server if not present.

- **load**: Specifies when the plugin should be loaded. Valid values: `STARTUP`, `POSTWORLD`.

- **loadbefore**: A list of plugins that should be loaded after your plugin.

- **main**: The fully qualified name of the main class that extends `JavaPlugin`.

- **name**: The name of the plugin.

- **permissions**: Specifies the permissions the plugin provides, including default permission settings.

- **prefix**: A short prefix that will appear in log messages and player chats.

- **softdepend**: A list of plugin names that your plugin can use if they are loaded, but it does not depend on them.

- **version**: The version of the plugin.

- **website**: A URL to the plugin's website or project page.
