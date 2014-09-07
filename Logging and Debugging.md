Cloudbrowser uses a combination of [debug](https://github.com/visionmedia/debug), console object and file logging.

## debug log

[debug](https://github.com/visionmedia/debug) is already adopted by some packages Cloudbrowser depends on. To turn on all debug logs, set the DEBUG environment variable like below before start Cloudbrowser.

```sh
export DEBUG=*
```

Turn on Cloudbrowser logs

```sh
export DEBUG=cloudbrowser:*
## master log only
export DEBUG=cloudbrowser:master:*
## worker log only
export DEBUG=cloudbrowser:worker:*
## virtual browser log only
export DEBUG=cloudbrowser:worker:browser:*
```

Turn on third party package logs
```sh
## turn on log for socket.io
export DEBUG=socket.io:*
## turn on log for express js
export DEBUG=express:*
```

You can turn on debug logs for multiple namespaces by using a space or comma separated string

```sh
## turn on log for express js and cloudbrowser
export DEBUG=express:*,cloudbrowser:*
```

### In browser

Socket.io also use debug in client javascript code, turn on debug log by setting localStorage.debug in the browser console and refresh. You only need to set this variable once for every domain.

```javascript
// turn on debug log for all in browser
localStorage.debug='*';
// turn off debug log for all
localStorage.debug=null;
// turn on for socket.io client
localStorage.debug='socket.io-client:socket';
```

## console

We use console to print important information

## file logging

Write messages between client and server to logs/socketlog_[browser id].log.
By default, file logging is turned off.

Enable file logging on server side, set disable logging to false in the script to start master node
```sh
# --disable-logging=false
coffee --nodejs --debug src/master/single_machine_runner.coffee examples benchmarks/framework/apps/benchmark --disable-logging=false
```

To log messages triggered in web browser.
In the browser console, set localStorage.cblogging variable and refresh.

```javascript
localStorage.cblogging='true';

//turn off
localStorage.cblogging='false';
```

To log messages triggered by benchmark tool.
Set server logging in benchmark scripts.

```sh
# --server-logging true
coffee benchmarks/clients/client_process.coffee --browser-count 5 --client-count 20 --server-logging true --configFile benchmarks/clients/chat_benchmark.conf --app-address http://localhost:3000/chat4
```

==========

# Debugging

Use [node-inspector](https://github.com/node-inspector/node-inspector)

```sh
# start node-inspector
node-inspector

# start in debug mode and block,  --debug-brk
coffee --nodejs --debug-brk src/master/single_machine_runner.coffee examples

node --debug-brk script.js

# start in debug mode, --debug
coffee --nodejs --debug src/master/single_machine_runner.coffee examples

node --debug script.js


```