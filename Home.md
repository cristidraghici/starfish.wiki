The wiki currently contains guidlines and ideas for the Starfish Framework Refactor.

# Coding
- 4 dots instead of tabs;
- use try/catch structure for avoiding fatal errors;

# Important
- keep in mind validation for in and out data;
- keep in mind the error system;
- keep in mind the localization of errors;

# Tools
- integrates composer;
- integrates artisan similar command
  - used for creating the translations
  - building the "One-file-app"
  - creating the base of an application
- includes a migrations/seeds system for updating the applications

# Problems to solve
- proxy for maps;
- keep in mind accessibility, make it as friendly as possible for new coders;

# Ideas
- make all the commands chainable;
- create the framework in a namespace, accessible by running the starfish() command, which could be changed in the configuration of the app;
- include a solution for automated testing;
- create an easy to use documentation page, with code description and code samples;
- preconfiguration for registry, groups, authentication system (authentication will have a loginas button);
- starfish() will continue to act as a registry/service locator and this will be the main idea for the project;
- create a *sandbox* environment when debug is active
- create API wrappers for existing services: stripe, sms sender (twillio) etc
- apply middleware on certain routes/object methods

# Basic idea for the apps
- Starfish will create a JSON api which will be used by another section which could be build using Starfish or something else.

# Interesting articles to take into consideration
- https://en.wikipedia.org/wiki/SOLID_%28object-oriented_design%29 (SOLID - medium to large projects, MVC - small and medium projects)
- https://github.com/peej/tonic
- https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm
- http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod

# Kind regards
Thank you for the ideas and support provided in the Zend developers group on linkedin.
