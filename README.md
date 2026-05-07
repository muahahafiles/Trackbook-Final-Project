# Trackbook

Trackbook is a tool to help you find the best textbook price. It lets a student
search by textbook title or ISBN, compares from multiple
sources, shows the lowest price, filters the results, and saves
books to a local tracker file so they can be checked again later.

## Project status

While all the sorting and search functionality works. This draft uses mock data instead of real web scraping. A future version could replace the mock listings /with real marketplace scrapers.

## Files

- `main.py` - starts the program and connects the modules.
- `textbook.py` - stores textbook and listing objects.
- `search.py` - returns mock marketplace results.
- `display.py` - prints results in a readable way.
- `user_input.py` - validates and cleans user input.
- `tracker.py` - saves selected textbooks to a local JSON file.
- `test_trackbook.py` - unit tests for the non-interactive parts.
- `TESTING.md` - manual testing steps for the interactive parts.

## How to run the program

From the project folder, run:

```bash
python main.py
```

You can also run one search directly from the command line:

```bash
python main.py --title "Calculus" --max-price 30
python main.py --isbn 978-0-13-468599-1 --condition Good
python main.py --title "Calculus" --save
```

Use this command to see every option:

```bash
python main.py --help
```

## How to use the output

Trackbook automatically sorts the results from cheapest to most expensive, so the best option is always at the top. The "Best deal" line reflects whatever listings are currently on screen so if you've applied filters, it's showing you the best deal within those filters, not across everything.
If you decide to save a search, Trackbook writes the results to a file called tracked_books.json. The next time you save that same book, Trackbook compares the new listings to what it saved before and gives you a heads-up if anything new has appeared.

## How to run the tests

The tests use Python's built-in `unittest` module:

```bash
python -m unittest test_trackbook.py
```

If pytest is installed, this also works:

```bash
python -m pytest test_trackbook.py -v
```

## Known limitations

- The listings are mock listings, not live marketplace data.
- The tracker is a small local JSON file, not a full database.
- The notification feature prints notices in the terminal; it does not send
  emails or text messages.
- The ISBN validator checks the basic format but does not calculate the full
  ISBN checksum.

## Annotated bibliography

- Python Software Foundation. "argparse - Parser for command-line options,
  arguments and subcommands." Python documentation. Used to build the
  optional command line search arguments in `main.py`.
- Python Software Foundation. "dataclasses - Data Classes." Python
  documentation. Used for the `Textbook` and `PriceListing` classes.
- Python Software Foundation. "json - JSON encoder and decoder." Python
  documentation. Used to save and load the local tracker file.
- Python Software Foundation. "re - Regular expression operations." Python
  documentation. Used to clean and validate ISBN input.
- Python Software Foundation. "unittest - Unit testing framework." Python
  documentation. Used to organize and run the unit tests.
- pytest documentation. Used as an optional way to run the unit tests with
  more detailed output.
