Test R syntaxing...

```r
function(x) {
  if(!is.character(x)) {
    as.character(x)
  }
  paste(x, " thing")
}
```