## Documentation

You can see below the API reference of this module.

### `dummyCommit(message, callback)` <sup><small><kbd>function</kbd></small></sup>

Creates a dummy commit.

#### Params
- **String** `message`: The commit message.
- **Function** `callback`: The callback function.

### `initialCommit(callback)` <sup><small><kbd>function</kbd></small></sup>

Creates the repository and the initial commit.

#### Params
- **Function** `callback`: The callback function.

### `getDateTime()` <sup><small><kbd>function</kbd></small></sup>

Returns the time in the moment when it's called If `obj` is true an object is returned

### `padWithZero()` <sup><small><kbd>function</kbd></small></sup>

Adds `0` to stringified number if this is needed

### `getCommitsCount()` <sup><small><kbd>function</kbd></small></sup>

Returns the number of commits for a point.

 - `commits` (number): the exact number of commits for that day
 - `level` (1-4): the intensity of the day, proportional to `commitsPerDay` (level 4 means `commitsPerDay` commits)

 If none of them is provided, `commitsPerDay` is used.

