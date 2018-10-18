# Debug and Publish library to NPM

## Library files
The library files are located in `/projects/aafilter`


## Local setup
**IMPORTANT:** It's required to have _Alytic_ and _Serfalytic_ dev environments running

* `git clone https://github.com/AAMarcosHannecke/aafilter.git`
* Install dependencies `npm install`
* Pass the required properties in the filter directive located `src/app/app.component.html`. <br> More details --><[Directive properties](https://github.com/AAMarcosHannecke/aafilter#directive-properties). 
```
<aa-filter
  endpoint="http://localhost:9000/api/v2/sources/2"
  cardEndpoint="http://localhost:9000/api/v2/decks/1/cards/1">
</aa-filter>
```

## Publish library on NPM
1. `ng build aafilter` - Build library for production
2. `cd /dist/aafilter` - Change directory 
3. `npm login` - Login into NPM account 
4. `npm publish` - Publish library 
