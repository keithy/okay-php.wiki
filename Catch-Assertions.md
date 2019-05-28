[php 7]
```
ok\asserts(false);
try {
    $caught = false;
    
    assert(false);    
    
} catch (AssertionError $ex) {
    $caught = true;
    
    return true;
}
ok\asserts(true);

assert( $caught );

```