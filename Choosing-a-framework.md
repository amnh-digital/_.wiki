# Choosing a framework

This page will outline the factors for deciding what application framework to use when starting a new project.

## Web-first approach

By default, you should start developing an app as a web app, unless your project clearly falls under a category in the [next section](#when-not-to-use-web-stack). The benefits of this approach are as follows:

- Fast development time allows for rapid prototyping of ideas and design approaches
- Can be published on the web to easily share prototypes internally during the development process
- Large developer community and open-source resources available to leverage
- Easier to maintain due to previous point
- Benefits from accelerated improvements to browser technology driven by growing web industry needs (e.g. WebGL, Web Audio, Service Workers, etc)
- Can (more) easily be ported to different platforms (kiosk, mobile, web, etc)
- Leverages accessibility features of browser to help for ADA compliance
- Analytics mostly for free

## When not to use web stack

Consider using [Cinder](https://libcinder.org/), [TouchDesigner](https://www.derivative.ca/), or [OpenFrameworks](https://openframeworks.cc/) if you app falls under the one or more of the following categories:

- Very graphics intensive (e.g. a lot of 3d, media, or screens)
- Performance is an issue
- App need access to native features, resources, or controls

If your app is essentially a video game, consider [Unity](https://unity.com/)

## Using web app as a native app

You can package a web app as a native/desktop app using [Electron](https://electronjs.org/). This allows you to launch a web app in "kiosk" mode with more control over user interaction and gives access to some native functionality.

- [Electron Boilerplate](https://github.com/nbartzokas/boilerplate-electron)
- [Existing AMNH Electron projects](https://github.com/amnh-digital/_/wiki#electron-projects)