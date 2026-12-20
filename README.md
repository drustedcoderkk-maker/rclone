# rclone

A personal tool that uses [rclone](https://rclone.org) to sync my own Google Drive accounts with my computer.

## About

KK rclone backup is a small, personal backup setup — no servers, no accounts, no third parties. It relies on rclone to keep local copies of files stored in my Google Drive accounts, with access tokens stored locally on my own computer.

## Website

This repo also hosts the project's small static site:

| File            | Description                    | Link                                                                                    |
| --------------- | ------------------------------ | --------------------------------------------------------------------------------------- |
| `index.html`    | Landing page                   | [View](https://drustedcoderkk-maker.github.io/rclone/)                                   |
| `privacy.html`  | Privacy policy                 | [View](https://drustedcoderkk-maker.github.io/rclone/privacy.html)                       |

To view locally, open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Privacy

KK rclone backup accesses Google Drive files only to sync them to the user's own computer. Access tokens are stored locally on that computer. No data is sold or shared with third parties.

Full details: [privacy.html](https://drustedcoderkk-maker.github.io/rclone/privacy.html)

## Contact

drustedcoderkk@gmail.com
