In release 0.5.0.0, we integrated a simple in-game browser. Now we can open Pay Station inside the game without an external browser.

### Architecture
- The basis repository: https://github.com/kblok/puppeteer-sharp.
- A MonoBehaviour wrapper over this repository.

### Content
- The libraries packaged into `dll` for working with the browser. In the future, we plan to create an open source Unity asset.
- The example named as `SinglePageBrowser2D`.

### What happens when you instantiate an in-game browser prefab:
- The separate thread for the browser instance is started. It makes the Unity application and browser instance work in different threads.
- Before starting, the browser begins a fetching procedure - it compares the current and latest revisions. If there is no browser installed, the latest browser revision will be downloaded (the first download file size is 300 MB).
- Chrome browser instance starts in the headless mode.
- MonoBehaviour catches user input and sends it to the browser.
- MonoBehaviour requests screenshots from the browser and updates the texture.

### Limitations
- One page per browser instance. More pages require instantiating a prefab many times.
- Missing navigation features: Back, Forward, etc.
- Keyboard input sends uppercase symbols only.

