## Prerequisites

1. **Spigot Server**: Ensure you have a running Spigot server. If not, follow the [Spigot Installation Guide](https://www.spigotmc.org/wiki/spigot-installation/).

2. **Java**: Make sure you have Java 17 or higher installed. You can download it from the [AdoptOpenJDK website](https://adoptium.net/) or another trusted source.

## Step-by-Step Installation

### 1. Download Required Files

- **MultiWorld Plugin**: Download the latest version of the MultiWorld plugin from the [Dev7ex GitHub repository](https://github.com/Dev7ex/MultiWorld).
- **FacilisCommon Plugin**: Download the FacilisCommon plugin from the [Dev7ex GitHub repository](https://github.com/Dev7ex/FacilisCommon) or from the plugin's official page if available.

### 2. Prepare Your Server

1. **Stop Your Spigot Server**: Before adding new plugins, make sure your server is stopped to avoid any issues. Use the following command:
   ```bash
   /stop
   ```

2. Navigate to the Plugins Directory: Go to the plugins folder in your Spigot server directory:
   ```bash
cd /path/to/your/spigot/plugins
   ```

### 3. Install the Plugins

1. **Place the Plugin Files**: Copy the downloaded `.jar` files for MultiWorld and FacilisCommon into the `plugins` directory. You can do this using a file manager or command-line tools. Replace `/path/to/downloaded/` with the path where the `.jar` files are located, and `/path/to/your/spigot/plugins/` with the path to your Spigot server’s `plugins` directory.

   - **Using Command-Line Tools**:
     ```bash
     cp /path/to/downloaded/MultiWorld.jar /path/to/your/spigot/plugins/
     cp /path/to/downloaded/FacilisCommon.jar /path/to/your/spigot/plugins/
     ```

   - **Using a File Manager**:
     1. Open the `plugins` directory of your Spigot server.
     2. Drag and drop the `MultiWorld.jar` and `FacilisCommon.jar` files into this directory.

2. **Verify the Plugins**: Check that the files are correctly placed in the `plugins` directory. This can be done using the command line or a file manager.

   - **Using Command-Line Tools**:
     ```bash
     ls /path/to/your/spigot/plugins
     ```

     You should see `MultiWorld.jar` and `FacilisCommon.jar` listed among the files.

   - **Using a File Manager**:
     1. Navigate to the `plugins` directory.
     2. Ensure that `MultiWorld.jar` and `FacilisCommon.jar` are present in this directory.
