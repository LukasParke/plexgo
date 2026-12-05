# UseOriginalTitle

Whether to display the original title. Plex may return a boolean or the string '0' (false) or '1' (true).


## Supported Types

### 

```go
useOriginalTitle := operations.CreateUseOriginalTitleBoolean(bool{/* values here */})
```

### UseOriginalTitle2

```go
useOriginalTitle := operations.CreateUseOriginalTitleUseOriginalTitle2(operations.UseOriginalTitle2{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch useOriginalTitle.Type {
	case operations.UseOriginalTitleTypeBoolean:
		// useOriginalTitle.Boolean is populated
	case operations.UseOriginalTitleTypeUseOriginalTitle2:
		// useOriginalTitle.UseOriginalTitle2 is populated
}
```
