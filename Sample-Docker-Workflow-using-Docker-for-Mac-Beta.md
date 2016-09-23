The following was performed using [Docker for Mac Beta](https://beta.docker.com/docs/) with Webstorm on a Mac as the development environment but should work in any environment that supports docker natively ([dlite may also work in place of Docker Beta](https://github.com/nlf/dlite)) along with node/npm and the `pwd` command.  For more background see [Why Docker](https://github.com/cmelion/generator-ng2-webpack/wiki/Why-Docker%3F).

Steps:
* Check your Docker Beta version by entering `docker -v `at the terminal prompt. Docker version 1.11.1, build 5604cbe is the latest as of May 12, 2016.
* Enter `docker ps` and verify the docker daemon is running.
* Clone the github repo [Docker Workflow](https://github.com/cmelion/ng2-webpack-demo-app/tree/docker-workflow) to a location under your user folder (~/).
* Verify you have the docker-workflow branch
* Open the local repo in the IDE
* Open a terminal
* `npm install -g docker-run` which adds support for [running docker from npm](https://github.com/mafintosh/docker-run) (optional step if docker-start fails with error)
* `npm run docker-start` from a terminal or use the npm tool window
* Once processing completes, open a browser window at [http://localhost:2368](http://localhost:2368)
* Make some changes in ng2-webpack-demo-app/src/app/components/home/template.html
* Observe that your changes are reflected in the browser without having to refresh

Extra Credit:
* Open a terminal window into the docker image and `cat README.md`
* note that it differs from the README.md in the repo
* Override the default [README.md](https://raw.githubusercontent.com/cmelion/generator-ng2-webpack/master/generators/app/templates/README.md) by adding a volume mapping in [docker-compose.yml](https://github.com/cmelion/ng2-webpack-demo-app/blob/docker-workflow/docker-compose.yml)
* `npm run docker-stop`
* `npm run docker-start`
* note that the files are now in sync

Known limitations:
* docker-start (docker run) will fail if run outside the current users home directory.
* IDE's like Webstorm will attempt to validate import paths, the imports may be in the container so [disable the inspection in preferences](https://raw.githubusercontent.com/cmelion/images/master/disable-typescript-validate-imports.png)
* Debugging unit tests can be challenging, see [issue 11](https://github.com/cmelion/generator-ng2-webpack/issues/11)
* Docker Beta 13 [fails to sync edits](https://forums.docker.com/t/docker-beta-13-for-mac-breaks-file-sync-when-using-webstorm-2016/13722) when using Webstorm 2016 and requires additional configuration.  Edits using Sublime, for example, do get synced.
* webpack-dev-server needs [polling set](https://github.com/cmelion/generator-ng2-webpack/issues/46) to support hot-loading on Windows 10.

Notes:
* If you encounter an "Unresolved function or method" error in Webstorm see http://stackoverflow.com/a/35893441 for resolution.
* package.json defaults to using 2368:2368 for port mapping, if you choose to use mis-matched ports (i.e. 2368:32700), hot-loading will fail.  If you need to use another port you can choose from 8000, 8080, 3000, 5000, 2368, 9200, and 8983.
* Kitematic WEB PREVIEW will only test the first port exposed, so if you want to see the preview use port 2368.
* The latest Docker Beta exposes http://localhost, Kitematic still expects http://docker.local, in order to link directly from Kitematic you will need to add docker.local to your hosts file:
`sudo nano /private/etc/hosts`
adding:
`0.0.0.0 docker.local`
* [generator-ng2-webpack on DockerHub](https://hub.docker.com/r/cmelion/generator-ng2-webpack/)

Screen shots:

![npm run docker-start](https://raw.githubusercontent.com/cmelion/images/master/npm_run_docker-start.png)

![View in Kitematic after docker-start is run](https://raw.githubusercontent.com/cmelion/images/master/npm_run_docker-start-kitematic.png)

![Disable Validate Imports](https://raw.githubusercontent.com/cmelion/images/master/disable-typescript-validate-imports.png)