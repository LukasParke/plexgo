# MediaContainerWithPlaylistMetadataUseOriginalTitle

Whether to display the original title. Plex may return a boolean or the string '0' (false) or '1' (true).


## Supported Types

### 

```go
mediaContainerWithPlaylistMetadataUseOriginalTitle := components.CreateMediaContainerWithPlaylistMetadataUseOriginalTitleBoolean(bool{/* values here */})
```

### MediaContainerWithPlaylistMetadataUseOriginalTitle2

```go
mediaContainerWithPlaylistMetadataUseOriginalTitle := components.CreateMediaContainerWithPlaylistMetadataUseOriginalTitleMediaContainerWithPlaylistMetadataUseOriginalTitle2(components.MediaContainerWithPlaylistMetadataUseOriginalTitle2{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch mediaContainerWithPlaylistMetadataUseOriginalTitle.Type {
	case components.MediaContainerWithPlaylistMetadataUseOriginalTitleTypeBoolean:
		// mediaContainerWithPlaylistMetadataUseOriginalTitle.Boolean is populated
	case components.MediaContainerWithPlaylistMetadataUseOriginalTitleTypeMediaContainerWithPlaylistMetadataUseOriginalTitle2:
		// mediaContainerWithPlaylistMetadataUseOriginalTitle.MediaContainerWithPlaylistMetadataUseOriginalTitle2 is populated
}
```
