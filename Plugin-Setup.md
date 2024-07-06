## Plugin Setup

[![latest release](https://img.shields.io/gradle-plugin-portal/v/gg.rohan.beak)](https://plugins.gradle.org/plugin/gg.rohan.beak)

<details>
<summary><b>Step 1: Adding the plugin</b></summary>

Add the plugin to the `build.gradle.kts`

```kotlin
plugins {
  // Add this line in the plugins section
  id("gg.rohan.beak") version "0.1"
}
```

The above code will apply the `beak` plugin to your project.

</details>

> [!CAUTION]
> The plugin currently extracts secrets and sensitive credentials directly from the `build.gradle.kts` file instead of using a separate file. This will be fixed soon in an upcoming update

<details>

<summary><b>Step 2: Configuring the  plugin</b></summary>

Add the following section to the `tasks` section of `build.gradle.kts`

```kotlin
tasks {
  // Add the following section
  beak {
    // This section adds one server to the beak project
    server("<your_server_name>") {
      serverId = "<pterodactyl_8_character_serverid>"
      uploadMapping = mapOf(
        File("${project.rootDir}/build/libs/plugin_jar_name").toPath() to "plugins/"
      )
      uploadMethod = UploadVia.SFTP
      sftp {
        hostname = "<hostname_without_port_or_http://_here>"
        username = "<your_pterodactyl_username>"
        passowrd = "<your_pterodactyl_password>"
        port = 2022
      }
      http {
        panelUrl = "<pterodactyl_panel_url_here>"
        apiKey = "<pterodactyl_api_key_here>"
      }
    }
  }
}
```

The above code will add one server to beak config.
You can add multiple servers by just using the server function closure

</details>