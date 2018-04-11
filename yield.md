## Introduction

`yield` is a new keyword that basically means "return some data, but later come back to EXACTLY this spot in the code".  This is appearing in more and more languages, and now PAWN has it as well.  As a very brief example, this is invalid code.  The compiler will give a warning, since the second `print` can never be run:

```pawn
Func()
{
	print("a");
	return 42;
	print("b");
}
```

On the other hand, this code is valid, because after doing the `return`, code execution actually comes back in to the middle of the function:

```pawn
Func()
{
	print("a");
	yield return 42;
	print("b");
}
```

## Interators

Currently the only place this actually works is in special iterators.  If you are not familiar with basic special iterators, read this: http://forum.sa-mp.com/showthread.php?t=570937

A regular special iterator may look like this:

```pawn
iterfunc stock Powers(&iterstate, cur, base)
{
	if (cur)
	{
		return
			iterstate = base * cur,
			_:(iterstate > cur) * iterstate;
	}
	return 1;
}

#define iterstart@Powers iterstate(0, 0)
```

And called with:

```pawn
foreach (new i : Powers(2))
{
	// 1, 2, 4, 8, 16, ...
}
```

`foreach` calls that function once every loop, each time passing in the current value of `i` and any other required state for the function.  This gets a bit confusing, so we can replace this all with `yield`, and keep all the iterator state purely within the function:

```pawn
iterfunc stock Powers(base)
{
	for (new cur = 1; cur > 0; cur *= base)
		yield return cur;
}

#define iterstart@Powers iteryield
```

A few things to notice:

1. We declare a local variable (`cur`) and keep using it, despite repeatedly leaving the function.  This variable lives within the function's closure.  You could call this function twice in nested loops with no problems.

2. There is no return at the end of the function.  You could have one, and that value would be part of the `foreach` loop, but one isn't required (this would be a compiler warning with regular returns).  If the function ends without a `yield`, the loop instantly ends.

3. Because loop ends are determined purely by the iterator function ending, not by a special value as in other iterators, `yield` iterators can use EVERY number.

4. You can end a `yield` function early by using `return` alone as normal, or by using `yield break;`.

5. The define has changed to `iteryield` - this just tells `foreach` which type of code to use for this iterator.

6. This specific loop ends when the number overflows, but that's not special to this code.

### Example

The example for using this code is identical to the old version:

```pawn
foreach (new i : Powers(2))
{
	// 1, 2, 4, 8, 16, ...
}
```

So for each iteration of that loop, just a little bit of the iterator function is run.