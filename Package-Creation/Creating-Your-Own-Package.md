To create your own package, in brief: 
1. Create a folder. 
2. In that folder, create a file named `manifest.json`. 
   1. `manifest.json` is `JSON` object and manifests the package to dv_MGHT. 
      - `package` owns a number of properties associated with the package as a concept. 
        - `name` is a string and how your package is displayed in the `Load Package` action menu. 
        - `version` is a string and how versioning for your package is handled. 
        - `package_id` is a string and how your package is handled by dv_MGHT for options and save files. 
        - `games` is an array of strings and is a list of games your package is intended for. 
      - `repository` owns a number of properties associated with crediting creators. 
        - `authors` is an array of strings and is a list of authors associated with a package. 
        - Optional `link` points to a URI (the broad category that owns URLs) for your package. 
        - Optional `source` is a value representing the open or closed source code nature. 
        - Optional `license` is a string representing the licensing and permitted use of the package. 
   2. Technically optional, `games.json` is a `JSON` array of objects. This is what `Load Package` reads to present your package to the user. It is made of two major object types with similar requirements. 
      1. `DVmghtGame` objects are the top level objects within the array and own a number of properties associated with the [game](../#what-is-a-game) and its properties. 
         - `name` is a child object associated with the game's name. 
           - `game_id` is a string and how your game is handled by dv_MGHT within package files. 
           - Optional `game` is a string and how users would see tooltips when hovering over associated game tiles. 
           - Optional `caption` is a string and how users would see the game displayed on associated game tiles. 
         - Optional `route` is a string and how you can credit route creators for the associated splits. 
         - Optional `split_type` is a value representing how splits are handled. Each game can only support a single split type and split behaviors will be inherited from their parents. At this time, only `linear` is supported. 
         - Optional `splits` is an array of `DVmghtSplit` objects and is a list of splits. 
      2. `DVmghtSplit` objects are an object owned by `DVmghtGame` objects and own a number of properties associated with the  [split](../#what-is-a-split). 
         - `split_id` is a string and how your split is handled by dv_MGHT within package files. 
         - Optional `caption` is a string and how users would see the split displayed on associated split tiles. 
         - Optional `splits` is an array of `DVmghtSplit` objects and is a list of subsplits. Subsplits are not their own class, instead infinitely recursing. That  is not recommended. 
   3. Optional `settings.json` is a `JSON` object. This is the settings for your package. If individual games or splits can own a property, this will act as the default if unset. 
      - Optional `display_counter` is a boolean and sets the package behavior for game tiles' hit counter. The default is `false`. 
      - Optional `game_bg_img` is a boolean and sets the package behavior for game tiles' background images. The default is `false`. These are not yet implemented. 
      - Optional `split_bg_img` is a boolean and sets the package behavior for split tiles' background images. The default is `false`. These are not yet implemented. 
      - Optional `default_split_type` is a value and it is as described on the tin. Individual games can override this behavior. The default is `"linear"`. 
      - Optional `number_of_hits` is an integer and is the number of hits each game can keep track of. The default is `1`. This is not yet implemented. 
3. If not already, install as [described before](../#other-packages). 
