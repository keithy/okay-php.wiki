```
ini_set('assert.exception', 1);

try {
    $caught = false;
    
    $log[] = "hello";    
    
} catch (Exception | AssertionError $ex) {
    $caught = true;
    
    return true;
}
ini_set('assert.exception', 0);

assert( $caught );
```