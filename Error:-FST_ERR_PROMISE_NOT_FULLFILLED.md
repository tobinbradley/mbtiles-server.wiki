[@JamesChevalier](https://github.com/JamesChevalier) saw this error when using mbtiles-server with 600+ MBTILES files. He found [adding an explicit return](https://github.com/tobinbradley/mbtiles-server/pull/4) fixed the problem, but that solution caused an issue in at least one version of NodeJS.

If you run in to this issue, you might try adding an explicit return to see if it fixes the problem.