To add a new command to the Bot add the file in **commands** with the name `<NAME>.js`  
  
add this in the file to start

```javascript
module.exports = {
    name: "<NAME>",
    aliases: ["<ALIAS>"],
    category: '<CATEGORY>',
    utilisation: '{prefix}<UTILISATION>',

    async execute(client, message) {

    }
}
```
**RPI! is my PREFIX**
* `<NAME>` the name of the command
* `<ALIAS>` a alias of the command for example `i`from `ip`
* `<CATEGORY>` the category your command is 
* `<UTILISATION>` how to use it for example `RPI!ip` 

and in goes what your commands does 

```javascript
async execute(client, message) {

    }
```

you can also use args in your command simply add args to the execute 
```javascript
async execute(client, message, args)
```
