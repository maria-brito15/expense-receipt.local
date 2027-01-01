# Expense receipt

[Português](README.md) · **English**

An income and expense tracker that looks like a paper receipt. It runs in the browser, with no account and no server: just open it and type. The interface is in Portuguese.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white)

**Demo:** https://maria-brito15.github.io/expense-receipt.local/

## Features

- Income and expense entries, with editing and highlighter colors
- Opening balance and an always-visible summary with the final balance
- Search, filter by type and sorting by date, amount or name
- CSV import and export
- PDF export, through the browser's print dialog
- Light and dark mode
- Installable as an app and available offline
- Data stored only in the browser, in `localStorage`

## Tech stack

| Layer | Choice |
|---|---|
| Interface | HTML and CSS |
| Logic | JavaScript, no dependencies |
| Storage | `localStorage` |
| Offline | Network-first service worker |
| Hosting | GitHub Pages |

## Why it exists

It was born out of pure laziness. Sorting out grocery spending or finding out what is left at the end of the month shouldn't take a calculator or explaining the context to an AI. It is part of a series of small tools built on the same idea: "this is tedious to do by hand, so why not build something that does it for me?". The previous one was the [file name standardizer](https://github.com/maria-brito15/file-name-standardizer).

## Getting started

Use the [online version](https://maria-brito15.github.io/expense-receipt.local/), or download the project and open `index.html` in your browser:

```bash
git clone https://github.com/maria-brito15/expense-receipt.local.git
cd expense-receipt.local
```

## Project structure

```
index.html   # page structure
style.css    # theme and layout
script.js    # data, filters, CSV and theme
sw.js        # service worker (must stay in the root)
pwa/         # manifest and icons
```

## CSV format

```csv
descricao_mes,gastos e ganhos de julho
saldo_inicial,1200.00
tipo,valor,descricao,cor,data
entrada,3500.00,salário julho,#a8e0b8,2026-07-01T09:00:00.000Z
saida,89.90,mensalidade spotify,#f4a6c6,2026-07-02T10:15:00.000Z
```

The first two lines, with the month name and opening balance, are optional. `entrada` is income and `saida` is an expense. Imported entries are added to the current list.

---

Developed by [Duda P. Brito](https://dudabrito.netlify.app/)

If this tool helped you, [buy me a coffee on Ko-fi](https://ko-fi.com/dudapbrt) ☕
