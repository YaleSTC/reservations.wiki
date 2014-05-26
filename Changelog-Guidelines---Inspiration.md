### Inspiration:
* [Fabric](http://www.fabfile.org/) has a great changelog [here](http://www.fabfile.org/changelog.html) that pulls info from their version control system. This is great! (via [blog post](http://bitprophet.org/blog/2013/09/14/a-better-changelog/))
  * It looks like he has turned this into an open-source tool for generating HTML changelogs: [releases](https://github.com/bitprophet/releases), we should investigate!
* [Node.js](http://nodejs.org/changelog.html) has a more basic changelog

### Thoughts:
* I think we should definitely link to the GitHub issue for each bug fix or feature request in the Changelog so people can review the development process.
* We should separate changes into bugs, features, and enhancements (I think they call them "support" in Fabric above), either by labeling each entry or separating them into sections
* Any major changes (e.g. a Ruby version change) should be noted before anything else.