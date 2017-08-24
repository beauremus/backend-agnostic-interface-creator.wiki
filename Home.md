This is an attempt to create a standard dnd wysiwyg interface builder for Fermilab. There are many data sources and backend structures as each experiment brings in their own knowledge, experience, and requirements.

# Requirements

* The end assembler must be able to produce an interface without the need to touch code
* Components should never restrict the data input in a way that excludes any particular backend

# Inspiration

* [GrapeJS](https://github.com/artf/grapesjs)
  * Open-source launchpad for the project
* [Ionic](https://ionic.io)
  * Interesting concept to compile to native apps, but I'd prefer the [Progressive Web App](https://developers.google.com/web/progressive-web-apps) strategy for simplicity
* [Polymer](https://www.polymer-project.org)
  * Focus on components and using the platform tends toward long-life applications
* [Webflow](https://webflow.com)
  * Beautiful more fleshed out than grapejs