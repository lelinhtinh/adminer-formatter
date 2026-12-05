# Adminer Formatter

Adminer Formatter is a Chrome Extension that adds SQL formatting functionality to the Adminer query editor.

## Features

- Formats SQL queries directly within the Adminer interface.
- Utilizes the `sql-formatter` package for robust and accurate formatting.
- Designed to maintain backward compatibility with older Adminer versions.

## Installation

1. Download or clone this repository.
2. Open Google Chrome and navigate to `chrome://extensions/`.
3. Enable "Developer mode" in the top right corner.
4. Click "Load unpacked" and select the directory containing this extension.

## Usage

Once installed and enabled, the extension will automatically add formatting capabilities to the SQL query textareas in Adminer.

## Development

The extension relies on a minified version of the `sql-formatter` package located at `libs/sql-formatter.min.js`.

To try the SQL editor fixture, start a local HTTP server from the repository root:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/tests/query-editor.html` in Chrome and click **Format**. The page loads the actual formatter bundle and content script. A small stand-in supplies Adminer's highlighting hook. The page runs without PHP, a database, or an installed extension.

## Credits

This project uses and is inspired by the following open-source projects:

- [Adminer](https://github.com/vrana/adminer) (v5.4.2)
- [SQL Formatter](https://github.com/sql-formatter-org/sql-formatter) (v15.8.2)

## License

MIT License
