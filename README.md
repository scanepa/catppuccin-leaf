<!-- panvimdoc-ignore-start -->

<h3 align="center">
    <img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/logos/exports/1544x1544_circle.png" width="100" alt="Logo"/><br/>
    <img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
    Catppuccin for <a href="https://github.com/rivolink/leaf">leaf</a>
    <img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
</h3>

<p align="center">
    <a href="https://github.com/scanepa/catppuccin-leaf/stargazers"><img src="https://img.shields.io/github/stars/scanepa/catppuccin-leaf?colorA=363a4f&colorB=b7bdf8&style=for-the-badge"></a>
    <a href="https://github.com/scanepa/catppuccin-leaf/issues"><img src="https://img.shields.io/github/issues/scanepa/catppuccin-leaf?colorA=363a4f&colorB=f5a97f&style=for-the-badge"></a>
    <a href="https://github.com/scanepa/catppuccin-leaf/contributors"><img src="https://img.shields.io/github/contributors/scanepa/catppuccin-leaf?colorA=363a4f&colorB=a6da95&style=for-the-badge"></a>
</p>

<p align="center">
    <img src="images/leaf-catppuccin-combined.png" width="600">
</p>

<p align="center">
This port of <a href="https://github.com/catppuccin/">Catppuccin</a> is special because it was the first one and the one that originated the project itself. Given this, it's important to acknowledge that it all didn't come to be what it is now out of nowhere. So, if you are interested in knowing more about the initial stages of the theme, you can find it under the <a href="https://github.com/catppuccin/nvim/tree/v0.1">v0.1</a> tag.
</p>

## Previews

<details>
<summary>🌻 Latte</summary>
<img src="https://user-images.githubusercontent.com/56817415/213473391-603bdc68-68f4-4877-a15a-b469040928b5.png"/>
</details>
<details>
<summary>🪴 Frappé</summary>
<img src="https://user-images.githubusercontent.com/56817415/213473368-16931b70-fd84-4a89-a698-1b1bca1f82de.png"/>
</details>
<details>
<summary>🌺 Macchiato</summary>
<img src="https://user-images.githubusercontent.com/56817415/213473285-7bd858be-6947-4d9e-8c01-2573cbc7e76c.png"/>
</details>
<details>
<summary>🌿 Mocha</summary>
<img src="https://user-images.githubusercontent.com/56817415/213471997-34837219-88cc-4db2-baca-e25813a89789.png"/>
</details>

<!-- panvimdoc-ignore-end -->

## Installation

1. Copy the 4 toml files in `~/.config/leaf/themes/` (create the directory if it does not exists).
2. Run 

```shell
# Example
leaf --theme catppuccin-mocha <your .md file>
```

## Configuration

If you decide to use one of the four themes as your default run 

```shell
leaf --config
```

and change the line starting with theme with something like:

```toml
theme = "catppuccin-mocha"
```

The configuration is divided into several sections:

All flavors are based on the [Catppuccin palette](https://github.com/catppuccin/catppuccin).
