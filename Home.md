Welcome to the contenta_consumers wiki!
You will find informations about how consumers should be impletemented

# Consumers implementation guidelines

## wireframes

Consumers MUST implement those wireframes :
https://www.drupal.org/node/2818741#comment-12114776

## Hosting, CSS & html, Urls structure, Models, Architecture, Cache, Service workers etc ...

Consumers are free to choose tools which fits best their projects concerning those points; because there is a wide variety of consumers with sometime very different needs.

If you need an host with node.js support, you may consider [Heroku](https://dashboard.heroku.com/login) or [now](https://zeit.co/now) free plans.

## public API

Consumers may use public JSON-API :  https://dev-contentacms.pantheonsite.io/api/

## JS Library to consume contenta CMS JSON-API

To discuss : maybe we SHOULD try to all use and PR waterwheel library from acquia to centralize our efforts. This is the most advanced library to consume JSON API; but may not be possible for all consumers.
see :  
https://github.com/acquia/waterwheel.js/issues/60  
https://github.com/acquia/waterwheel.js/issues/58
https://github.com/contentacms/contenta_jsonapi/issues/103

# Getting started with public JSON API

## JS Useful libraries to request clients : 

waterwheel : 
https://github.com/acquia/waterwheel.js#json-api

jsonapi-parse : resolve nicely included and relationships from JSON response object.
https://www.npmjs.com/package/jsonapi-parse

Subrequests : experimental for now but allows to create several json api requests in one single http request
https://www.npmjs.com/package/d8-subrequests

Transform an object to a json api query string, use this only if waterwheel is not a solution for you, because waterwheel do almost the same things with params :
https://www.npmjs.com/package/d8-jsonapi-querystring


## API endpoints
Recipes:
https://dev-contentacms.pantheonsite.io/api/recipes

Recipes categories : 
https://dev-contentacms.pantheonsite.io/api/categories

