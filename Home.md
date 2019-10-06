# Contributing guidelines

## Order of intrinsics

Intrinsics should be sorted with the same order as the Intel Intrinsics Guide:

- See: https://software.intel.com/sites/landingpage/IntrinsicsGuide/


## Order of implementation

Intrinsics should _always_ work with all compilers, in x86 32-bit and 64-bit targets.
Often, the implementation of intrinsics can be shared between compilers, but when it cannot the implementation should be ordered that way.

```d
static if(GDC_with_SSE2) // GDC version, guarded by effective use of 
{
    // GDC x86_64 implementation
}
else version(LDC)
{
    // LDC implementation
}
else
{
    // Fallback implementation, 
    // used by DMD and GDC x86 implementation
}
unittest
{
   // Same test for every compiler
}
```

## Testing

All new or touched intrinsics should be covered by unittests.