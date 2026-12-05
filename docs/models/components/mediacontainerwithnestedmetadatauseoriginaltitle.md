# MediaContainerWithNestedMetadataUseOriginalTitle

Whether to display the original title. Plex may return a boolean or the string '0' (false) or '1' (true).


## Supported Types

### 

```go
mediaContainerWithNestedMetadataUseOriginalTitle := components.CreateMediaContainerWithNestedMetadataUseOriginalTitleBoolean(bool{/* values here */})
```

### MediaContainerWithNestedMetadataUseOriginalTitle2

```go
mediaContainerWithNestedMetadataUseOriginalTitle := components.CreateMediaContainerWithNestedMetadataUseOriginalTitleMediaContainerWithNestedMetadataUseOriginalTitle2(components.MediaContainerWithNestedMetadataUseOriginalTitle2{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch mediaContainerWithNestedMetadataUseOriginalTitle.Type {
	case components.MediaContainerWithNestedMetadataUseOriginalTitleTypeBoolean:
		// mediaContainerWithNestedMetadataUseOriginalTitle.Boolean is populated
	case components.MediaContainerWithNestedMetadataUseOriginalTitleTypeMediaContainerWithNestedMetadataUseOriginalTitle2:
		// mediaContainerWithNestedMetadataUseOriginalTitle.MediaContainerWithNestedMetadataUseOriginalTitle2 is populated
}
```
