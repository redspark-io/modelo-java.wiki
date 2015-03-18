## How to Run

| Command   |      Description      |
|----------|:-------------:|
fig up | It will download the images and start the containers necessary to start the application
fig stop | It will stop de containers but will keep the files on your system
fig rm | It will remove the containers files from your system but will keep the images

***
* If you want to run:
```bash
$ boot2docker up
$ fig up
```

* If you want to stop, to do some change in your code or free some memory, run `fig stop`.
* If you want to start fresh, with a clean enviroment, run:
```bash
$ fig stop
$ fig rm
$ fig up
```