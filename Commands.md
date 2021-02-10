This is a list of available commands for the bot.

# How to read the parameter definitions
* Parameters enclosed with `<>` are required for the command.
* Parameters that are enclosed with `[]` are optional for the command.
* Parameters that have an `@` symbol in the name means that a Discord mention to a user is required in that specific parameter.
* Parameters that are separated by a pipe (`|`) denotes a logical disjunction (i.e. x OR y).
  * If your brain is TypeScript poisoned like mine is, you might identify this as a [union type](https://www.typescriptlang.org/docs/handbook/unions-and-intersections.html#union-types)
* Parameters that are separated by an ampersand (`&`) denotes a logical conjunction (i.e. x AND y).
  * If Microsoft has smoothened your brain like a pebble on the beach, you might know this as an [intersection type](https://www.typescriptlang.org/docs/handbook/unions-and-intersections.html#intersection-types)
* Search commands with parameters that have `X:` where X is the name of a flag allows you to filter results with members of that flag.
  * Additionally, parameters that have a `any of X.fields` flag or flag member where X is the name of a [model](https://github.com/steven-peralta/rosiebot/tree/master/src/db/models) means that you can filter or sort by those fields in the search results. 
* Assume that you must put an executor character at the beginning of every command (by default, it is `!`). 
  * This is omitted because this is a configurable setting in the bot's config file.

## `ssearch [studio:<name>]`

Studio/Series search. Allows you to search for waifus of a specific series, or, if the `studio:` flag is applied, allows you to search for series produced by a specific studio.

## `wcoins [@user]`

Allows you to view the current number that you or another user has.

## `wdaily`

Claims your daily coin gift.

## `wotd`

Views the Waifu of the Day.

## `wowned [@user | sortby:[+ | -]<any of Waifu.fields>]`

Allows you to view the waifus that you or another user owns. Supplying a `sortby:` flag with a field of the [Waifu](https://github.com/steven-peralta/rosiebot/blob/master/src/db/models/Waifu.ts) model allows you to sort by that field. By default, the field is sorted in ascending order. You can specify which order to sort in by passing a `+` or `-` before the field name to sort in ascending or descending order respectively.

## `wrandom`

Returns a random waifu from the database.

## `wroll`

Rolls a random waifu from the gacha. More about rolling [here](https://github.com/steven-peralta/rosiebot/wiki/Gacha/).

## `wsearch [sortby:[+ | -]<any of Waifu.fields> | <any of Waifu.fields>:<search>]`