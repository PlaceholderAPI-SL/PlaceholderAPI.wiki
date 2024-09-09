This page shows all commands, including with a detailed description of what every command does.

## Overview

- **[Parse Commands](#parse-commands)**
  - [`/papi parse <string>`](#papi-parse)

- **[eCloud Commands](#ecloud-commands)**
  - [`/papi ecloud forceupdate`](#papi-ecloud-forceupdate)
  - [`/papi ecloud download <expansion>`](#papi-ecloud-download)

- **[Other Commands](#other-commands)**
  - [`/papi credits`](#papi-credits)

----

### Parse Commands
These commands are used to parse placeholders into their respective values. Useful for debugging.

- #### `/papi parse`
  **Description**:  
  Parses the placeholders in a given text and shows the result.
  
  **Arguments**:
  * `<Text with placeholders>` - The text to parse.
  
  **Example**:  
  ```
  /papi parse My name is %player_name%
  ```

### eCloud Commands
These commands all start with `/papi ecloud` and are used for things related about the [[Expansion Cloud]].

- #### `/papi ecloud download`
  **Description**:  
  Allows you to download an expansion from the eCloud
  
  **Arguments**:  
  - `<expansion>` - The expansion to download.
  
  **Example**:  
  ```
  /papi ecloud download Example
  ```

- #### `/papi ecloud forceupdate`
  **Description**:  
  Allows you to force update the cache
  
  **Example**:  
  ```
  /papi ecloud forceupdate
  ```

----

### Other Commands
These are other commands of PlaceholderAPI that don't fit any of the above categories.

- #### `/papi credits`
  **Description**:  
  Gives the credits for the plugin.