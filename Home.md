_Under construction. Feel free to edit freely_

Here is where any AMNH staff working on interactives, media, and digital platforms in museum exhibits should put their best practices and resources. This should be a place to go if you are starting a new project that has a digital/interactive/media component.

## How to contribute

- Feel free to add or edit pages on this Wiki. [Instructions here](https://help.github.com/en/articles/adding-or-editing-wiki-pages) and [here](https://help.github.com/en/articles/editing-wiki-content). There are no rules yet, so edit freely.
- For miscellaneous assets or scripts, you can add them to the [parent repository](https://github.com/amnh-digital/_) or simply link to an external repository or document.
- This page will be the table of contents, so link new pages from here if they are not referenced on another page.

## Table of contents

### Software concerns

- [Inventory of existing projects and their stacks](https://amnh.sharepoint.com/:x:/r/sites/DigitalMedia/_layouts/15/Doc.aspx?sourcedoc=%7B4f7ed30f-e411-4755-8939-d2bc86f2ca11%7D&action=default&cid=7607b5a0-32d6-4058-a865-5f58d482d1c5)
- Choosing an OS
   - OSX
       - [Configuration](https://github.com/nbartzokas/conf/blob/master/os/OSX.md) (or automated [Provisioner](https://github.com/nbartzokas/mac-provisioner)) to prepare machine for kiosk mode
       - [Bandaids](https://github.com/nbartzokas/bandaids)
       - [Using launchd](https://github.com/nbartzokas/conf/tree/master/launchd) for launching and keeping apps alive
   - Windows
       - [Configuration](https://github.com/nbartzokas/conf/blob/master/os/Windows.md) to prepare machine for kiosk mode
- [Choosing a framework](https://github.com/amnh-digital/_/wiki/Choosing-a-framework)
   - Web stack/Electron app
       - [Electron Boilerplate](https://github.com/nbartzokas/boilerplate-electron)
       - [Existing Electron projects](#electron-projects)
       - [Existing Web projects](#web-projects)
   - Unity
       - [Unity/Git setup](https://github.com/nbartzokas/conf/blob/master/unity/UnityGit.md)
       - [Existing Unity projects](#unity-projects)
   - OpenFrameworks
   - Cinder
   - TouchDesigner
- Remote access
- Local caching/mirroring
   - [Service worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
   - [Service Worker Cookbook](https://serviceworke.rs/)
   - [The offline cookbook](https://jakearchibald.com/2014/offline-cookbook/)
- Content store (CMS)
- Asset store (DAM)
- Data store
- Monitoring
- Analytics
- Version control

### Hardware concerns

- Electronic objects/controls
   - Slider guide
   - Knob guide
   - Button guide
- Touch screens
   - Tablet guide (e.g. iPads)
   - Touch table guide
   - Oversize touch screen
- Motion sensing guide
- Projection mapping guide
- AR guide
- VR guide

### Design concerns

- Visual style guide
    - Official colors
    - Official logo
    - Official font
- Interaction style guide
- Accessibility concerns (we've started a repository [here](https://github.com/amnh-digital/_/wiki/Digital-accessibility))
    - [WCAG 2.0 Guidelines](https://www.w3.org/TR/WCAG20/)
    - [WebAIM](https://webaim.org/standards/wcag/checklist) - more friendly docs for WCAG 2.0 compliance
    - [ADA Standards for Accessible Design](https://www.ada.gov/2010ADAstandards_index.htm)
    - [Smithsonian Guidelines for Accessible Exhibition Design](https://www.si.edu/Accessibility/SGAED)
    - [Microsoft Inclusive design toolkit](https://katholmesdesign.com/inclusive-toolkit)

### Project links

Links to code repositories and documentation of existing digital projects in the museum halls.

#### Native mobile app projects

- [Explorer 2.0](https://github.com/amnh-digital/amnh-explorer-shared)
   - [iOS](https://github.com/amnh-digital/amnh-explorer-ios)
   - [Android](https://github.com/amnh-digital/amnh-explorer-android)

#### Web projects

- [River Ecology](https://github.com/amnh-digital/river-ecology-sa) - Contains source code for [super article](https://www.amnh.org/learn-teach/curriculum-collections/river-ecology)
- [Ology](https://github.com/amnh-digital/ology) - Contains source code for [Ology website](https://www.amnh.org/explore/ology)

#### Electron projects

- [Hall of Planet Earth Climate Wall Apps](https://github.com/amnh-digital/hope-climate-ia) and [Documentation](https://github.com/beefoo/climate-wall-docs) - Contains source code for web/Electron apps, setup docs, and process documentation
- [Hall of Planet Earth Ice Core App](https://github.com/amnh-digital/hope-icecore) - Contains source code for web/Electron app and setup doc
- [Tree of Life](https://github.com/amnh-digital/tree-of-life-game) - Contains source code for touch table web/Electron app
- [Northwest Coast Digital Totem](https://github.com/amnh-digital/nwc-digital-totem) - Contains source code for web/Electron app and setup docs
- [Earthquake Explorer](https://github.com/jcontour/amnh_earthquake) in the Discovery Room - Contains source code for web/Electron app and setup docs

#### Unity projects

- [Hall of Universe Star Pose](https://github.com/amnh-digital/hou-starpose) - Contains source code for Unity+kinect app and setup doc
- [Hall of Universe Sun Light Wavelengths](https://github.com/amnh-digital/hou-sun) - Contains source code for Unity+kinect app and setup doc