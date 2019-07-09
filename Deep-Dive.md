# Plugins
RESTore uses plugins to provide the output of a `.rstr` file to the user. 
There are two types of plugins: `language` and `database`.

## Language Plugins
Language plugins provide hooks for RESTore to call out to for code generation.
A language plugin provides two parts: A language (i.e. JavaScript) and a framework in that language (i.e. Node/Express).


## Database Plugins