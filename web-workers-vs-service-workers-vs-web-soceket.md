Here's a quick reference guide for web workers, service workers, and web sockets:

# Web Sockets
- Web sockets are used for event-based communication between the server and the browser.
- The connection is maintained until either the browser or the server terminates it using a CloseEvent.
- They are ideal for real-time data transfer such as chat apps, online live scores, and Google Maps.
- Web sockets have access to the DOM and are part of the main thread.

# Web Workers
- Web workers allow asynchronous functions to happen on a separate thread.
- They are great for tasks that don't require access to the DOM.
- There are three types of web workers: Dedicated workers, Shared workers, and Service workers.
- Dedicated workers are not reachable by other scripts, just the script that calls it.
- Shared workers can be accessed by multiple scripts and perform any task as long as it's in the same domain.

# Service Workers
- Service workers work on a separate thread and act like a network proxy between the server and the browser.
- They sit between the app, browser, and server, providing a connection that runs in the background.
- They are a type of web worker that can handle network requests, even when offline.