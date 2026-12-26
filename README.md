# MML to DB Uploader

Desktop app that takes text dumps from Huawei MML commands, combines them into one clean table per topic, and puts them into a MariaDB or MySQL
database.

> The source code is private. This page shows what the app does and how it thinks.

![Main window](assets/screenshots/main_window.png)

## The problem it solves

Cell settings, power settings, sector split, VSWR and RET data come out of the network as separate text files, one per command. To use them in a
report they must be matched cell by cell and loaded into a database, every time again.

## What it does

- Finds the needed files in a folder by their name pattern and shows what is missing
- Combines cell data with power and sector split data
- Loads VSWR and RET data beside it
- Updates rows that exist and adds rows that are new, so a second upload makes no doubles
- Loads in batches; when a batch fails, goes row by row and names the site that caused it

## How it works

```mermaid
flowchart LR
    A[Folder with MML text files] --> B[Find files by name pattern]
    B --> C[Read each table]
    C --> D[Combine cell, power and sector split data]
    C --> E[VSWR data]
    C --> F[RET data]
    D --> G[Load in batches]
    E --> G
    F --> G
    G --> H[(MariaDB or MySQL)]
    G -. batch failed .-> I[Row by row, report the site]
    I --> H
```

The steps in more detail: [docs/LOGIC.md](docs/LOGIC.md)

## Built with

Python, Tkinter, pandas, SQLAlchemy.

## Licence

All rights reserved. This page describes how the app works; the source code is private. The ideas are free to learn from, the app and this page are not
free to copy. See [LICENSE](LICENSE).

## Author

**Hadi Fauzan Hanif**, RF and network optimisation tools
- Portfolio: [hadproject.my.id](https://hadproject.my.id)
- Email: [hadifauzanhanif@gmail.com](mailto:hadifauzanhanif@gmail.com)
- LinkedIn: [Hadi Fauzan Hanif](https://www.linkedin.com/in/hadi-fauzan-hanif-0b407b174/)
- Coffee: [saweria.co/HDfauzan](https://saweria.co/HDfauzan)
