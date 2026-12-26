# Pokédex

Browse the first 151 Pokémon, search by name and compare stats in a detail view. Built with **JavaScript, HTML and CSS** using the [PokéAPI](https://pokeapi.co/).

[Live demo](https://christianmulugeta.github.io/POKEDEX/)

## Screenshots

![German Pokédex with eight Pokémon cards and a search bar](docs/screenshots/grid.webp)

![Glurak detail view showing types, attack and defence](docs/screenshots/detail.webp)

## Try it

1. Open a card to see its types and stats. Use the arrows to move between entries.
2. Load another batch, then search for a name using at least three characters.
3. Clear the search to return to the full list of loaded entries.

**Search only covers entries already loaded.** If a name is missing, clear the search and load more Pokémon.

## How it works

- [Data loading and filtering](script.js) use an offset and a batch size of 20. The last request is capped at the remaining entries.
- The search normalizes the query and compares it against the available localized names for each entry.
- [Templates](scripts/template.js) keep the markup separate from the data loading logic. [Translations](scripts/translations.js) provide interface text.

## Run locally

Clone the repository and start a static server from its root. For example, with Python 3:

```sh
git clone https://github.com/ChristianMulugeta/POKEDEX.git
cd POKEDEX
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/) in your browser. You can also use the Live Server extension in VS Code.

An internet connection is required to load Pokémon data.
