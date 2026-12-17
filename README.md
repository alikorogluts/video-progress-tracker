# Video viewing tracker

A PHP application for browsing videos, separating watched and unwatched entries and saving viewing reports.

## Before running

Use PHP with the `mysqli` extension and a local MySQL instance. Review the connection settings in [the PHP pages](WhactVideo) and configure a disposable database with a compatible `data` table. The repository does not supply a complete SQL import. Check the expected columns and media paths before testing.

## Local preview

Run from the repository root. The spelling of the document directory matches the source tree.

```sh
php -S 127.0.0.1:8080 -t WhactVideo
```

Open [the local entry page](http://127.0.0.1:8080/). Follow a test video from [the home page](WhactVideo/anasayfa.php) to [its detail page](WhactVideo/video_detay.php), then inspect [report handling](WhactVideo/save_report.php). Use sample viewing records and keep the development server local.
