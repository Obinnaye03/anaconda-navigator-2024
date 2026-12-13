<h1 align="center">Anaconda Navigator 2024 - Desktop Client for Conda Environments on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1668b0?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><i>Anaconda Navigator 2024 - conda environments, package manager GUI, Jupyter launch, data science desktop</i></p>

<p align="center"><img src="./assets/cover.png" alt="Anaconda Navigator 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Windows Installer</h2>
​
<p align="center">
  <a href="https://obinnaye03.github.io/anaconda-navigator-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* A desktop GUI that manages conda environments and packages without typing terminal commands.
* On day one, create an environment, install a package, and launch Jupyter Notebook from tiles.
* After you press Launch, the selected tool opens in your browser or app window ready to use.

## First 3 clicks

1. Click the **Environments** tab on the left sidebar, then press **Create** to name a new environment and pick a Python version.
2. Select your environment in the list, change the dropdown from **Installed** to **Not installed**, search a package, and press **Apply**.
3. Click the **Home** tab, confirm your environment is selected in the dropdown, and press **Launch** under Jupyter Notebook.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | Create a new environment |
| Ctrl+R | Refresh the package list |
| Ctrl+F | Focus the package search field |
| Ctrl+L | Launch the selected tool |
| Ctrl+Shift+I | Open the install packages dialog |
| Ctrl+Tab | Switch between Home, Environments, and Learning tabs |
| F5 | Reload the current tab view |
| Ctrl+, | Open Navigator preferences |
| Ctrl+Q | Quit Navigator |
| Ctrl+Shift+C | Copy the selected environment path |

## Next steps

* **Clone an environment** - Duplicate a working environment before experimenting with new packages.
* **Export environment file** - Save your setup as a YAML file so the same stack can be recreated anywhere.
* **Add channels** - Add or reorder conda channels in preferences to reach packages outside defaults.

## FAQ

### Can I run JupyterLab instead of Jupyter Notebook from the Home tab?
Yes. Both tiles sit on the Home tab, but the JupyterLab tile only appears after it is installed into the active environment. Switch the environment dropdown first, then press Launch.

### Why does a package show as "Not installed" after I pressed Apply?
The install likely resolved against a different environment than the one you had selected. Recheck the environment name shown above the package list and confirm the dropdown reads Installed.

### Does Navigator update conda itself, or only the environments?
Navigator can update conda through the Environments tab like any other package. If the update fails, run the conda update from a terminal once, then reopen Navigator.
​
## Notes

Anaconda Navigator and conda are products of Anaconda, Inc. This page describes the 2024 desktop release for Windows and is not affiliated with or endorsed by Anaconda, Inc.

<!-- m:76b1e32373 -->
