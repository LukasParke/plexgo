# ItemsUseOriginalTitle

Whether to display the original title. Plex may return a boolean or the string '0' (false) or '1' (true).


## Supported Types

### 

```go
itemsUseOriginalTitle := components.CreateItemsUseOriginalTitleBoolean(bool{/* values here */})
```

### ItemsUseOriginalTitle2

```go
itemsUseOriginalTitle := components.CreateItemsUseOriginalTitleItemsUseOriginalTitle2(components.ItemsUseOriginalTitle2{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch itemsUseOriginalTitle.Type {
	case components.ItemsUseOriginalTitleTypeBoolean:
		// itemsUseOriginalTitle.Boolean is populated
	case components.ItemsUseOriginalTitleTypeItemsUseOriginalTitle2:
		// itemsUseOriginalTitle.ItemsUseOriginalTitle2 is populated
}
```
