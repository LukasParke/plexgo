# MediaContainerWithDecisionUseOriginalTitle

Whether to display the original title. Plex may return a boolean or the string '0' (false) or '1' (true).


## Supported Types

### 

```go
mediaContainerWithDecisionUseOriginalTitle := components.CreateMediaContainerWithDecisionUseOriginalTitleBoolean(bool{/* values here */})
```

### MediaContainerWithDecisionUseOriginalTitle2

```go
mediaContainerWithDecisionUseOriginalTitle := components.CreateMediaContainerWithDecisionUseOriginalTitleMediaContainerWithDecisionUseOriginalTitle2(components.MediaContainerWithDecisionUseOriginalTitle2{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch mediaContainerWithDecisionUseOriginalTitle.Type {
	case components.MediaContainerWithDecisionUseOriginalTitleTypeBoolean:
		// mediaContainerWithDecisionUseOriginalTitle.Boolean is populated
	case components.MediaContainerWithDecisionUseOriginalTitleTypeMediaContainerWithDecisionUseOriginalTitle2:
		// mediaContainerWithDecisionUseOriginalTitle.MediaContainerWithDecisionUseOriginalTitle2 is populated
}
```
