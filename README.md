# Archive Box Labels

Assign stable box and slot labels to an ordered archival accession list.

![Sample run from Archive Box Labels](docs/demo.webp)

## Run

Install Node.js 22 or newer. Run these commands from the repository root.

```sh
node app.mjs sample.json
```

Replace `sample.json` with a JSON file following the same structure. The app prints a JSON report to standard output.

The prefix uses 1 to 10 letters or digits. Provide a capacity of 1 to 99 and a list of distinct accession IDs.

## Verify

Run `python check.py` with Python 3.11 or newer after the build step when applicable. The check verifies the bundled scenario and confirms that an invalid input returns an error.

## Report field `freeSlots`

Shows how many additional records fit in the last allocated box. Empty or full boxes leave zero spare allocated slots. Input files can use UTF-8 with or without a byte order mark.
