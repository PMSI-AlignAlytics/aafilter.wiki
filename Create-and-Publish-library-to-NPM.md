# Create and Publish library to NPM
`git clone https://github.com/AAMarcosHannecke/aafilter.git`

## Library files
The library files are located in `/projects/aafilter`


## Local testing
**IMPORTANT:** It's required to have _Alytic_ and _Serfalytic_ dev environments running

* Install dependencies `npm install`
* [Directive properties](https://github.com/AAMarcosHannecke/aafilter#directive-properties). 
Pass the required properties in the filter directive located `src/app/app.component.html`. 


## Publish library on NPM
1. `ng build aafilter` - Build library for production
2. `cd /dist/aafilter` - Change directory 
3. `npm login` - Login into NPM account 
4. `npm publish` - Publish library 
