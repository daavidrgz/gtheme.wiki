<div align="center"> <h1><strong>GTHEME</strong></h1> </div>

# Getting Started

## Folder structure
After the installation process, gtheme files should be placed in `~/.config/gtheme`, where you can see a `themes` and a `desktop` folder
where all color schemes and dotfiles are stored, respectively. You may see also a `wallpapers` folder if you
choose to download them.

## General usage
You can interact with gtheme via two different approaches:
* **Command Line Interface (CLI)**

	You can see gtheme's help with `gtheme --help` and `gtheme <subcommand> --help`

	Here are some examples:

	- `gtheme desktop list`: will show all the desktops you've installed.
	- `gtheme desktop add <path/to/desktop>`: will install the specified desktop on `~/.config/gtheme/desktops/<desktop>`.
	- `gtheme theme list`: will show all the themes installed.
	- `gtheme desktop set-default-theme <theme> -d <desktop>`: will set a default theme for the specified desktop.
	- `gtheme desktop apply <desktop>`:  will apply the specified desktop and copy desktop's dotfiles to your `~/.config` folder.
	- `gtheme theme apply <theme>`: will apply the specified theme for the current desktop.

* **Text User Interface (TUI)**

	* If you prefer a Text UI rather than a CLI, execute `gtheme` without any arguments. 
	* In order to see Text UI help and all included functionalities, press `h`.
	* To navigate between **desktops/patterns view** to **fav-themes/themes view**, press `tab`.

## Applying your first desktop
> IMPORTANT: Through this process, you will end up overwriting your current configuration files under `~/.config` with the desktop specific ones.
>
> Please, backup your files before continuing.

### Desktop resources
To see information about all available desktops and **detailed installation instructions** go to [Gtheme-Desktops →](https://github.com/daavidrgz/gtheme-desktops).

In this example, we are going to install the [Simple desktop→](https://github.com/daavidrgz/gtheme-desktops/tree/main/simple).
In that link you can find all desktop dependencies and a *copy and paste* experience for those who are using **Arch Linux**.

### Apply the desktop

After the dependency installation process, it's time to apply the desktop using gtheme. There are two approaches:

* Using the **CLI**: 

```bash
gtheme desktop apply simple
```

* Using the **TUI**:

Run `gtheme` without arguments, move to *simple* desktop and press `enter`.

> IMPORTANT: Please, if your are installing your first desktop, you **need to reboot** your computer after applying it.

Moreover, keep in mind that you must select the Desktop Environment (in our case is bspwm) in your Display Manager (a.k.a. login screen).

## Applying your first theme

At this point, you should have installed a desktop (otherwise it will presumably not work).

As well as before, there are two diefferent methods to apply a theme:

* Using the **CLI**:

```bash
gtheme theme apply {theme}
```

* Using the **TUI**:

Run `gtheme` and press `tab` to switch to the *fav-themes/themes view*. Press `right` or `d` to select the right panel and press `enter` to apply a theme.

Some applications **should now restart** and apply the colors of the selected theme. Nevertheless, there are some apps that either do not support *hot color change* 
or **need a manual restart**.
