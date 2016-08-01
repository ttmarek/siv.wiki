### Why use webpack for each window (rendere process) code?
_It's not strictly needed since require statements work in the renderer process, but_
 - `require` is horribly slow

### Why does every window get its own directory in source?
 - To help distinguish between code that runs in the main process, and the renderer process.