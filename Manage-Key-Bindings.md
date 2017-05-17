---

- [Configurations](#configurations)
  - [Default configurations](#default-configurations)
  - [Create or duplicate configurations](#create-or-duplicate-configurations)
  - [Edit the configuration file](#edit-the-configuration-file)
- [Key Bindings](#key-bindings)

---

IINA provides convenient GUI based on mpv's `input.conf` system.

![UI](http://i.imgur.com/cQ9tEMk.png)

## Configurations

IINA supports multiple key binding configurations, each of which can contain a set of key bindings. You can choose the **active** configuration from the menu (①). Start from v0.0.8, you can switch between configurations without restarting IINA.

Each configuration is associated with a `.conf` file in mpv's `input.conf` format, which will be created and updated by IINA automatically.

#### Default configurations

IINA is shipped with some default configurations as listed below. Default configurations _cannot be deleted or modified_, therefore, you must [duplicate](#create-or-duplicate-configurations) one of them to modify key bindings.

|Name|Description|
|---|---|
|IINA Default|A modified configuration based on mpv's default `input.conf`.|
|MPV Default|MPV's original `input.conf`.|

#### Create or duplicate configurations

You can simply duplicate current configuration by clicking "Duplicate" button (②). IINA will prompt you a configuration name. Please try not to include symbols in the name. When finished, IINA will switch to the duplicated configuration and now you can add or delete key bindings.

If you prefer creating an empty configuration and want to [edit it manually](#edit-the-configuration-file), there's also a "New" button, which will create a `.conf` file from scratch.

#### Edit the configuration file

In case of you want to **edit the `.conf` file directly**, please follow the following steps:

1. Click "reveal the config file in Finder" button to locate the file.
2. Edit the file with your favorite text editor.
3. Switch to another configuration and switch back to reload the modified file.

## Key Bindings