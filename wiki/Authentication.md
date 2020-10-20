Along side your CovRecord executable, you need a file with authentication data.

# Structure of the file.
The file is a JSON structure, See below. The root is a dictionnary.
The file name has to be `covrecord.auth` to not raise an error.

# Github Token
One information needed is a github token. This is to get the latest releases (devs have to update their branch manually).

# Mediris
The other information needed is valid login data (username and password) for Mediris.

# E.G.
```JSON
{
  "mediris" : {"user": "*** USERNAME ***", "password": "*** PASSWORD ***"},
  "github_token": "*** TOKEN ***"
}
```
