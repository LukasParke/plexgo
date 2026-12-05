# GetPlaylistGeneratorItemsUseOriginalTitle

Whether to display the original title. Plex may return a boolean or the string '0' (false) or '1' (true).


## Supported Types

### 

```go
getPlaylistGeneratorItemsUseOriginalTitle := operations.CreateGetPlaylistGeneratorItemsUseOriginalTitleBoolean(bool{/* values here */})
```

### GetPlaylistGeneratorItemsUseOriginalTitle2

```go
getPlaylistGeneratorItemsUseOriginalTitle := operations.CreateGetPlaylistGeneratorItemsUseOriginalTitleGetPlaylistGeneratorItemsUseOriginalTitle2(operations.GetPlaylistGeneratorItemsUseOriginalTitle2{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch getPlaylistGeneratorItemsUseOriginalTitle.Type {
	case operations.GetPlaylistGeneratorItemsUseOriginalTitleTypeBoolean:
		// getPlaylistGeneratorItemsUseOriginalTitle.Boolean is populated
	case operations.GetPlaylistGeneratorItemsUseOriginalTitleTypeGetPlaylistGeneratorItemsUseOriginalTitle2:
		// getPlaylistGeneratorItemsUseOriginalTitle.GetPlaylistGeneratorItemsUseOriginalTitle2 is populated
}
```
