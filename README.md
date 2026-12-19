# Video Progress Tracker

A PHP application for browsing videos, separating watched and unwatched entries and saving viewing reports.

## Interface previews

Browser captures of the application's original HTML and CSS. The home page is rendered unchanged, and the login form shows the original GET markup. PHP, MySQL and report submission were not exercised by these static previews.

| Sign in | Home screen |
| --- | --- |
| [![Sign-in form](docs/screenshots/login.jpg)](docs/screenshots/login.jpg) | [![Video navigation](docs/screenshots/home.jpg)](docs/screenshots/home.jpg) |

**Historical project:** The original demo login does not establish a server-side authenticated session. Keep the application in an isolated local environment until authentication, authorization and database configuration are redesigned.

## Before running

Use PHP with the `mysqli` extension and a local MySQL instance. Review the connection settings in [the PHP pages](WhactVideo) and configure a disposable database with a compatible `data` table. The repository does not supply a complete SQL import. Check the expected columns and media paths before testing.

## Local preview

Run from the repository root. The spelling of the document directory matches the source tree.

```sh
php -S 127.0.0.1:8080 -t WhactVideo
```

Open [the local entry page](http://127.0.0.1:8080/). Follow a test video from [the home page](WhactVideo/anasayfa.php) to [its detail page](WhactVideo/video_detay.php), then inspect [report handling](WhactVideo/save_report.php). Use sample viewing records and keep the development server local.
