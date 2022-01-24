# API

## How to get access to the API

Make a new instance of the api with

`PrivateMinesAPI privateMinesAPI = PrivateMines.getAPI();`

This'll get you access to the API with all the methods in.

You can either access the Mine Factory or the Mine Storage these are the two main things.

## How to access the Mine Factory

The mine factory is what is used to create the actual physical mines, it gathers all of the data from the mine type specified and creates a Private Mine from all of that at the location

To access the factory you can use the API linked above in such a way

`
MineFactory mineFactory = privateMinesAPI.getMineFactory();
`

You can use the wiki page of Mine Factory linked [here](https://github.com/UntouchedOdin0/PrivateMinesOOP/wiki/API---Mine-Factory) to explain how to use the Mine Factory